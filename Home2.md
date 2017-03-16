### Welcome!

**Wiki is under development, adding piece by piece!**

#### Why use Lumber Mill?

* API instead of Runtime
* Very simple to adapt and extend, add any third-party deps you need
* Simple deployment as AWS Lambdas
* Support for AWS Cloudwatch Logs, S3 and Kinesis

##### Samples of our use

* ELB Logs (S3) - As ELB logs arrive on S3 and AWS Lambda downloads, gzip and puts the gzipped version back to S3.
 It then reads each line, parse into json, grok and stores entries in Kinesis or Elasticsearch.
 
* Cloudwatch Logs - Cloudtrail, application and AWS Lambda logs are processed an stored in Kinesis or Elasticsearch.

* Kinesis - For some services, logs are written to kinesis from multiples sources and a single lambda can process these and
forward to Elasticsearch.

* Http servers (proxies) for simple ingestion into S3, Kinesis or Elasticsearch.
