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
The Lambda processing new items in the DynamoDB table for now needs a manual update to its environment variables.