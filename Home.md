### Welcome!

**Wiki is under development, adding piece by piece!**

#### Why use Lumber Mill?
We built Lumber Mill because

* The support for AWS services like S3, Kinesis etc where not suitable
* We needed something that can be easily adapted and extended so an API was more suitable than just a runtime.
* We needed different deployment options, where AWS Lambda was one
* We needed simple deployment

#### How do we use it?

* AWS Lambdas with S3 event sources processes ELB logs.
* AWS Lambdas with Cloudwatch Logs event sources processes logs from cloudtrail, application, cfn and other Lambdas.
* AWS Lambdas with Kinesis event sources processes logs and metrics from other system.
* Http servers as "shovels" or proxies in front of AWS infrastructure and Elasticsearch.
* KCL processing of kinesis where AWS Lambdas are not a suitable.