### Introduction
We use Amazon AWS to host the production environment required for the application to run. This includes but is not limited to:
* an **EC2 instance** to host the backend service and Nginx service hosting the static frontend files
* an **Amazon RDS database** instance of a MySQL database for permanent storage
* **AWS Lambda** functions which download data from [WikiMedia REST API](https://wikimedia.org/api/rest_v1/) daily and store them in a **DynamoDB** table, further process and then store in the RDS instance
* **S3 storage** for hosting static HTML documentation.

We strive to adopt the `Infrastructure as code` mindset fully; thus, we store as many architecture components as **Cloudformation** YAML files, which can be used to bootstrap our application. There are some exceptions to this rule of storing architecture as code, notably:
* we don't store any sensitive information inside the YAML, such as passwords, user names, etc.
* our EC2 instance, which hosts the backend and Nginx, is also not yet fully ported to YAML.

### Dealing with sensitive information
All the sensitive information required for the application to run and the architecture components to interact with each other are stored as **GitHub secrets**, **Amazon Secrets Manager** secrets and AWS EC2 Key Pair. We have established **GitHub workflows** to configure the AWS architecture requiring sensitive information. You can look at [one of the workflows](https://github.com/kpagacz/wiki-on-fire/blob/main/.github/workflows/build-deploy-docs.yaml) to see an example of using GitHub secrets to manage authentication and authorization to AWS. If you want to know more about how we employ Github Workflows, visit our [Workflows Reamde](https://github.com/kpagacz/wiki-on-fire/tree/main/.github/workflows).

If you are interested in the full description of what is **NOT** covered by the Cloudformation YAML files, please visit the [amazon-architecture README](https://github.com/kpagacz/wiki-on-fire/tree/main/amazon-architecture).

### Overall architecture
The overall architecture is represented in the below graph. 
![Amazon AWS architecture graph](https://user-images.githubusercontent.com/24480246/148466183-1b373924-b6cd-4ab2-9369-22f686cbc7cf.png)

We have made this graph using [Cloudformation Designer](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/working-with-templates-cfn-designer.html). Thanks to the fact that almost the entirety of our architecture is stored as code, we can leverage AWS tools for modifications to the architecture.

### The network description
We have established a Virtual Private Cloud (VPC) on Amazon AWS and divided it into three subnets - one public and two private. The public subnet, by default, can be accessed from outside of VPC. Therefore we placed the EC2 instance there. This is also the place where our custom Lambdas operate. The private subnets host the Amazon RDS instance, but we allowed it to access outside the VPC via a Network Address Translation (NAT) gateway.

The connection rules allow connections on ports 22, 80, and 443 to the interfaces in the public subnet and only on port 3306 (for the MySQL database instance) to the interfaces in the private subnets. There are no restrictions on outgoing traffic.

### DynamoDB and Lambdas
We use DynamoDB tables and AWS Lambda functions to contact the `Wikimedia` API. We have created an [AWS EventBridge](https://aws.amazon.com/eventbridge/) rule that launches an AWS Lambda function to download the latest data from `Wikimedia` and store it in the DynamoDB table. Then, the table streams the freshly added items to another AWS Lambda function that processes and updates the Amazon RDS instance.

The choice of AWS Lambdas was obvious to us because:
* we needed to run a very short job every day
* the amount of code needed was negligible
* we needed the second job (to process the freshly downloaded items) to be reactive to changes in some kind of storage

Lambdas and EventBridge triggers were a perfect fit for these tasks.

The two Lambdas used by this application are automatically updated by Github Workflows when the code in the respective lambda directories changes. Here are the two workflows responsible for this: [lambda downloading the data from Wikimedia](https://github.com/kpagacz/wiki-on-fire/blob/main/.github/workflows/deploy-wikimedia-lambda.yaml) and [lambda processing the new items in the DynamoDB table](https://github.com/kpagacz/wiki-on-fire/blob/main/.github/workflows/update-process-viewed-lambda.yaml).

### EC2 instance
A single EC2 instance runs the entirety of our application. The decision to limit ourselves to a single instance was motivated by almost non-existent traffic that our application will get. If we were to service a larger audience in multiple regions, then we certainly would have moved to a sharded architecture with scalable clusters but for this student project, a single instance was more than enough. Additionally, we didn't want to pay any money for this and Amazon did not offer any free tier clusters at the time of finishing this project.

Another alley that we would like to explore is hosting the application as a composition of docker images that we would host on Amazon [Elastic Container Service](https://aws.amazon.com/ecs/) but we didn't find time to make this happen and it wasn't a priority for us.

### Amazon RDS instance
We use the Amazon RDS instance to store user data and to store processed information from `Wikimedia`. 

### S3 Buckets
We use Amazon S3 Buckets to host a part of the documentation. Specifically, the JSDocs documentation of the backend application is hosted in such a manner. Here is the address to the documentation: http://jsdocs-backend-wof.s3-website.eu-central-1.amazonaws.com/index.html