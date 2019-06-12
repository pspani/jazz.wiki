Jazz admins can now add support for new accounts or regions to an existing Jazz stack. Developers can choose a specific account/region from a list of supported values to deploy their service. This will help developers to design & deploy cross-region highly available serverless applications through Jazz. Developers can reduce latency by deploying their serverless applications closer to other dependent services in a specific region or account. 

## Provision Accounts and Regions
Follow the instructions given in [jazz installer repo](https://github.com/tmobile/jazz-installer/tree/master/feature-extensions/multiaccount/readme.md) to provision the necessary AWS resources.

## How it works
The script above creates IAM roles, API Gateways, Cloud Front, and S3 buckets. It goes ahead and stores the necessary secrets as Jenkins credentials, and saves the other configuration data in the Database. 

1. Service Creation: During service creation, Jenkins uses the credentials stored in Jenkins to go ahead and deploy the user created service in the chosen account and region.

![service_creation](https://github.com/pspani/jazz/blob/wikiImage/misc/wiki/images/service_creation.jpg)

2. Metrics: The metrics API uses the platform role to go and retrieve metrics from the account where the service is deployed

![metrics](https://github.com/pspani/jazz/blob/wikiImage/misc/wiki/images/metrics.jpg)

3. Logs: The logs are streamed from the account where the service has been deployed using an AWS Destination. The CloudWatch logs from the secondary account write into the Destination from where it reaches Kinesis.

![logs](https://github.com/pspani/jazz/blob/wikiImage/misc/wiki/images/logs.jpg)


