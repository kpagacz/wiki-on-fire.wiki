## Introduction
We set up the Wiki On Fire host architecture entirely on Amazon AWS. The [architecture wiki page](https://github.com/kpagacz/wiki-on-fire/wiki/Amazon-AWS-architecture) delineates the AWS architecture we have set up while this page goes into the manual steps needed to launch the application.

## Setting up the Amazon AWS architecture
### Set up an account
This [page](https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=&cad=rja&uact=8&ved=2ahUKEwjErI7blqL1AhUDqYsKHRNnBfUQFnoECAUQAQ&url=https%3A%2F%2Fportal.aws.amazon.com%2Fbilling%2Fsignup&usg=AOvVaw1-oGH-wVE4vtMsir8p8MN3) contains a form allowing registration for an AWS account.

### Good Identity and Account Management
Good practice dictates not to use the root AWS account to operate. Create another AWS IAM account with administrative privileges. Make sure to create a pair of access keys (this includes an AWS Access Key Id and AWS Secret Key). The AWS CLI used in WoF GitHub workflows requires these keys to authenticate to AWS.

### Uploading the Cloudformation YAML files
If you want to replicate the WoF architecture, upload the YAML files in order:
1. VPC
2. Lambda roles
3. DynamoDB tables
4. The AWS Lambda functions last

### Configuring the Lambdas
The Lambda processing new items in the DynamoDB table, for now, needs a manual update to its environment variables. The process we follow to correctly set up the Lambdas has a number of steps:
1. Set up the Cloudformation YAML files with the Lambdas
2. Update the Github Secrets with the latest configuration of the Amazon RDS instance
3. Dispatch the workflows updating the AWS Lambdas manually (they update the code and configure the environmental variables)

### Setting up the frontend application
Head to the [frontend README](https://github.com/kpagacz/wiki-on-fire/tree/main/frontend) for instructions on how to build the application for production.

### Setting up the Nginx server
Head to the [our nginx setup README](https://github.com/kpagacz/wiki-on-fire/tree/main/nginx-config) for more information on how to setup the Nginx service.

### Setting up the backend server
The [backend README](https://github.com/kpagacz/wiki-on-fire/tree/main/giddy-banana) holds directions for launching the production version of the backend application. In short, the process boils down to exporting 5 environment variables and running a `PM2` daemon. We use a bash script to perform these tasks.

### Seeding the DynamoDB table
Wiki On Fire uses a Github Workflow to seed the DynamoDB with the latest information from Wikipedia. This is a one-time process to give the initially launched application some information to show.