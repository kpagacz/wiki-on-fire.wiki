### Introduction
We use Amazon AWS to host the architecture required for the application to run. This includes but is not limited to:
* an **EC2 instance** to host the backend service and nginx service hosting the static frontend files
* an **Amazon RDS database** instance of a MySQL database for permanent storage
* **AWS Lambda** functions which download data from [WikiMedia REST API](https://wikimedia.org/api/rest_v1/) daily and store them in a **DynamoDB** table, further process and then store in the RDS instance
* **S3 storage** for hosting static HTML documentation.

We strive to fully adopt the `architecture as code` mindset, thus we store as many components of the architecture as **Cloudformation** YAML files, which in turn can be used to bootstrap our application. There are some exceptions to this rule of storing architecture as code, notably:
* we don't store any sensitive information inside the YAMLs, such as passwords, user names, etc.
* our EC2 instance which hosts the backend and nginx is also not yet fully ported to YAMLs.

### Dealing with sensitive information
All the sensitive information required for the application to run and the components of the architecture to interact with each other as stored as **GitHub secrets**. We have established **GitHub workflows** to configure the AWS architecture that required using sensitive information. You can have a look at [the docs workflow](https://github.com/kpagacz/wiki-on-fire/blob/main/.github/workflows/build-deploy-docs.yaml) to see an example of using GitHub secrets to manage authentication and authorization to AWS.