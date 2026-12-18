1. Question
Category: CSAP – Security, Compliance, and Governance
A startup is building a mobile app and a custom GraphQL API backend that lets people post photos and videos of road potholes, faulty street lights, bridge damages, and other issues in the public infrastructure with 100-character summaries. The data gathered by the system will be used by the department of public works to facilitate fast resolution. The developers used a javascript-based React Native mobile framework so that it would run on various mobile and tablet devices. The app will be connecting to a custom GraphQL API that will be responsible for storing the photos and videos in an Amazon S3 bucket and will also access a DynamoDB table to store the summaries. The developers have recently deployed the mobile app prototype but it was found that there is an availability issue with the custom GraphQL API. To proceed with the project, the team decided to remove the API and instead, re-model the mobile app so that it will directly connect to both DynamoDB and S3 as well as handle user authentication.

Which of the following options provides the most cost-effective and scalable architecture for this project?

1. Set up a web identity federation using Cognito and social identity providers like Amazon, Google, Facebook or any other OpenID Connect (OIDC)-compatible IdP.
2. Configure the IAM role in Cognito to allow access to S3 and DynamoDB.
3. The mobile app will use the AWS access and secret keys to store the photos and videos to an S3 bucket and persist the summaries to the DynamoDB database.
1. Set up a web identity federation using the AssumeRoleWithWebIdentity API of STS and register with social identity providers like Amazon, Google, Facebook or any other OpenID Connect (OIDC)-compatible IdP.
2. Create an IAM role for that provider and set up permissions for the IAM role to allow access to S3 and DynamoDB.
3. The mobile app will use the AWS access and secret keys to store the photos and videos to an S3 bucket and persist the summaries to the DynamoDB database.
1. Set up a web identity federation using the AssumeRole API of STS and register with social identity providers like Amazon, Google, Facebook or any other OpenID Connect (OIDC)-compatible IdP.
2. Create an IAM user for that provider and set up permissions for the IAM user to allow access to S3 and DynamoDB.
3. The mobile app will use the AWS access and secret keys to store the photos and videos to an S3 bucket and persist the summaries to the DynamoDB database.
1. Set up a web identity federation using the AssumeRoleWithWebIdentity API of STS and register with social identity providers like Amazon, Google, Facebook or any other OpenID Connect (OIDC)-compatible IdP.
2. Create an IAM role for that provider and set up permissions for the IAM role to allow access to S3 and DynamoDB.
3. The mobile app will use the AWS temporary security credentials to store the photos and videos to an S3 bucket and persist the summaries to the DynamoDB database.
1. Set up a web identity federation using the AssumeRoleWithSAML API of STS and register with social identity providers like Amazon, Google, Facebook or any other OpenID Connect (OIDC)-compatible IdP.
2. Create an IAM role for that provider and set up permissions for the IAM role to allow access to S3 and DynamoDB.
3. The mobile app will use the AWS temporary security credentials to store the photos and videos to an S3 bucket and persist the summaries to the DynamoDB database.
Incorrect
With web identity federation, you don’t need to create custom sign-in code or manage your own user identities. Instead, users of your app can sign in using a well-known external identity provider (IdP), such as Login with Amazon, Facebook, Google, or any other OpenID Connect (OIDC)-compatible IdP. They can receive an authentication token, and then exchange that token for temporary security credentials in AWS that map to an IAM role with permissions to use the resources in your AWS account. Using an IdP helps you keep your AWS account secure, because you don’t have to embed and distribute long-term security credentials with your application.

In this scenario, you have a mobile app that needs to have access to the DynamoDB and S3 bucket. You can achieve this by using Web Identity Federation with AssumeRoleWithWebIdentity API which provides temporary security credentials and an IAM role.



Thus, the correct answer here is the following option:

1. Set up a web identity federation using the AssumeRoleWithWebIdentity API of STS and register with social identity providers like Amazon, Google, Facebook or any other OpenID Connect (OIDC)-compatible IdP.

2. Create an IAM role for that provider and set up permissions for the IAM role to allow access to S3 and DynamoDB.

3. The mobile app will use the AWS temporary security credentials to store the photos and videos to an S3 bucket and persist the summaries to the DynamoDB database.

 

The following option is incorrect because you cannot use AssumeRole API and an IAM user in this scenario:

1. Set up a web identity federation using the AssumeRole API of STS and register with social identity providers like Amazon, Google, Facebook or any other OpenID Connect (OIDC)-compatible IdP.

2. Create an IAM user for that provider and set up permissions for the IAM user to allow access to S3 and DynamoDB.

3. The mobile app will use the AWS access and secret keys to store the photos and videos to an S3 bucket and persist the summaries to the DynamoDB database.

 

The following option is incorrect because you should have used AssumRoleWithWebIdentity instead of AssumeRoleWithSAML API:

1. Set up a web identity federation using the AssumeRoleWithSAML API of STS and register with social identity providers like Amazon, Google, Facebook or any other OpenID Connect (OIDC)-compatible IdP.

2. Create an IAM role for that provider and set up permissions for the IAM role to allow access to S3 and DynamoDB.

3. The mobile app will use the AWS temporary security credentials to store the photos and videos to an S3 bucket and persist the summaries to the DynamoDB database.

 

The following option is incorrect because it is a security risk to store and use the AWS access and secret keys from the mobile app itself:

1. Set up a web identity federation using the AssumeRoleWithWebIdentity API of STS and register with social identity providers like Amazon, Google, Facebook or any other OpenID Connect (OIDC)-compatible IdP.

2. Create an IAM role for that provider and set up permissions for the IAM role to allow access to S3 and DynamoDB.

3. The mobile app will use the AWS access and secret keys to store the photos and videos to an S3 bucket and persist the summaries to the DynamoDB database.

 

The following option is incorrect. Even though the use of Cognito is valid, it is wrong to store and use the AWS access and secret keys from the mobile app itself. This is a security risk and you should use the temporary security credentials instead:

1. Set up a web identity federation using Cognito and social identity providers like Amazon, Google, Facebook or any other OpenID Connect (OIDC)-compatible IdP.

2. Configure the IAM role in Cognito to allow access to S3 and DynamoDB.

3. The mobile app will use the AWS access and secret keys to store the photos and videos to an S3 bucket and persist the summaries to the DynamoDB database.

 

References:

https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_providers_oidc.html

https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_temp.html

 

Check out this AWS IAM Cheat Sheet:

https://tutorialsdojo.com/aws-identity-and-access-management-iam/


2. Question
Category: CSAP – Architecture Design and Implementation Built for the Cloud
A company plans to release a public beta of its new video game. The release package is approximately 5GB in size. Based on previous releases and community feedback, millions of users from around the world are expected to download the new game. Currently, the company has a Linux-based website that lists the files which are hosted on its on-premises data center. Public Internet users are able to download the game via the website. However, the company wants a new solution that is cost-effective and will allow faster download performance for its users regardless of their location.

Which of the following options is the recommended solution to meet the company’s requirements?

Host the service on an Auto Scaling group of Amazon EC2 instances. Save the game files on the mounted Amazon EFS volume on each instance. Place the Auto Scaling group behind a Network Load Balancer. Create an Amazon Route 53 entry pointing to the NLB. Publish the Route 53 entry as the download URL to allow users to download the game package.
Create an Amazon S3 bucket with website hosting enabled and upload the game package on it. Create an Amazon CloudFront distribution with the S3 bucket as the origin. Create an Amazon Route 53 entry pointing to the CloudFront distribution. Publish the Route 53 entry as the download URL to allow users to download the game package.
Host the service on an Auto Scaling group of Amazon EC2 instances. Save the game files on the mounted Amazon EBS volumes on each instance. Place the Auto Scaling group behind an Application Load Balancer. Create an Amazon Route 53 entry pointing to the ALB. Publish the Route 53 entry as the download URL to allow users to download the game package.
Create an Amazon S3 bucket with website hosting enabled and upload the game package on it. To improve cost-effectiveness, enable the “Requestor Pays” option for the S3 bucket. Create an Amazon Route 53 entry pointing to the S3 bucket. Publish the Route 53 entry as the download URL to allow users to download the game package.
Incorrect
You can use Amazon S3 to host a static website. Hosting a static website on Amazon S3 delivers a highly performant and scalable website at a fraction of the cost of a traditional web server. To host a static website on Amazon S3, configure an Amazon S3 bucket for website hosting and upload your website content. Using the AWS Management Console, you can configure your Amazon S3 bucket as a static website without writing any code. Depending on your website requirements, you can also use some optional configurations, including redirects, web traffic logging, and custom error documents.

When you configure a bucket as a static website, you must enable static website hosting, configure an index document, and set permissions.

You can use Amazon CloudFront to improve the performance of your Amazon S3 website. CloudFront makes your website files (such as HTML, images, and video) available from data centers around the world (known as edge locations). When a visitor requests a file from your website, CloudFront automatically redirects the request to a copy of the file at the nearest edge location. This results in faster download times than if the visitor had requested the content from a data center that is located farther away.

CloudFront caches content at edge locations for a period of time that you specify. If a visitor requests content that has been cached for longer than the expiration date, CloudFront checks the origin server to see if a newer version of the content is available. If a newer version is available, CloudFront copies the new version to the edge location. Changes that you make to the original content are replicated to edge locations as visitors request the content.



To serve a static website hosted on Amazon S3, you can deploy a CloudFront distribution using one of these configurations:

– Using a REST API endpoint as the origin, with access restricted by an origin access control (OAC)

– Using a website endpoint as the origin, with anonymous (public) access allowed. It allows public users to download files.

– Using a website endpoint as the origin, with access restricted by a Referer header

– Using AWS CloudFormation to deploy a REST API endpoint as the origin, with access restricted by an OAC and a custom domain pointing to CloudFront

Hence, the correct answer is: Create an Amazon S3 bucket with website hosting enabled and upload the game package on it. Create an Amazon CloudFront distribution with the S3 bucket as the origin. Create an Amazon Route 53 entry pointing to the CloudFront distribution. Publish the Route 53 entry as the download URL to allow users to download the game package. Storing the game package on an Amazon S3 bucket is very cost-effective. Using CloudFront will ensure that users will have a consistently high download performance regardless of their location.

The option that says: Host the service on an Auto Scaling group of Amazon EC2 instances. Save the game files on the mounted Amazon EBS volumes on each instance. Place the Auto Scaling group behind an Application Load Balancer. Create an Amazon Route 53 entry pointing to the ALB. Publish the Route 53 entry as the download URL to allow users to download the game package is incorrect. This is possible but very expensive as you have to attach EBS volumes to each instance. Additionally, this is limited to only one region. Other users from around the world may experience a slower download speed.

The option that says: Host the service on an Auto Scaling group of Amazon EC2 instances. Save the game files on the mounted Amazon EFS volume on each instance. Place the Auto Scaling group behind a Network Load Balancer. Create an Amazon Route 53 entry pointing to the NLB. Publish the Route 53 entry as the download URL to allow users to download the game package is incorrect. This is not recommended because using EFS is typically more expensive than using an S3 bucket. A Network Load Balancer is also very expensive.

The option that says: Create an Amazon S3 bucket with website hosting enabled and upload the game package on it. To improve cost-effectiveness, enable the “Requestor Pays” option for the S3 bucket. Create an Amazon Route 53 entry pointing to the S3 bucket. Publish the Route 53 entry as the download URL to allow users to download the game package is incorrect. This is not possible because the users will need their own AWS accounts in order to download an object from a bucket that has “Requestor Pays” enabled.

 

References:

https://docs.aws.amazon.com/AmazonS3/latest/userguide/WebsiteHosting.html

https://docs.aws.amazon.com/AmazonS3/latest/userguide/website-hosting-custom-domain-walkthrough.html

https://docs.aws.amazon.com/AmazonS3/latest/userguide/website-hosting-cloudfront-walkthrough.html

https://aws.amazon.com/premiumsupport/knowledge-center/cloudfront-serve-static-website/

 

Check out these Amazon S3 and Amazon CloudFront Cheat Sheets:

https://tutorialsdojo.com/amazon-s3/


3. Question
Category: CSAP – Architecture Design and Implementation Built for the Cloud
A company has scheduled to launch a promotional sale on its e-commerce platform. The company’s web application is hosted on a fleet of Amazon EC2 instances in an Auto Scaling group. The database tier is hosted on an Amazon RDS for PostgreSQL DB instance. This is a large event so the management expects a sudden spike and unpredictable user traffic for the duration of the event. New users are also expected to register and participate in the event so there will be a lot of database writes during the event. The Solutions Architect has been tasked to create a solution that will ensure all submissions are committed to the database without changing the underlying data model.

Which of the following options is the recommended solution for this scenario?

Instead of using Amazon RDS, migrate the database to an Amazon DynamoDB table instead. Utilize the built-in automatic scaling in DynamoDB to scale the database based on user traffic.
Create an Amazon ElastiCache for Memcached cluster between the application and database tier. The cache will temporarily store the user submissions until the database is able to commit those entries.
To minimize any changes on the application or the current infrastructure, manually scale the current DB instance to a significantly larger instance size before the event. Choose a larger instance size depending on the anticipated user traffic, and scale down after the event is completed.
Decouple the application and database tier by creating an Amazon SQS queue between them. Create an AWS Lambda function that picks up the messages on the SQS queue and writes them into the database.
Incorrect
Amazon Simple Queue Service (SQS) is a fully managed message queuing service that enables you to decouple and scale microservices, distributed systems, and serverless applications. SQS eliminates the complexity and overhead associated with managing and operating message oriented middleware and empowers developers to focus on differentiating work. Using SQS, you can send, store, and receive messages between software components at any volume, without losing messages or requiring other services to be available.

Use Amazon SQS to transmit any volume of data, at any level of throughput, without losing messages or requiring other services to be available. SQS lets you decouple application components so that they run and fail independently, increasing the overall fault tolerance of the system. Multiple copies of every message are stored redundantly across multiple availability zones so that they are available whenever needed.

Amazon SQS leverages the AWS cloud to dynamically scale based on demand. SQS scales elastically with your application so you don’t have to worry about capacity planning and pre-provisioning. There is no limit to the number of messages per queue, and standard queues provide nearly unlimited throughput.

You can use Amazon Simple Queue Service (SQS) to trigger AWS Lambda functions. Lambda functions can act as message consumers. Message consumers are processes that make the ReceiveMessage API call on SQS. Messages from queues can be processed either in batch or as a single message at a time. Each approach has its advantages and disadvantages.

– Batch processing: This is where each message can be processed independently, and an error on a single message is not required to disrupt the entire batch. Batch processing provides the most throughput for processing, and also provides the most optimizations for resources involved in reading messages.

– Single message processing: Single message processing is commonly used in scenarios where each message may trigger multiple processes within the consumer. In case of errors, the retry is confined to the single message.



Therefore, the correct answer is: Decouple the application and database tier by creating an Amazon SQS queue between them. Create an AWS Lambda function that picks up the messages on the SQS queue and writes them into the database. This is an excellent scenario for which Amazon SQS is designed for. The SQS queue can scale reliably to hold user submissions to ensure they will be written to the database. The SQS queue is highly durable which ensures that you will not lose any submissions.

The option that says: To minimize any changes on the application or the current infrastructure, manually scale the current DB instance to a significantly larger instance size before the event. Choose a larger instance size depending on the anticipated user traffic, and scale down after the event is completed is incorrect. There is no mention in the question if the database is Multi-AZ configuration. If Multi-AZ is not enabled, this will result in a brief downtime as the database is being scaled up or down. Additionally, since the user traffic is unpredictable, there is no guarantee the larger instance can handle the user traffic.

The option that says: Instead of using Amazon RDS, migrate the database to an Amazon DynamoDB table instead. Utilize the built-in automatic scaling in DynamoDB to scale the database based on user traffic is incorrect. This is not recommended for the scenario as changing the database requires major changes in the application and database layers.

The option that says: Create an Amazon ElastiCache for Memcached cluster between the application and database tier. The cache will temporarily store the user submissions until the database is able to commit those entries is incorrect. Amazon ElastiCache is designed for caching frequent requests to the database and not for holding data that is waiting to be written to the database. 

 

References:

https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/welcome.html

https://aws.amazon.com/blogs/architecture/application-integration-using-queues-and-messages/

https://aws.amazon.com/sqs/faqs/

 

Check out the Amazon SQS Cheat Sheet:

https://tutorialsdojo.com/amazon-sqs/


4. Question
Category: CSAP – Security, Compliance, and Governance
A photo-sharing website uses a CloudFront distribution with a default name (dtut0r1al5doj0.cloudfront.net) to distribute its static contents. It uses an ELB in front of an Auto Scaling group of Spot EC2 instances deployed across two Availability Zones. The website has a poor search ranking in Google as it doesn’t use a secure HTTPS/SSL on its site.

Which of the following are valid options in order to require HTTPS for communication between the viewers and CloudFront? (Select TWO.)

Use a self-signed certificate in the ELB.

Set the Viewer Protocol Policy to use Redirect HTTP to HTTPS or HTTPS Only.
Use a self-signed SSL/TLS certificate in the ELB which is stored in a private S3 bucket.

Configure CloudFront to use its default SSL/TLS certificate by changing the Viewer Protocol Policy setting for one or more cache behaviors to require HTTPS communication.
Configure the ELB to use its default SSL/TLS certificate.
Incorrect
If you’re using the domain name that CloudFront assigned to your distribution, such as dtut0ria1sd0jo.cloudfront.net, you can change the Viewer Protocol Policy setting for one or more cache behaviors to require HTTPS communication by setting it as either Redirect HTTP to HTTPS or HTTPS Only. In that configuration, CloudFront provides its default SSL/TLS certificate.



If your origin is an Elastic Load Balancing load balancer, you can use a certificate provided by AWS Certificate Manager (ACM). You can also use a certificate that is signed by a trusted third-party certificate authority and imported into ACM. Note that you can’t use a self-signed certificate for HTTPS communication between CloudFront and your origin.

Therefore, the following options are correct:

– Set the Viewer Protocol Policy to use Redirect HTTP to HTTPS or HTTPS Only.

– Configure CloudFront to use its default SSL/TLS certificate by changing the Viewer Protocol Policy setting for one or more cache behaviors to require HTTPS communication.

The option that says: Use a self-assigned SSL/TLS certificate in the ELB which is stored in a private S3 bucket is incorrect because you don’t need to add an SSL certificate if you only require HTTPS for communication between the viewers and CloudFront. You should only do this if you require HTTPS between your origin and CloudFront. In addition, you can’t use a self-signed certificate in this scenario even though it is stored in a private S3 bucket. You need to use either a certificate from ACM or a third-party certificate.

The option that says: Use a self-signed certificate in the ELB is incorrect. As explained in the previous paragraph, adding an SSL certificate in the ELB is not required. Additionally, using a self-signed certificate for public websites is not recommended.

The option that says: Configure the ELB to use its default SSL/TLS certificate is incorrect. There is no default SSL certificate in ELB, unlike what we have in CloudFront (*.cloudfront.net). As previously explained, adding an SSL certificate in the ELB is not required.

 

References:

https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/using-https-cloudfront-to-custom-origin.html#using-https-cloudfront-to-origin-certificate

https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/using-https-viewers-to-cloudfront.html

 

Check out this Amazon CloudFront Cheat Sheet:

https://tutorialsdojo.com/amazon-cloudfront/


5. Question
Category: CSAP – Security, Compliance, and Governance
A company wants to migrate its on-premises application to the AWS cloud. Due to limited manpower, the company wants to utilize fully managed AWS services as much as possible. This way, there will be less maintenance work after the migration. The application processes large files containing sensitive information so the company has the following requirements:

Data encryption at rest and in transit are both required on all files that will be processed by the application.

The storage solution must be highly durable and available.

The company must be able to use its own encryption key and then periodically rotated for improved security.

Amazon Redshift Spectrum will be used to analyze the migrated data.

Which of the following should the Solutions Architect implement to achieve these requirements?

Store the data files in an Amazon EC2 instance with an encrypted EBS volume. Use AWS KMS to encrypt the EBS volume and enable automatic key rotation.
Provision an AWS Storage Gateway – File Gateway device in the on-premises data center. Enable encryption on the file share with AWS KMS. The data will be transferred securely to an Amazon S3 bucket with SSE-S3 encryption.
Create an Amazon S3 bucket to store all data. Enable server-side encryption with AWS KMS (SSE-KMS). Apply a bucket policy that enforces HTTPS only connections to the S3 bucket.
Store the data files on an Amazon DynamoDB table. Leverage on the default SSL connection settings of the DynamoDB table. Use AWS KMS to encrypt the table and enable automatic key rotation.
Incorrect
Amazon Simple Storage Service (Amazon S3) is an object storage service that offers scalability, data availability, security, and performance. Amazon S3 is designed for 99.999999999% (11 9’s) of durability, and stores data for millions of applications for companies all around the world.

Amazon S3 default encryption provides a way to set the default encryption behavior for an S3 bucket. You can set default encryption on a bucket so that all new objects are encrypted when they are stored in the bucket. The objects are encrypted using server-side encryption with either Amazon S3-managed keys (SSE-S3) or KMS keys stored in AWS Key Management Service (AWS KMS).

SSE-S3 requires that Amazon S3 manage the data and the encryption keys.

SSE-C requires that you manage the encryption key.

SSE-KMS requires that AWS manage the data key but you manage the KMS key in AWS KMS.

When you configure your bucket to use default encryption with SSE-KMS, you can also enable an S3 Bucket Key to decrease request traffic from Amazon S3 to AWS Key Management Service (AWS KMS) and reduce the cost of encryption. When you configure your bucket to use an S3 Bucket Key for SSE-KMS on new objects, AWS KMS generates a bucket-level key that is used to create a unique data key for objects in the bucket. This bucket key is used for a time-limited period within Amazon S3, reducing the need for Amazon S3 to make requests to AWS KMS to complete encryption operations.



By default, Amazon S3 allows both HTTP and HTTPS requests. To comply with the s3-bucket-ssl-requests-only rule (only accepting HTTPS connections), your bucket policy should explicitly deny access to HTTP requests. To determine HTTP or HTTPS requests in a bucket policy, use a condition that checks for the key "aws:SecureTransport". When this key is set to true, this means that the request is sent through HTTPS. To be sure to comply with the s3-bucket-ssl-requests-only rule, create a bucket policy that explicitly denies access when the request meets the condition "aws:SecureTransport": "false". This policy explicitly denies access to HTTP requests.

Therefore, the correct answer is: Create an Amazon S3 bucket to store all data. Enable server-side encryption with AWS KMS (SSE-KMS). Apply a bucket policy that enforces HTTPS only connections to the S3 bucket.

The option that says: Provision an AWS Storage Gateway – File Gateway device in the on-premises data center. Enable encryption on the file share with AWS KMS. The data will be transferred securely to an Amazon S3 bucket with SSE-S3 encryption is incorrect. Although this is possible, the encryption key on the S3 with SSE-S3 is managed by AWS and not the customer. This also entails more management overhead because you need to manage your file gateway. Less maintenance is needed if data is just sent directly to an encrypted S3 bucket.

The option that says: Store the data files on an Amazon DynamoDB table. Leverage on the default SSL connection settings of the DynamoDB table. Use AWS KMS to encrypt the table and enable automatic key rotation is incorrect. The application processes large documents that may not fit on an Amazon DynamoDB table in which each entry is limited to 400 KB only.

The option that says: Store the data files in an Amazon EC2 instance with an encrypted EBS volume. Use AWS KMS to encrypt the EBS volume and enable automatic key rotation is incorrect as this entails more management overhead as you need to provision your own EC2 instance. Amazon S3 is also more durable compared to a single Amazon EC2 instance with EBS volume.

 

References:

https://docs.aws.amazon.com/kms/latest/developerguide/services-s3.html

https://docs.aws.amazon.com/AmazonS3/latest/dev/bucket-encryption.html

https://aws.amazon.com/premiumsupport/knowledge-center/s3-bucket-policy-for-config-rule/

 

Check out these Amazon S3 and AWS KMS Cheat Sheets:

https://tutorialsdojo.com/amazon-s3/

https://tutorialsdojo.com/aws-kms-keys-policy-management-in-aws-kms/


6. Question
Category: CSAP – Security, Compliance, and Governance
A leading insurance firm operates across the AWS Global Infrastructure and has several new members in its development team. The solutions architect was instructed to provision access to certain IAM users who perform application development tasks in the VPC. The access should allow the users to create and configure various AWS resources such as deploying Windows Amazon EC2 servers. In addition, the users should be able to see the permissions in AWS Organizations to view information about the user’s organization, including the master account email and organization limitations.

Which of the following should the solutions architect implement to follow the standard security advice of granting the least privilege?


Create a new IAM role and attach the AdministratorAccess AWS managed policy to it. Assign the IAM Role to the IAM users.

Attach the PowerUserAccess AWS managed policy to the IAM users.

Attach the AdministratorAccess AWS managed policy to the IAM users.

Create a new IAM role and attach the SystemAdministrator AWS managed policy to it. Assign the IAM Role to the IAM users.
Incorrect
AWS managed policies for job functions are designed to closely align to common job functions in the IT industry. You can use these policies to easily grant the permissions needed to carry out the tasks expected of someone in a specific job function. These policies consolidate permissions for many services into a single policy that’s easier to work with than having permissions scattered across many policies.

AWS Managed Policies

There are a lot of available AWS Managed Policies that you can directly attach to your IAM Users, such as Administrator, Billing, Database Administrator, Data Scientist, Developer Power User, Network Administrator, Security Auditor, System Administrator and many others.

For Administrators, you can use the AWS managed policy name: AdministratorAccess if you want to provision full access to a specific IAM User. This will enable the user to delegate permissions to every service and resource in AWS as this policy grants all actions for all AWS services and for all resources in the account.

For Developer Power Users, you can use the AWS managed policy name: PowerUserAccess if you have users who perform application development tasks. This policy will enable them to create and configure resources and services that support AWS aware application development. The first statement of this policy uses the NotAction element to allow all actions for all AWS services and for all resources except AWS Identity and Access Management and AWS Organizations. The second statement grants IAM permissions to create a service-linked role. This is required by some services that must access resources in another service, such as an Amazon S3 bucket. It also grants Organizations permissions to view information about the user’s organization, including the master account email and organization limitations.

Therefore, the correct answer is: Attach the PowerUserAccess AWS managed policy to the IAM users.

The options that say: Attach the AdministratorAccess AWS managed policy to the IAM users and Create a new IAM role and attach the AdministratorAccess AWS managed policy to it. Assign the IAM Role to the IAM users are incorrect. Although an AdministratorAccess policy can meet the requirement, it is simply more suitable to attach a PowerUserAccess to the IAM users since this policy can provide the required access. Take note that you have to follow the standard security best practice of granting the least privilege. In addition, a managed policy can be directly attached to your IAM Users, which is one of the reasons why the latter option is incorrect.

The option that says: Create a new IAM role and attach the SystemAdministrator AWS managed policy to it. Assign the IAM Role to the IAM users is incorrect because the SystemAdministrator managed policy typically does not have AWS Organizations permissions to view information about the user’s organization, such as the master account email or the organization limitations. In this scenario, you have to use PowerUserAccess instead.

 

References:

https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_managed-vs-inline.html

https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_job-functions.html?shortFooter=true#access_policies_job-functions_create-policies

 

Check out this AWS IAM Cheat Sheet:

https://tutorialsdojo.com/aws-identity-and-access-management-iam/


7. Question
Category: CSAP – Cost-Optimized Architecture Design
An analytics company provides big data services to various clients worldwide. For performance-testing activities, a Big Data Analytics application is using an Elastic MapReduce cluster which will only be run once. The cluster is designed to ingest 20 TB of data with a total of 30 EC2 instances and is expected to run for about 48 hours.

Which of the following options is the most cost-effective architecture to implement for this scenario without sacrificing data integrity?

For both the master and core nodes, use Reserved EC2 instances. For the task nodes, use Spot EC2 instances.
Use a combination of On-Demand instance and Spot Instance types for both the master and core nodes. Use On-Demand EC2 instances for the task nodes.
Use On-Demand instances for the core nodes. Use Reserved EC2 instances for the master node and Spot EC2 instances for the task nodes.
For both the master and core nodes, use On-Demand EC2 instances. For the task nodes, use Spot EC2 instances.
Incorrect
When you set up a cluster, you choose a purchasing option for EC2 instances. You can choose On-Demand Instances, Spot Instances, or both. With On-Demand Instances, you pay for compute capacity by the hour. Optionally, you can have these On-Demand Instances use Reserved Instance or Dedicated Instance purchasing options.

With Reserved Instances, you make a one-time payment for an instance to reserve capacity. Dedicated Instances are physically isolated at the host hardware level from instances that belong to other AWS accounts. After you purchase a Reserved Instance, if all of the following conditions are true, Amazon EMR uses the Reserved Instance when a cluster launches:

– An On-Demand Instance is specified in the cluster configuration that matches the Reserved Instance specification.

– The cluster is launched within the scope of the instance reservation (the Availability Zone or Region).

– The Reserved Instance capacity is still available.

Spot Instances in Amazon EMR provide an option for you to purchase Amazon EC2 instance capacity at a reduced cost as compared to On-Demand purchasing. The disadvantage of using Spot Instances is that instances may terminate unpredictably as prices fluctuate.



With the uniform instance group configuration, you can have up to a total of 48 task instance groups. The ability to add instance groups in this way allows you to mix EC2 instance types and pricing options, such as On-Demand Instances and Spot Instances. This gives you the flexibility to respond to workload requirements in a cost-effective way.

With the instance fleet configuration, the ability to mix instance types and purchasing options are built-in, so there is only one task instance fleet.

Because Spot Instances are often used to run task nodes, Amazon EMR has default functionality for scheduling YARN jobs so that running jobs do not fail when task nodes running on Spot Instances are terminated. Amazon EMR does this by allowing application master processes to run only on core nodes. The application master process controls running jobs and needs to stay alive for the life of the job.

On-Demand instances cost more than Spot instances, which is why it is better to use Spot Instances for the task nodes to save costs. However, using Spot Instances for the master and core nodes is not recommended since a Spot Instance can potentially become unavailable during the 48-hour process.

Hence, this option is the correct answer: For both the master and core nodes, use On-Demand EC2 instances. For the task nodes, use Spot EC2 instances.

Remember that in this scenario, the processing will only take 48 hours. That is why it is not suitable to use Reserved Instances since the minimum reservation for this instance purchasing option is 1 year.

Therefore, the following options are incorrect:

– Use On-Demand instances for the core nodes. Use Reserved EC2 instances for the master node and Spot EC2 instances for the task nodes.

– For both the master and core nodes, use Reserved EC2 instances. For the task nodes, use Spot EC2 instances.

The option that says: Use a combination of On-Demand instance and Spot Instance types for both the master and core nodes. Use On-Demand EC2 instances for the task nodes is incorrect because using On-Demand EC2 instances for the task nodes is not cost-efficient. A better setup is to use Spot Instances for the task nodes.

 

References:

https://d1.awsstatic.com/whitepapers/total-cost-of-operation-benefits-using-aws.pdf#page=11

https://docs.aws.amazon.com/emr/latest/ManagementGuide/emr-instance-purchasing-options.html

https://docs.aws.amazon.com/emr/latest/ManagementGuide/emr-master-core-task-nodes.html

 

Check out this Amazon EMR Cheat Sheet:

https://tutorialsdojo.com/amazon-emr/


8. Question
Category: CSAP – Security, Compliance, and Governance
A company recently patched a vulnerability in its web application hosted on AWS. The solutions architect was tasked with improving the security of the company’s AWS resources and securing the web applications from common web vulnerabilities and cyberattacks. One example is a Distributed Denial of Service (DDoS) attack, in which numerous incoming traffic sources from many different locations simultaneously target the company’s web application and flood the network with bogus requests.

Which of the following options are recommended strategies for reducing DDoS attack surface and minimizing the blast radius in the cloud infrastructure? (Select TWO.)

Add Elastic Load Balancing and Auto Scaling to your Amazon EC2 instances to improve availability and scalability. Use extra-large EC2 instances to accommodate a surge of incoming traffic caused by a DDoS attack and utilize AWS Systems Manager Session Manager to filter all client-side web sessions to your instances.
Allow versioning in your Amazon S3 bucket. Ensure the OS on all your Amazon EC2 instances is properly patched using AWS Systems Manager Patch Manager.
Always add a security group that only allows certain ports and authorized servers, and protect your origin servers by putting them behind an Amazon CloudFront distribution. Enable AWS Shield Advanced, which provides enhanced DDoS attack detection and monitoring for application-layer traffic to your AWS resources.
Deploy AWS Network Firewall to inspect and filter traffic within the VPC. Configure stateful firewall rules to block suspicious connections and use AWS Firewall Manager to centrally enforce the rules across multiple AWS accounts.
Configure the Network Access Control Lists (ACLs) to only allow the required ports to your network. Identify and block common DDoS request patterns to effectively mitigate a DDoS attack by using AWS WAF.
Incorrect
Another important consideration when architecting on AWS is to limit the opportunities that an attacker may have to target your application. For example, if you do not expect an end-user to interact directly with certain resources, you will want to make sure that those resources are not accessible from the Internet. Similarly, if you do not expect end-users or external applications to communicate with your application on certain ports or protocols, you will want to make sure that traffic is not accepted. This concept is known as attack surface reduction. Resources that are not exposed to the Internet are more difficult to attack, which limits the options an attacker might have to target the availability of your application.

AWS WAF and Shield

AWS Shield is a managed DDoS protection service that is available in two tiers: Standard and Advanced. AWS Shield Standard applies always-on detection and inline mitigation techniques, such as deterministic packet filtering and priority-based traffic shaping, to minimize application downtime and latency. AWS Shield Standard is included automatically and transparently to your Elastic Load Balancing load balancers, Amazon CloudFront distributions, and Amazon Route 53 resources at no additional cost. When you use these services that include AWS Shield Standard, you receive comprehensive availability protection against all known infrastructure layer attacks. Customers who have the technical expertise to manage their own monitoring and mitigation of application layer attacks can use AWS Shield together with AWS WAF rules to create a comprehensive DDoS attack mitigation strategy.

Hence, the correct answers are:

– Always add a security group that only allows certain ports and authorized servers, and protect your origin servers by putting them behind an Amazon CloudFront distribution. Enable AWS Shield Advanced, which provides enhanced DDoS attack detection and monitoring for application-layer traffic to your AWS resources.

– Configure the Network Access Control Lists (ACLs) to only allow the required ports to your network. Identify and block common DDoS request patterns to effectively mitigate a DDoS attack by using AWS WAF.

These solutions are best practices for reducing the DDoS attack surface, which then limits the extent to which your application is exposed. Using AWS Shield together with AWS WAF rules provides a comprehensive DDoS attack mitigation strategy.

The option that says: Add Elastic Load Balancing and Auto Scaling to your Amazon EC2 instances to improve availability and scalability. Use extra large EC2 instances to accommodate a surge of incoming traffic caused by a DDoS attack and utilize AWS Systems Manager Session Manager to filter all client-side web sessions to your instances is incorrect. Although it improves the scalability of your network in case of an ongoing DDoS attack, it simply absorbs the heavy application layer traffic and doesn’t minimize the attack surface in your cloud architecture. In addition, AWS Systems Manager Session Manager is primarily used to provide secure and auditable instance management without the need to open inbound ports, maintain bastion hosts, or manage SSH keys, but not to filter client-side web sessions.

The option that says: Allow versioning in your Amazon S3 bucket. Ensure the OS on all your Amazon EC2 instances is properly patched using AWS Systems Manager Patch Manager is incorrect because S3 Versioning and Systems Manager Patch Manager are security and operational best practices that help protect data and maintain systems, but they do not directly reduce the DDoS attack surface or minimize the blast radius of a DDoS attack.

The option that says: Deploy AWS Network Firewall to inspect and filter traffic within the VPC. Configure stateful firewall rules to block suspicious connections and use AWS Firewall Manager to centrally enforce the rules across multiple AWS accounts is incorrect because AWS Network Firewall and AWS Firewall Manager primarily improve network security and centralized management, but recommended services such as CloudFront, AWS Shield, AWS WAF, security groups, and Network ACLs are primary mechanisms for reducing DDoS attack surface and mitigating DDoS attacks.

 

References:

https://aws.amazon.com/answers/networking/aws-ddos-attack-mitigation/

https://docs.aws.amazon.com/whitepapers/latest/aws-best-practices-ddos-resiliency/mitigation-techniques.html

https://d1.awsstatic.com/whitepapers/Security/DDoS_White_Paper.pdf

 

Check out these AWS Shield and AWS WAF Cheat Sheets:

https://tutorialsdojo.com/aws-shield/

https://tutorialsdojo.com/aws-waf/

 

Tutorials Dojo’s AWS Certified Solutions Architect Professional Exam Study Guide:

https://tutorialsdojo.com/aws-certified-solutions-architect-professional/


9. Question
Category: CSAP – Security, Compliance, and Governance
A financial services company operates a multi-account AWS environment managed by AWS Control Tower. The security team must centralize the management of compliance and security findings across all accounts. The solution should implement preventive, detective, and responsive controls to align with AWS best practices for securing multi-account environments and ensuring compliance with organizational policies.

Which of the following options will meet the given requirements?

Create a new member account in AWS Organizations. Enable AWS Security Hub and designate the account as the delegated administrator.
Configure a delegated administrator account to create an AWS CloudTrail Lake data store that collects CloudTrail management events from all AWS accounts, and use the queried event data as the primary mechanism to centralize compliance and security findings.
Set up Amazon GuardDuty in each account and export the findings to a central Amazon S3 bucket for aggregation and analysis.
Configure the AWS Control Tower management account to use an AWS CloudFormation StackSet with the automatic deployment option enabled to deploy Amazon Detective across all existing and newly created AWS accounts.
Incorrect
AWS Security Hub is a security service that provides a comprehensive view of an organization’s security posture. It collects and aggregates findings from multiple AWS services like Amazon GuardDuty, AWS Config, Amazon Inspector, and partner solutions. Security Hub enables centralization of findings, making it easier to monitor and manage security compliance across accounts.

AWS Security Hub

AWS Organizations allows central management of multiple AWS accounts. It supports service delegation, enabling specific accounts to act as delegated administrators for various AWS services, including Security Hub. This helps streamline security operations by consolidating security management into a single account.

A delegated administrator account is a member account within an AWS Organization that has been assigned the authority to manage specific services on behalf of the management account. For AWS Security Hub, the delegated administrator can:

Enable Security Hub across all member accounts.
Aggregate findings from all accounts into the delegated administrator account.
Provide a unified security view, reducing the need for individual account management and aligning with AWS best practices.
Hence, the correct answer is: Create a new member account in AWS Organizations. Enable AWS Security Hub and designate the account as the delegated administrator. AWS Security Hub is the AWS-recommended service for centralizing compliance and security findings across multiple accounts. It integrates with GuardDuty, Inspector, Macie, IAM Access Analyzer, and AWS Config, providing preventive, detective, and responsive controls. Using a delegated administrator account aligns with AWS best practices for multi-account environments managed by AWS Control Tower.

The option that says: Configure the AWS Control Tower management account to use an AWS CloudFormation StackSet with the automatic deployment option enabled to deploy Amazon Detective across all existing and newly created AWS accounts is incorrect because Amazon Detective is primarily an investigation tool. It helps analyze and visualize findings, but does not centralize compliance/security findings or provide preventive and responsive controls. It’s useful after findings exist, not for managing compliance across accounts.

The option that says: Configure a delegated administrator account to create an AWS CloudTrail Lake data store that collects CloudTrail management events from all AWS accounts, and use the queried event data as the primary mechanism to centralize compliance and security findings is incorrect because CloudTrail Lake is typically used for event analysis and auditing. It helps with detective controls but does not provide preventive or responsive controls. It is not intended to be the central hub for compliance/security findings across accounts.

The option that says: Set up Amazon GuardDuty in each account and export the findings to a central Amazon S3 bucket for aggregation and analysis is incorrect because this approach would typically result in a significant amount of manual effort and administrative overhead. While Amazon GuardDuty can detect threats, manually exporting and aggregating findings is not efficient or scalable for a multi-account environment.

 

References:

https://docs.aws.amazon.com/securityhub/latest/userguide/what-is-securityhub.html 

https://docs.aws.amazon.com/securityhub/latest/userguide/securityhub-accounts.html

https://docs.aws.amazon.com/securityhub/latest/userguide/designate-orgs-admin-account.html

https://docs.aws.amazon.com/prescriptive-guidance/latest/aws-security-controls/security-control-types.html

 

Check out these AWS Security Hub and AWS Organizations Cheat Sheets:

https://tutorialsdojo.com/aws-security-hub/

https://tutorialsdojo.com/aws-organizations/


10. Question
Category: CSAP – Architecture Design and Implementation Built for the Cloud
A media company runs its new content management system (CMS) on a Windows-based Amazon EC2 instance. The company also utilizes Amazon Personalize to generate tailored article recommendations for its website subscribers. The CMS is currently configured as a test setup running on a single instance. After a few weeks of testing, the application will be deployed in a production environment. For high availability, the application will be hosted on at least three EC2 instances across multiple Availability Zones. The current test EC2 instance has a 1 TB Amazon Elastic Block Store (Amazon EBS) volume as its root device. This is where all the static content is stored.

The solutions architect must ensure that all instances will have the same data at all times for the application to work properly. The filesystem must also support Windows ACLs to control access to file contents. Additionally, all instances must be joined to the company’s Active Directory domain. The solution should have the least amount of management overhead.

Which of the following options should the Solutions Architect implement to meet the company’s requirements?

Create an Amazon Machine Image (AMI) of the test EC2 instance. Use the AMI for an Auto Scaling group with a minimum size of three instances that spans three Availability Zones (AZs). Create an Amazon Elastic File System (Amazon EFS) volume. Write a user data script to join the instances to the AD domain and mount the EFS share upon boot-up.
Create an Amazon Machine Image (AMI) of the test EC2 instance. Use the AMI for an Auto Scaling group with a minimum size of three instances that spans three Availability Zones (AZs). Create an Amazon FSx for Lustre filesystem that will be used for shared storage. Write a user data script to join the instances to the AD domain and mount the Amazon EFS share upon boot-up.
Deploy a new Windows AMI for an Auto Scaling group with a minimum size of three instances and spans across three Availability Zones (AZs). Use an EBS volume with Multi-Attach enabled to allow multiple EC2 instances to share the volume. Write a user data script to install the CMS application and join the instances to the AD domain.
Deploy a new Windows AMI for an Auto Scaling group with a minimum size of three instances and spans across three Availability Zones (AZs). Create an Amazon FSx for Windows File Server file system that will be used for shared storage. Write a user data script to install the CMS application, mount the FSx for Windows File Server file system and join the instances to the AD domain.
Incorrect
Amazon FSx for Windows File Server provides fully managed Microsoft Windows file servers, backed by a fully native Windows file system. FSx for Windows File Server has the features, performance, and compatibility to easily lift and shift enterprise applications to the AWS Cloud.

Amazon FSx supports a broad set of enterprise Windows workloads with fully managed file storage built on Microsoft Windows Server. Amazon FSx has native support for Windows file system features and for the industry-standard Server Message Block (SMB) protocol to access file storage over a network.

As a fully managed service, FSx for Windows File Server eliminates the administrative overhead of setting up and provisioning file servers and storage volumes. Additionally, Amazon FSx keeps Windows software up to date, detects and addresses hardware failures, and performs backups.

AWS Direct Connect to Amazon FSx for Windows File Server architecture diagram

AWS recommends using a staging environment with the same configuration as your production environment. For example, use the same Active Directory (AD) and networking configurations, file system size and configuration, and Windows features, such as data deduplication and shadow copies. Running test workloads in a staging environment that simulates your desired production traffic helps the process run smoothly.

Hence, the correct answer is: Deploy a new Windows AMI for an Auto Scaling group with a minimum size of three instances and spans across three Availability Zones (AZs). Create an Amazon FSx for Windows File Server file system that will be used for shared storage. Write a user data script to install the CMS application, mount the FSx for Windows File Server file system and join the instances to the AD domain. Amazon FSx for Windows File Server is a scalable file storage that is accessible over the SMB protocol. Since it is built on Windows Server, it natively supports administrative features such as user quotas, end-user file restore, and Microsoft Active Directory integration.

The option that says: Create an Amazon Machine Image (AMI) of the test EC2 instance. Use the AMI for an Auto Scaling group with a minimum size of three instances that spans three Availability Zones (AZs). Create an Amazon Elastic File System (Amazon EFS) volume. Write a user data script to join the instances to the AD domain and mount the EFS share upon boot-up is incorrect. Amazon EFS uses the NFS protocol which is primarily used by Linux AMIs. This filesystem does not support Windows ACLs.

The option that says: Create an Amazon Machine Image (AMI) of the test EC2 instance. Use the AMI for an Auto Scaling group with a minimum size of three instances that spans three Availability Zones (AZs). Create an Amazon FSx for Lustre filesystem that will be used for shared storage. Write a user data script to join the instances to the AD domain and mount the Amazon EFS share upon boot-up is incorrect. Amazon FSx for Lustre is POSIX-compliant file system that runs on Lustre. It can only be used by Linux-based instances.

The option that says: Deploy a new Windows AMI for an Auto Scaling group with a minimum size of three instances and spans across three Availability Zones (AZs). Use an EBS volume with Multi-Attach enabled to allow multiple EC2 instances to share the volume. Write a user data script to install the CMS application and join the instances to the AD domain is incorrect. This is not an ideal solution because Multi-Attach EBS volumes can only be attached to instances within the same Availability Zone.

 

References:

https://docs.aws.amazon.com/fsx/latest/WindowsGuide/managing-storage-capacity.html

https://docs.aws.amazon.com/fsx/latest/WindowsGuide/what-is.html

https://docs.aws.amazon.com/fsx/latest/WindowsGuide/getting-started.html

 

Check out this Amazon FSx Cheat Sheet:

https://tutorialsdojo.com/amazon-fsx/

 

Check out this Amazon EFS, Amazon FSx for Windows, and Amazon FSx for Lustre Comparison:

https://tutorialsdojo.com/amazon-efs-vs-amazon-fsx-for-windows-vs-amazon-fsx-for-lustre/


11. Question
Category: CSAP – Security, Compliance, and Governance
A digital consulting firm develops and maintains cloud-based applications for its clients, with each client’s workloads hosted in a separate AWS account. The firm operates its own AWS account and has administrative access to all client accounts. As its client portfolio expands, the security team is finding it increasingly difficult to investigate security findings across multiple accounts. The firm needs to centralize security monitoring to identify AWS resources that grant access to external IAM principals and determine whether publicly accessible Amazon S3 buckets contain sensitive information.

Which approach should the firm implement to address these security requirements while minimizing administrative effort?

Establish cross-account IAM roles in the client accounts to deliver findings from Amazon Detective, AWS Audit Manager, and Amazon Macie to a centralized S3 bucket. Configure an AWS Lambda function to process incoming findings and present the inspection results through Amazon CloudWatch dashboards.
Establish centralized security monitoring through AWS Organizations and AWS Security Hub. Enable AWS Identity and Access Management Access Analyzer and Amazon GuardDuty across all client accounts. Configure GuardDuty Malware Protection for S3 to inspect newly uploaded objects and consolidate the resulting findings in Security Hub.
Establish an organization through AWS Organizations and place the client accounts in a dedicated Organizational Unit (OU). Enroll the client accounts as members in AWS Security Hub. Enable Amazon Macie, AWS Identity and Access Management Access Analyzer, and AWS CloudTrail across the firm's account and all client accounts. Review the security findings centrally through Security Hub.
Organize the client accounts into an Organizational Unit (OU) using AWS Organizations. Enable Amazon Macie, AWS Config, and AWS CloudTrail across all accounts. Configure Config managed rules to evaluate cross-account resource permissions and consolidate security findings through AWS Security Hub.
Incorrect
AWS Security Hub CSPM supports integrations with several other AWS services. These integrations can help you get a comprehensive view of security and compliance across your AWS environment.

If your AWS environment has multiple accounts, you can treat the accounts that use AWS Security Hub CSPM as member accounts and associate them with a single administrator account. The administrator can monitor your overall security posture and take allowed actions on member accounts. The administrator can also perform various account management and administration tasks at scale, such as monitoring estimated usage costs and assessing account quotas.

You can associate member accounts with an administrator in two ways: by integrating Security Hub CSPM with AWS Organizations or by manually sending and accepting membership invitations in Security Hub CSPM.

With manual account management, you designate an account as the Security Hub CSPM administrator. The administrator account can view data in member accounts and take certain actions on member account findings. The Security Hub CSPM administrator invites other accounts to be member accounts, and the administrator-member relationship is established when a prospective member account accepts the invitation.

IAM Access Analyzer helps you identify the resources in your organization and accounts, such as Amazon S3 buckets or IAM roles, shared with an external entity. This helps you identify unintended access to your resources and data, which can be a security risk. IAM Access Analyzer identifies resources shared with external principals by using logic-based reasoning to analyze the resource-based policies in your AWS environment.

When Amazon Macie performs automated sensitive data discovery, it creates a sensitive data finding for each Amazon Simple Storage Service (Amazon S3) object that it finds sensitive data in. A sensitive data finding is a detailed report of sensitive data that Macie found in an S3 object. A finding doesn’t include the sensitive data that Macie found. Instead, it provides information you can use for further investigation and remediation, as needed.

Centralized AWS Security Monitoring visual workflow

In the given scenario, the consulting firm must centrally monitor security findings across multiple AWS accounts, identify resources that provide access to external IAM principals, determine whether publicly accessible S3 buckets contain sensitive information, and minimize administrative effort. AWS Organizations provides centralized multi-account management, AWS Security Hub aggregates findings across accounts, IAM Access Analyzer identifies resources that allow external or public access, and Amazon Macie discovers and classifies sensitive data in Amazon S3. Findings from both IAM Access Analyzer and Amazon Macie can be centralized and reviewed through Security Hub.

Hence, the correct answer is: Establish an organization through AWS Organizations and place the client accounts in a dedicated Organizational Unit (OU). Enroll the client accounts as members in AWS Security Hub. Enable Amazon Macie, AWS Identity and Access Management Access Analyzer, and AWS CloudTrail across the firm’s account and all client accounts. Review the security findings centrally through Security Hub.

The option that says: Establish cross-account IAM roles in the client accounts to deliver findings from Amazon Detective, AWS Audit Manager, and Amazon Macie to a centralized S3 bucket. Configure an AWS Lambda function to process incoming findings and present the inspection results through Amazon CloudWatch dashboards is incorrect because Amazon Detective is primarily designed for security investigations and root-cause analysis, while AWS Audit Manager is used to collect evidence for compliance audits. Neither service is intended to identify resources that grant access to external IAM principals. In addition, creating custom cross-account data collection, Lambda processing, and CloudWatch dashboards increases operational complexity and administrative effort, which conflicts with the requirement to minimize administration.

The option that says: Organize the client accounts into an Organizational Unit (OU) using AWS Organizations. Enable Amazon Macie, AWS Config, and AWS CloudTrail across all accounts. Configure Config managed rules to evaluate cross-account resource permissions and consolidate security findings through AWS Security Hub is incorrect because although Amazon Macie can typically help identify sensitive data in Amazon S3 and Security Hub can centralize findings, AWS Config is not the most appropriate service for identifying AWS resources that grant access to external IAM principals. AWS Identity and Access Management (IAM) Access Analyzer is purpose-built to detect external and public access to supported AWS resources, making it a more suitable and lower-effort solution for this requirement.

The option that says: Establish centralized security monitoring through AWS Organizations and AWS Security Hub. Enable AWS Identity and Access Management Access Analyzer and Amazon GuardDuty across all client accounts. Configure GuardDuty Malware Protection for S3 to inspect newly uploaded objects and consolidate the resulting findings in Security Hub is incorrect because IAM Access Analyzer can identify resources that grant access to external IAM principals, but GuardDuty Malware Protection for S3 focuses on detecting malware in uploaded S3 objects. It does not discover or classify sensitive data such as personally identifiable information (PII), financial data, or credentials stored in S3 buckets. Amazon Macie is the AWS service designed for sensitive data discovery and classification in Amazon S3.

 

References:

https://docs.aws.amazon.com/securityhub/latest/userguide/securityhub-internal-providers.html

https://docs.aws.amazon.com/securityhub/latest/userguide/securityhub-accounts.html

https://docs.aws.amazon.com/IAM/latest/UserGuide/what-is-access-analyzer.html

https://docs.aws.amazon.com/macie/latest/user/discovery-asdd-results-s3-findings.html

 

Check out this AWS Security Hub Cheat Sheet:

https://tutorialsdojo.com/aws-security-hub/


12. Question
Category: CSAP – Cost-Optimized Architecture Design
A travel booking company runs its main web application on the AWS cloud. Its trip planner website provides timetables, travel alerts, and other public transportation information for trains, buses, ferries, and trams. The front-end tier is composed of an ALB in front of an Auto Scaling group of Amazon EC2 instances deployed across 3 Availability Zones and a Multi-AZ RDS for its database tier. When there are sporting events and popular concerts to be held in a city, the usage of the trip planner application spikes which causes the application servers to reach utilization of over 90%. The solutions architect must ensure that the website can quickly recover in the event that one of its Availability Zones failed during its peak usage.

Which of the following is the most cost-effective architectural design that should be implemented for this website to maintain high availability?

Increase the capacity and scaling thresholds of the Auto Scaling group to allow the application servers to scale up across all Availability Zones, which will lower the aggregate utilization of the EC2 instances. Use Reserved Instances to handle the steady-state load and a combination of On-Demand and Spot Instances to process the peak load. When the peak usage is over, scale down the number of the On-Demand and Spot instances.
To have the most cost-effective architecture, replace all of the Reserved and On-Demand EC2 instances with Spot instances across all Availability Zones. Configure an Auto Scaling group in one of the AZs for scalability.
Deploy six Reserved and Spot EC2 Instances in each of the 3 Availability Zones. In this way, the remaining two Availability Zones can handle the load left behind by the Availability Zone that went down.
Deploy one On-Demand EC2 instance and two Spot EC2 Instances in each of the 3 Availability Zones. In case that one Availability Zone fails, the remaining two Availability Zones can handle the peak load.
Incorrect
Remember that Spot Instances are the most cost-effective type of instances that you can choose. However, this is not suitable for applications with steady state usage.

Amazon EC2 Spot instances allow you to request spare Amazon EC2 computing capacity for up to 90% off the On-Demand price. Spot instances are recommended for:

– Applications that have flexible start and end times

– Applications that are only feasible at very low compute prices

– Users with urgent computing needs for large amounts of additional capacity



On-Demand instances are recommended for:

– Users that prefer the low cost and flexibility of Amazon EC2 without any up-front payment or long-term commitment

– Applications with short-term, spiky, or unpredictable workloads that cannot be interrupted

– Applications being developed or tested on Amazon EC2 for the first time

Reserved Instances are recommended for:

– Applications with steady state usage

– Applications that may require reserved capacity

– Customers that can commit to using EC2 over a 1 or 3 year term to reduce their total computing costs

The option that says: Increase the capacity and scaling thresholds of the Auto Scaling group to allow the application servers to scale up across all Availability Zones, which will lower the aggregate utilization of the EC2 instances. Use Reserved Instances to handle the steady-state load and a combination of On-Demand and Spot Instances to process the peak load. When the peak usage is over, scale down the number of the On-Demand and Spot instances is correct because by using Auto Scaling, you allow the application servers to scale up across all Availability Zones and handle the additional load. The combination of On-Demand and Spot Instances to process the peak load is a cost-effective solution because when the peak usage is over, you can scale down the number of your instances to save costs.

The option that says: Deploy six Reserved and Spot EC2 Instances in each of the 3 Availability Zones. In this way, the remaining two Availability Zones can handle the load left behind by the Availability Zone that went down is incorrect because having 6 Reserved Instances are still costly even if you add a Spot instance on each Availability Zone. You should also use an Auto Scaling group in order to properly scale your compute resources in accordance with your incoming traffic.

The option that says: Deploy one On-Demand EC2 instance and two Spot EC2 Instances in each of the 3 Availability Zones. In case that one Availability Zone fails, the remaining two Availability Zones can handle the peak load is incorrect because although this is a cost-effective solution, it doesn’t use Auto Scaling and hence, the availability of the website is at risk. If the On-Demand instance fails then the Availability Zone is only left with 2 Spot instances, which would not be able to handle the steady state usage.

The option that says: To have the most cost-effective architecture, replace all of the Reserved and On-Demand EC2 instances with Spot instances across all Availability Zones. Configure an Auto Scaling group in one of the AZs for scalability is incorrect because although this is the most cost-effective solution, it is also the most unstable one considering that a Spot instance can be interrupted and hence, the availability of the website is compromised.

 

References:

https://aws.amazon.com/ec2/pricing

https://aws.amazon.com/ec2/spot/

 

Check out this Amazon EC2 Cheat Sheet:

https://tutorialsdojo.com/amazon-elastic-compute-cloud-amazon-ec2/


13. Question
Category: CSAP – Operational Excellence and Automation
A leading financial company owns multiple AWS accounts that are consolidated under one AWS Organization. To ensure that tags are always added when users create any resources across all accounts, the solutions architect should enforce the use of centralized resource provisioning tools and infrastructure-as-code templates that apply tags automatically upon resource creation across all account.

Which of the following options are the recommended actions to achieve the company requirements? (Select TWO.)

Set up AWS Service Catalog to tag the provisioned resources with corresponding unique identifiers for portfolio, product, and users.
Set up AWS Config to add the corresponding tags to your resources right from the very moment that they are created.
Set up AWS Systems Manager Automation to automatically add tags to your provisioned resources.
Set up the CloudFormation Resource Tags property to apply tags to certain resource types upon creation.
Set up AWS generated tags by activating it in the Billing and Cost Management console of the member account.
Incorrect
AWS offers a variety of tools to help you implement proactive tag governance practices by ensuring that tags are consistently applied when resources are created.

AWS CloudFormation provides a common language for provisioning all the infrastructure resources in your cloud environment. CloudFormation templates are simple text files that create AWS resources in an automated and secure manner. When you create AWS resources using AWS CloudFormation templates, you can use the CloudFormation Resource Tags property to apply tags to certain resource types upon creation.

AWS Service Catalog allows organizations to create and manage catalogs of IT services that are approved for use on AWS. These IT services can include everything from virtual machine images, servers, software, and databases to complete multi-tier application environments. AWS Service Catalog enables a self-service capability for users, allowing them to provision the services they need while also helping you to maintain consistent governance – including the application of required tags and tag values.

AWS Identity and Access Management (IAM) enables you to manage access to AWS services and resources securely. Using IAM, you can create and manage AWS users and groups, and use permissions to allow or deny their access to AWS resources. When you create IAM policies, you can specify resource-level permissions, which include specific permissions for creating and deleting tags. In addition, you can include condition keys, such as aws:RequestTag and aws:TagKeys, which will prevent resources from being created if specific tags or tag values are not present.



With AWS Service Catalog, you can create products that represent the resources you want to provision, and you can define tagging policies for those products. When users provision resources through Service Catalog, the resources will be automatically tagged according to the defined tagging policies. This ensures that resources are consistently tagged with the required identifiers for portfolio, product, and users across all accounts.

AWS CloudFormation allows you to provision and manage AWS resources using infrastructure-as-code templates. The Resource Tags property in CloudFormation templates enables you to specify tags that should be applied to resources upon creation. This option aligns with the company’s requirements for centralized resource provisioning and automatic tagging using infrastructure-as-code templates.

Therefore, the correct answers are:

– Set up AWS Service Catalog to tag the provisioned resources with corresponding unique identifiers for portfolio, product, and users.

– Set up the CloudFormation Resource Tags property to apply tags to certain resource types upon creation.

The option that says: Set up AWS config to add the corresponding tags to your resources right from the very moment that they are created is incorrect. AWS Config is a service that continuously monitors and records your AWS resource configurations, including resource metadata like tags. While AWS Config can help you identify resources that are not compliant with your tagging policies, it does not directly add tags to resources upon creation. Instead, AWS Config is typically used in combination with other services like AWS Lambda or AWS Systems Manager Automation to remediate non-compliant resources by adding missing tags. However, this approach is reactive, as it relies on first detecting resources without the required tags and then triggering a remediation action. Additionally, the requirement in this scenario is to proactively enforce tagging upon resource creation, which is why AWS Config alone is not the recommended solution.

The option that says: Set up AWS generated tags by activating it in the Billing and Cost Management console of the member account is incorrect. While enabling AWS generated tags can be beneficial for cost allocation and management purposes, it does not directly address the requirement of automatically adding tags upon resource creation across all accounts.

The option that says: Set up AWS Systems Manager Automation to automatically add tags to your provisioned resources is incorrect because AWS Systems Manager Automation is a service that allows you to automate common maintenance and deployment tasks across AWS resources. While Automation can be used to add tags to existing resources, it is not designed for automatically tagging resources upon creation. Automation is more suitable for managing and maintaining resources after they have been provisioned, not for the initial resource creation and tagging process. Additionally, it is not designed as a centralized resource provisioning tool or infrastructure-as-code solution, which are the recommended approaches for enforcing tagging upon resource creation in this scenario.

 

References:

https://docs.aws.amazon.com/whitepapers/latest/tagging-best-practices/tagging-best-practices.html

https://aws.amazon.com/about-aws/whats-new/2018/03/aws-service-catalog-announces-autotags-for-automatic-tagging-of-provisioned-resources/

 

Check out this AWS Service Catalog Cheat Sheet:

https://tutorialsdojo.com/aws-service-catalog/


14. Question
Category: CSAP – Security, Compliance, and Governance
A company is modernizing its payment processing application by migrating its workloads to Amazon EC2 instances. The application communicates with an external payment gateway using API keys that are currently maintained in configuration files on on-premises servers. A solutions architect must implement a secure API key management solution that satisfies the following requirements:

Separate API keys must be maintained for development, staging, and production environments.

API key retrieval requests from the centralized storage service must be recorded for security auditing.

A customer managed key must be used to protect the API keys while stored.

Each application environment must be authorized to retrieve only its designated API key.

Which solution meets these requirements in the MOST secure manner?


Store each API key as a SecureString parameter in AWS Systems Manager Parameter Store and encrypt the parameters using a customer managed AWS KMS key. Associate each EC2 instance with an environment-specific IAM role that grants ssm:GetParameter access to its designated parameter and the required kms:Decrypt permission.

Store each API key as a separate secret in AWS Secrets Manager and encrypt the secrets using the AWS managed AWS KMS key for Secrets Manager. Associate each EC2 instance with an environment-specific IAM role that grants secretsmanager:GetSecretValue permission for its designated secret.

Store each API key as a SecureString parameter in AWS Systems Manager Parameter Store and encrypt the parameters using a customer managed AWS KMS key. Create environment-specific IAM users with restricted ssm:GetParameter and kms:Decrypt permissions. Configure the corresponding IAM user credentials on each EC2 instance.

Store the API keys as SecureString parameters in AWS Systems Manager Parameter Store and encrypt them using a customer managed AWS KMS key. Assign a shared IAM role to all EC2 instances with ssm:GetParametersByPath and kms:Decrypt permissions. Organize the parameters into environment-specific hierarchies.
Incorrect
Amazon Textract is a fully managed machine learning service that automatically extracts printed text, handwriting, and other data from scanned documents that goes beyond simple optical character recognition (OCR) to identify, understand, and extract data from forms and tables.

Amazon Textract helps you add document text detection and analysis to your applications. Using Amazon Textract, you can do the following:

-Detect typed and handwritten text in a variety of documents, including financial reports, medical records, and tax forms.

-Extract text, forms, and tables from documents with structured data using the Amazon Textract Document Analysis API.

-Specify and extract information from documents using the Queries feature within the Amazon Textract Analyze Document API.

-Process invoices and receipts with the AnalyzeExpense API.

-Process ID documents, such as driver’s licenses and passports issued by the U.S. government, using the AnalyzeID API.

-Upload and process mortgage loan packages through automatic routing of the document pages to the appropriate Amazon Textract analysis operations using the Analyze Lending workflow.

Amazon Comprehend uses natural language processing (NLP) to extract insights about the content of documents. It develops insights by recognizing the entities, key phrases, language, sentiments, and other common elements in a document. Use Amazon Comprehend to create new products based on understanding the structure of documents.

Amazon Comprehend uses machine learning to help you uncover the insights and relationships in your unstructured data. The service identifies the language of the text; extracts key phrases, places, people, brands, or events; understands how positive or negative the text is; analyzes text using tokenization and parts of speech; and automatically organizes a collection of text files by topic.



Therefore, the correct answer is: Add another tier to the application by using AWS Step Functions and AWS Lambda to facilitate the different stages of processing. Use a combination of Amazon Textract and Amazon Comprehend to perform optical character recognition (OCR) and parse data from the scanned forms. Store the output in another Amazon S3 bucket. Update the application to parse data from the Amazon S3 bucket and send it to the other system via API call.  Amazon Textract uses machine learning service that automatically extracts printed text, handwriting, and other data from scanned documents. Amazon Comprehend uses machine learning to find insights and relationships in text.

The option that says: Add another tier to the application by deploying an open-source optical character recognition (OCR) software on Amazon Elastic Kubernetes (Amazon EKS) to process the uploaded forms. Store the output in another Amazon S3 bucket. Parse the output and send it to an Amazon DynamoDB table. Update the application to get data from the DynamoDB table and send it to the other system via API call is incorrect. This may be possible but is not recommended as it will add operation overhead. The Amazon Textract and Comprehend services are better suited for this scenario.

The option that says: Add another tier to the application by using AWS Step Functions and AWS Lambda to facilitate the different stages of processing. Implement an artificial intelligence and machine learning (AL/ML) service using Amazon Rekognition and Amazon Transcribe to parse information from the scanned forms. Store the output in Amazon DocumentDB. Update the application to parse data from the DocumentDB table and send it to the other system via API call is incorrect. Amazon Rekognition is used for computer vision to extract information from images and videos, not for scanned text forms. Amazon Transcribe is used for automatic speech recognition or adding speech-to-text capabilities to applications.

The option that says: Add another tier to the application by deploying an artificial intelligence and machine learning (AL/ML) model trained using Amazon SageMaker service. Use this model to perform optical character recognition (OCR) on the uploaded forms. Store the output in another Amazon S3 bucket. Update the application to parse data from the Amazon S3 bucket and send it to the other system via API call is incorrect. This may be possible, however, this will require you to create and train a model for performing OCR. AWS already offers Textract and Comprehend services which are better suited for this scenario.

 

References:

https://docs.aws.amazon.com/textract/latest/dg/what-is.html

https://docs.aws.amazon.com/comprehend/latest/dg/what-is.html

https://aws.amazon.com/blogs/machine-learning/building-an-nlp-powered-search-index-with-amazon-textract-and-amazon-comprehend/

 

Check out these AWS Textract and Amazon Comprehend Cheat Sheets:

https://tutorialsdojo.com/amazon-textract/

https://tutorialsdojo.com/amazon-comprehend/


15. Question
Category: CSAP – Resilience, Migration, and Business Continuity
A company is running its main web service in a fleet of Amazon EC2 instances in the us-east-1 AWS Region. To provide corporate employees with secure access to internal administrative tools without a virtual private network, the company utilizes AWS Verified Access. The EC2 instances are launched by an Auto Scaling group behind an Application Load Balancer (ALB). The EC2 instances are spread across multiple Availability Zones. The MySQL database is hosted on an EC2 instance in a private subnet. To improve the resiliency of the web service in case of a disaster, the Solutions Architect must design a data recovery strategy in another region using the available AWS services to lessen the operational overhead. The target RPO is less than a minute, and the target RTO is less than 5 minutes. The Solutions Architect has started to provision the ALB and the Auto Scaling group in the us-west-2 region.

Which of the following steps should be implemented next to achieve the above requirements?

Migrate the database from the EC2 instance to an Amazon Aurora global database. Set the us-east-1 region as the primary database and the us-west-2 region as the secondary database. Configure Amazon Route 53 DNS entry with health checks and failover routing policy to the us-west-2 region.
Migrate the database from the EC2 instance to an Amazon RDS for MySQL instance. Set the us-east-1 region database as the master and configure a cross-Region read replica to the us-west-2 region. Configure Amazon Route 53 DNS entry with health checks and failover routing policy to the us-west-2 region.se as the master and configure a cross-Region read replica to the us-west-2 region. Configure Amazon Route 53 DNS entry with health checks and failover routing policy to the us-west-2 region.
Create a snapshot of the current EC2 database instance and restore the snapshot to the us-west-2 region. Configure the new EC2 instance as MySQL standby database of the us-east-1 instance. Configure Amazon Route 53 DNS entry with failover routing policy to the us-west-2 region.
Migrate the database from the EC2 instance to an Amazon RDS for MySQL instance. Enable Multi-AZ deployment for this database. Configure Amazon Route 53 DNS entry with failover routing policy to the us-west-2 region.
Incorrect
Amazon Aurora Global Database is designed for globally distributed applications, allowing a single Amazon Aurora database to span multiple AWS regions. It replicates your data with no impact on database performance, enables fast local reads with low latency in each region, and provides disaster recovery from region-wide outages.
a

Amazon Aurora Global Database is designed for globally distributed applications, allowing a single Amazon Aurora database to span multiple AWS regions. It replicates your data with no impact on database performance, enables fast local reads with low latency in each region, and provides disaster recovery from region-wide outages.

Critical workloads with a global footprint, such as financial, travel, or gaming applications, have strict availability requirements and may need to tolerate a region-wide outage. Traditionally, this required difficult tradeoffs between performance, availability, cost, and data integrity. Global Database uses storage-based replication with typical latency of less than 1 second, using dedicated infrastructure that leaves your database fully available to serve application workloads. In the unlikely event of a regional degradation or outage, one of the secondary regions can be promoted to read and write capabilities in less than 1 minute.

Amazon Aurora Global Database architecture diagram

Aurora Global Database lets you easily scale database reads across the world and place your applications close to your users. Your applications enjoy quick data access regardless of the number and location of secondary regions, with typical cross-region replication latencies below 1 second. If your primary region suffers a performance degradation or outage, you can promote one of the secondary regions to take read/write responsibilities. An Aurora cluster can recover in less than 1 minute even in the event of a complete regional outage. This provides your application with an effective Recovery Point Objective (RPO) of 1 second and a Recovery Time Objective (RTO) of less than 1 minute, providing a strong foundation for a global business continuity plan.

Amazon Route 53 health checks monitor the health and performance of your web applications, web servers, and other resources. If you have multiple resources that perform the same function, you can configure DNS failover so that Route 53 will route your traffic from an unhealthy resource to a healthy resource. Each health check that you create can monitor one of the following:

– The health of a specified resource, such as a web server

– The status of other health checks

– The status of an Amazon CloudWatch alarm

Hence, the correct answer is: Migrate the database from the EC2 instance to an Amazon Aurora global database. Set the us-east-1 region as the primary database and the us-west-2 region as the secondary database. Configure Amazon Route 53 DNS entry with health checks and failover routing policy to the us-west-2 region.

The option that says: Migrate the database from the EC2 instance to an Amazon RDS for MySQL instance. Set the us-east-1 region database as the master and configure a cross-Region read replica to the us-west-2 region. Configure Amazon Route 53 DNS entry with health checks and failover routing policy to the us-west-2 region is incorrect. Although this is possible, there is no automatic way to promote the read replica in the backup region to the master database. You need to manually configure this, and when you do, the RDS instance will reboot. In this case, you might exceed the RPO of 1 minute and RTO of 5 minutes.

The option that says: Migrate the database from the EC2 instance to an Amazon RDS for MySQL instance. Enable Multi-AZ deployment for this database. Configure Amazon Route 53 DNS entry with failover routing policy to the us-west-2 region is incorrect. Multi-AZ deployment will protect you from outages in a single AZ only. It will not protect your database from regional outages.

The option that says: Create a snapshot of the current EC2 database instance and restore the snapshot to the us-west-2 region. Configure the new EC2 instance as MySQL standby database of the us-east-1 instance. Configure Amazon Route 53 DNS entry with failover routing policy to the us-west-2 region is incorrect. Although this is a possible solution, the requirement is to use the available AWS services for lower operational overhead. This requires extra management effort to set up, configure, and manage the database on the EC2 instance, instead of using a managed Amazon RDS database. Moreover, it won’t be able to satisfy the requirement of providing a 1-minute RPO and 5-minute RTO.

 

References:

https://aws.amazon.com/rds/aurora/global-database/

https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/dns-failover.html

https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/routing-policy.html

 

Check out these Amazon Aurora Cheat Sheets:

https://tutorialsdojo.com/amazon-aurora/

https://tutorialsdojo.com/amazon-aurora-vs-amazon-rds/

Critical workloads with a global footprint, such as financial, travel, or gaming applications, have strict availability requirements and may need to tolerate a region-wide outage. Traditionally this required difficult tradeoffs between performance, availability, cost, and data integrity. Global Database uses storage-based replication with typical latency of less than 1 second, using dedicated infrastructure that leaves your database fully available to serve application workloads. In the unlikely event of a regional degradation or outage, one of the secondary regions can be promoted to read and write capabilities in less than 1 minute.



Aurora Global Database lets you easily scale database reads across the world and place your applications close to your users. Your applications enjoy quick data access regardless of the number and location of secondary regions, with typical cross-region replication latencies below 1 second. If your primary region suffers a performance degradation or outage, you can promote one of the secondary regions to take read/write responsibilities. An Aurora cluster can recover in less than 1 minute even in the event of a complete regional outage. This provides your application with an effective Recovery Point Objective (RPO) of 1 second and a Recovery Time Objective (RTO) of less than 1 minute, providing a strong foundation for a global business continuity plan.

Amazon Route 53 health checks monitor the health and performance of your web applications, web servers, and other resources. If you have multiple resources that perform the same function, you can configure DNS failover so that Route 53 will route your traffic from an unhealthy resource to a healthy resource. Each health check that you create can monitor one of the following:

– The health of a specified resource, such as a web server

– The status of other health checks

– The status of an Amazon CloudWatch alarm

Therefore, the correct answer is: Migrate the database from the Amazon EC2 instance to an Amazon Aurora global database. Set the us-east-1 region as the primary database and the us-west-2 region as the secondary database. Configure Amazon Route 53 DNS entry with health checks and failover routing policy to the us-west-2 region.

The option that says: Migrate the database from the Amazon EC2 instance to an Amazon RDS for MySQL instance. Set the us-east-1 region database as the master and configure a cross-Region read replica to the us-west-2 region. Configure Amazon Route 53 DNS entry with health checks and failover routing policy to the us-west-2 region is incorrect. Although this is possible, there is no automatic way to promote the read replica on the backup region as the master database. You need to manually configure this, and when you do, the RDS instance will reboot. In this case, you might exceed the RPO of 1 minute and RTO of 5 minutes.

The option that says: Migrate the database from the Amazon EC2 instance to an Amazon RDS for MySQL instance. Enable Multi-AZ deployment for this database. Configure Amazon Route 53 DNS entry with failover routing policy to the us-west-2 region is incorrect. Multi-AZ deployment will protect you from outages on single AZ’s only. It will not protect your database from regional outages.

The option that says: Create a snapshot of the current Amazon EC2 database instance and restore the snapshot to the us-west-2 region. Configure the new EC2 instance as MySQL standby database of the us-east-1 instance. Configure Amazon Route 53 DNS entry with failover routing policy to the us-west-2 region is incorrect. Although this is a possible solution, the requirement is to use the available AWS services for lower operational overhead. This requires extra management effort to set up, configure and manage the database on the EC2 instance, instead of using a managed Amazon RDS database. Moreover, it won’t be able to satisfy the requirement of providing a 1-minute RPO and 5-minute RTO.

 

References:

https://aws.amazon.com/rds/aurora/global-database/

https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/dns-failover.html

https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/routing-policy.html

 

Check out these Amazon Aurora Cheat Sheets:

https://tutorialsdojo.com/amazon-aurora/

https://tutorialsdojo.com/amazon-aurora-vs-amazon-rds/

 


16. Question
Category: CSAP – Architecture Design and Implementation Built for the Cloud
A company has recently finished developing a web application that will soon be put into production. Before it is transferred into the production environment, a final test run must be conducted. Only the employees can access the web app – either from the corporate network or from the Internet. The manager instructed the solutions architect to ensure that the EC2 instance hosting the application server will not be exposed to the Internet.

Which of the following options is the recommended implementation to fulfill the company requirements?

1. Use IPsec VPN that would allow your employees to access the network of your application servers.
2. Create a public subnet in your VPC and launch your application servers in it.
1. Launch an Elastic Load Balancer for your EC2 instances that terminates SSL to them.
2. Create a public subnet in your VPC and launch your application servers in it.
1. Use AWS Direct Connect to hook up your employee workstations to the VPC via a private interface.
2. Create a public subnet and place your application servers in it.
1. Configure SSL VPN on the public subnet of your VPC.
2. Install an SSL VPN client software on all employee workstations.
3. Create a private subnet in your VPC and place your application servers in it.
Incorrect
In this scenario, you have a web application which is still under development but you want to enable access to it only for the employees via public Internet. In this scenario, you can implement an SSL VPN solution in which the employees can connect first and once they are authenticated, they will be granted access to the online portal. In this way, you can launch the web servers in the private subnet and still access it over the Internet via the VPN.



Therefore, the correct answer is:

1. Configure SSL VPN on the public subnet of your VPC.

2. Install an SSL VPN client software on all employee workstations.

3. Create a private subnet in your VPC and place your application servers in it.

The following option is incorrect. Even though an IPSec VPN may work, your application servers are still exposed since you launched them in a public subnet:

1. Use IPsec VPN that would allow your employees to access the network of your application servers.

2. Create a public subnet in your VPC and launch your application servers in it.

The following option is incorrect because you don’t need to set up a DirectConnect connection in order to meet the requirement. Additionally, it is costly to maintain this connection considering that it is not required to have a high bandwidth connection between the customer and AWS:

1. Use AWS Direct Connect to hook up your employee workstations to the VPC via a private interface.

2. Create a public subnet and place your application servers in it.

The following option is incorrect because terminating the SSL on the EC2 instance does not meet the requirement.

1. Launch an Elastic Load Balancer for your EC2 instances that terminates SSL to them.

2. Create a public subnet in your VPC and launch your application servers in it.

The application servers are still exposed as it is deployed to a public subnet.

 

References:

https://docs.aws.amazon.com/AmazonVPC/latest/UserGuide/vpn-connections.html

https://aws.amazon.com/marketplace/pp/B00MI40CAE?qid=1532168886060&sr=0-1&ref_=srh_res_product_title

 

Check out this Amazon VPC Cheat Sheet:

https://tutorialsdojo.com/amazon-vpc/


17. Question
Category: CSAP – Operational Excellence and Automation
A company uses an AWS CloudFormation template to deploy its three-tier web application on the AWS Cloud. The CloudFormation template contains a custom AMI value used by the Auto Scaling group of Amazon EC2 instances. Every new version of the application corresponds to a new AMI that needs to be deployed. The company doesn’t want any downtime during the deployment process. The Solutions Architect has been tasked to implement a solution that will streamline its AMI deployment process by performing the following steps:

Update the CloudFormation template to refer to the new AMI.

Launch new EC2 instances from the new AMI by calling the UpdateStack API to replace the old EC2 instances.

Which of the following actions should the Solutions Architect take to achieve the above requirements?


Update the CloudFormation template AWS::AutoScaling::AutoScalingGroup resource section and specify an UpdatePolicy attribute with an AutoScalingRollingUpdate policy.

Update the CloudFormation template AWS::AutoScaling::LaunchConfiguration resource section and specify a DeletionPolicy attribute with MinSuccessfulInstancesPercent of 50.
Create a new CloudFormation change set to view the changes in the new version of the template. Verify that the correct AMI is listed on the change before executing the change set.
Copy the updated template and deploy it to a new CloudFormation stack. After its successful deployment, update the Amazon Route 53 records to point to the new stack and delete the old stack.
Incorrect
AWS CloudFormation gives you an easy way to model a collection of related AWS and third-party resources, provision them quickly and consistently, and manage them throughout their lifecycles, by treating infrastructure as code. You can use a template to create, update, and delete an entire stack as a single unit, as often as you need to, instead of managing resources individually.

The AWS::AutoScaling::AutoScalingGroup resource defines an Amazon EC2 Auto Scaling group, which is a collection of Amazon EC2 instances that are treated as a logical grouping for the purposes of automatic scaling and management.

AWS CloudFormation

When you update the launch template for an Auto Scaling group, this update action does not deploy any change across the running Amazon EC2 instances in the Auto Scaling group. All new instances will get the updated configuration, but existing instances continue to run with the configuration that they were originally launched with. This works the same way as any other Auto Scaling group.

You can add an UpdatePolicy attribute to your stack to perform rolling updates (or replace the group) when a change has been made to the group. Alternatively, you can force a rolling update on your instances at any time after updating the stack by starting an instance refresh.

The UpdatePolicy on the AutoScalingGroup will automatically execute the rolling deployment of the new AMI instances when the Cloudformation template is updated.

To specify how AWS CloudFormation handles rolling updates for an Auto Scaling group, use the AutoScalingRollingUpdate policy. Rolling updates enable you to specify whether AWS CloudFormation updates instances that are in an Auto Scaling group in batches or all at once. For example, suppose you have updated the MaxBatchSize in your stack template’s UpdatePolicy from 1 to 10. This allows you to perform updates without causing downtime to your currently running application.

Therefore, the correct answer is: Update the CloudFormation template AWS::AutoScaling::AutoScalingGroup resource section and specify an UpdatePolicy attribute with an AutoScalingRollingUpdate policy.

The option that says: Create a new CloudFormation change set to view the changes in the new version of the template. Verify that the correct AMI is listed on the change before executing the change set is incorrect. Although this is possible, the existing EC2 instances won’t be replaced this way immediately. The change set will only update the Launch Template with the new AMI and will only be applied to the newly spawned instances, excluding the existing ones.

The option that says: Update the CloudFormation template AWS::AutoScaling::LaunchConfiguration resource section and specify a DeletionPolicy attribute with MinSuccessfulInstancesPercentof 50 is incorrect. This option should have used a CreationPolicy attribute instead of a DeletionPolicy attribute because there is no MinSuccessfulInstancesPercentof element in the DeletionPolicy attribute.

The option that says: Copy the updated template and deploy it to a new CloudFormation stack. After its successful deployment, update the Amazon Route 53 records to point to the new stack and delete the old stack is incorrect. Although this is possible, it typically involves an extra step that requires updating the Route 53 entry for every deployment. This does not satisfy the deployment requirement of calling the UpdateStack API to replace the instances.

 

References:

https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-attribute-updatepolicy.html

https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-properties-as-group.html

https://docs.aws.amazon.com/AWSCloudFormation/latest/APIReference/API_UpdateStack.html

 

Check out the Amazon CloudFront Cheat Sheet:

https://tutorialsdojo.com/amazon-cloudfront/


18. Question
Category: CSAP – Security, Compliance, and Governance
A large software company has an on-premises LDAP server and has established an IPSec VPN connection between its on-premises network and its VPC in AWS. The company wants to enable employees to access AWS resources using the same corporate account used inside the company network.

Which of the following actions should the solutions architect implement to achieve the company’s requirements?

Integrate the on-premises LDAP server with AWS IAM so the employees can log into IAM using their corporate LDAP credentials. Once authenticated, they can use the temporary credentials to access any AWS resource.
Create an identity broker that authenticates against the on-premises LDAP server and then calls AWS STS to assume an IAM role, generating temporary AWS security credentials. The employees can use these credentials to access AWS resources.
Set up a federation between the on-premises LDAP server and AWS IAM. When employees authenticate against the LDAP server, retrieve the name of an IAM role associated with the user. Use AWS STS to assume that IAM role and provide the employees with temporary credentials to access AWS resources.
Create an identity broker that authenticates against the on-premises LDAP server and then calls AWS STS to get IAM federated user credentials. The employees can use these credentials to access AWS resources.
Incorrect
If your identity store is not compatible with SAML 2.0, then you can build a custom identity broker application to perform a similar function. The broker application authenticates users, requests temporary credentials for users from AWS, and then provides them to the user to access AWS resources.

To enable corporate employees to access the company’s AWS resources, you can develop a custom identity broker application. The application verifies that employees are signed into the company’s existing identity and authentication system (which might use LDAP, Active Directory, or another system). The identity broker application then obtains temporary security credentials for the employees. To get temporary security credentials, the identity broker application calls either the AssumeRole or GetFederationToken actions in STS to obtain temporary security credentials.



Hence, the correct answer is: Create an identity broker that authenticates against the on-premises LDAP server and then calls AWS STS to assume an IAM role, generating temporary AWS security credentials. The employees can use these credentials to access AWS resources is correct because it involves creating an identity broker that authenticates against the on-premises LDAP server and then calls AWS STS to assume an IAM role, generating temporary AWS security credentials. This allows the employees to access AWS resources using their corporate account.

The option that says: Set up a federation between the on-premises LDAP server and AWS IAM. When employees authenticate against the LDAP server, retrieve the name of an IAM role associated with the user. Use AWS STS to assume that IAM role and provide the employees with temporary credentials to access AWS resources is incorrect because it primarily involves setting up a federation between the on-premises LDAP server and AWS IAM, which does not align with the company’s requirement of enabling employees to access AWS resources using the same corporate account used inside the company network.

The option that says: Create an identity broker that authenticates against the on-premises LDAP server and then calls AWS STS to get IAM federated user credentials. The employees can use these credentials to access AWS resources is incorrect as the users need to be authenticated using LDAP first and not just via STS. In addition, the temporary credentials to log into AWS should be provided by STS and not the identity broker.

The option that says: Integrate the on-premises LDAP server with AWS IAM so the employees can log into IAM using their corporate LDAP credentials. Once authenticated, they can use the temporary credentials to access any AWS resource is incorrect because you cannot use the LDAP credentials to log into IAM. IAM supports identity federation, which allows you to manage access to your AWS resources centrally through your existing identity provider (IdP), but it does not directly integrate with LDAP for user authentication.

 

References:

https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_common-scenarios_federated-users.html

https://docs.aws.amazon.com/directoryservice/latest/admin-guide/ms_ad_ldap.html

 

Check out this AWS IAM Cheat Sheet:

https://tutorialsdojo.com/aws-identity-and-access-management-iam/


19. Question
Category: CSAP – Resilience, Migration, and Business Continuity
A company runs its critical application in an Auto Scaling group of Amazon EC2 instances that uses Amazon ElastiCache with Append-Only Files (AOF) enabled in multiple AWS regions. To manage the internal communication between the various microservices running on these instances, the company relies on Amazon ECS Service Connect.

Recently, one of the regions experienced a power outage due to a storm, which has affected the business revenue. Assuming that only a short recovery downtime period is allowed, how should the solutions architect maintain site availability in case an event like this occurs again in the future?

Enable Domain Name System Security Extensions (DNSSEC) in your domain. Configure Amazon Route 53 to automatically failover the traffic to a secondary group of healthy resources on standby. Configure the 'Evaluate Target Health' attribute to No.
Set up a DNS active-active failover using latency based routing policy that resolves to an ELB. Configure the 'Evaluate Target Health' attribute to Yes.
Create a dedicated Transit VPC to directly route multi-VPC traffic over a VPN connection across multiple regions.
Consolidate all of your VPCs across multiple regions into a single Private Hosted Zone using Amazon Route 53.
Incorrect
DNS active-active failover allows access to your unhealthy instances to be redirected to active instances. Together with latency-based routing, customers accessing your web servers will be balanced throughout available healthy instances based on latency.

Amazon Route 53 multi-region DNS failover and health check architecture diagram

Hence, the correct answer is: Set up a DNS active-active failover using latency based routing policy that resolves to an ELB. Configure the ‘Evaluate Target Health’ attribute to Yes.

The option that says: Consolidate all of your VPCs across multiple regions into a single Private Hosted Zone using Amazon Route 53 is incorrect because private hosted zones are primarily used to specify how you want to route traffic in a single VPC or a group of VPCs, instead of going through the public Internet. This does not provide an active-active failover.

The option that says: Enable Domain Name System Security Extensions (DNSSEC) in your domain. Configure Amazon Route 53 to automatically failover the traffic to a secondary group of healthy resources on standby. Configure the ‘Evaluate Target Health’ attribute to No is incorrect because DNSSEC is primarily used to protect your domain from DNS spoofing or man-in-the-middle attacks. If you set Evaluate Target Health to No, Route 53 continues to route traffic to the records that an alias record refers to even if health checks for those records are failing. Thus, this configuration will lead to unavailability issues on the application.

The option that says: Create a dedicated Transit VPC to directly route multi-VPC traffic over a VPN connection across multiple regions is incorrect because a Transit VPC is not suitable in providing a failover routing for your resources. This set up is more suitable for scenarios where you are designing a Multiple-VPC VPN connection sharing.

 

References:

https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/dns-failover-types.html

https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/routing-policy.html

https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/dns-failover-configuring.html

 

Check out this Amazon Route 53 Cheat Sheet:

https://tutorialsdojo.com/amazon-route-53/


20. Question
Category: CSAP – Architecture Design and Implementation Built for the Cloud
A company recently developed a web application that processes customer behavioral data and stores the results in an Amazon DynamoDB table, with Amazon Timestream used for historical time-series analysis. The application is expected to receive a high usage load. To ensure that data is not lost when DynamoDB write requests are throttled, the solutions architect must reduce the load taken by the table.

Which of the following is the MOST cost-effective strategy for reducing the load on the DynamoDB table?

Provision more DynamoDB tables to absorb the load.
Use an Amazon SQS queue to decouple messages from the application and the database.
Replicate the DynamoDB table to another AWS region using global tables.
Provision higher write-capacity units (WCUs) to your DynamoDB table.
Incorrect
Queuing is a commonly used solution for separating computation components in a distributed processing system. It is a form of the asynchronous communication system used in serverless and microservices architectures. Messages wait in a queue for processing, and leave the queue when received by a single consumer.

Amazon Simple Queue Service (Amazon SQS) is a scalable message queuing system that stores messages as they travel between various components of your application architecture. Amazon SQS enables web service applications to quickly and reliably queue messages that are generated by one component and consumed by another component. A queue is a temporary repository for messages that are awaiting processing.

In the below diagram, the goal is to smooth out the traffic from the application, so that the load process into DynamoDB is much more consistent. The key service used to achieve this is Amazon SQS, which holds all the items until a loader process stores the data in DynamoDB. The architecture looks like this:

Amazon SQS to decouple messages to DynamoDB table

Therefore, the correct answer is: Use an Amazon SQS queue to decouple messages from the application and the database. Data can be lost if the application fails to store it in DynamoDB due to throttling. Amazon SQS can reduce the load by temporarily holding the data until the DynamoDB throttling subsides. It is scalable as well as cost-efficient.

The option that says: Replicate the DynamoDB table to another AWS region using global tables is incorrect. The global table is a DynamoDB feature that is primarily used for applications requiring multi-region fault tolerance. It won’t reduce the load on the existing DynamoDB table.

The option that says: Provision higher write-capacity units (WCUs) to your DynamoDB table is incorrect because increasing provisioned write capacity incurs additional costs, even when the capacity is underutilized. Moreover, it does not buffer write requests during traffic spikes, making it less cost-effective than using Amazon SQS.

The option that says: Provision more DynamoDB tables to absorb the load is incorrect. While it is possible to create another table for the application to use, it is an anti-pattern and will require a lot of development overhead to keep the data from the tables in sync, not to mention when joining queries. Remember that JOIN operations are not possible in DynamoDB so you need to implement this at the application level. Furthermore, this is not a cost-efficient solution.

 

References:

https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/welcome.html

https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/TroubleshootingThrottling.html

https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/CostOptimization_TableCapacityMode.html

 

Check out these Amazon SQS and Amazon DynamoDB Cheat Sheet:

https://tutorialsdojo.com/amazon-sqs/

https://tutorialsdojo.com/amazon-dynamodb/


21. Question
Category: CSAP – Architecture Design and Implementation Built for the Cloud
A company has a gaming store platform hosted in its on-premises data center for a whole variety of digital games. The application just experienced downtime last week due to a large burst in web traffic caused by a year-end sale on almost all of the games. Due to the success of the previous promotion, the CEO has planned to do the same in a few weeks, which will drive similar unpredictable bursts in web traffic. The solutions architects are looking to find ways to quickly improve the infrastructure’s ability to handle unexpected increases in traffic. The web application is currently made up of a 2-tier web tier which consists of a load balancer and several web app servers, as well as a database tier that hosts an Oracle database.

Which of the following infrastructure changes should the team implement to avoid any further incidences of downtime considering that the new announcement will be done in a few weeks?

Set up a CloudFront distribution to cache objects from a custom origin to offload traffic from your on-premises environment. Customize your object cache behavior, and choose a time-to-live that will determine how long objects will reside in the cache.
Create an AMI that can be used to launch new EC2 web servers. Then create an Auto Scaling group which will use the AMI to scale the web tier. Finally, place an Application Load Balancer to distribute traffic between your on-premises servers and servers running in AWS.
Migrate your environment to AWS by using AWS VM Import to quickly convert your web server into an AMI. Then set up an Auto Scaling group that uses the imported AMI. Also, create an RDS read replica and migrate the Oracle database to an RDS instance through replication.
Set up an Amazon S3 bucket for website hosting. Migrate your DNS to Route 53 using zone import, and use DNS failover to failover to the hosted website in S3.
Incorrect
Amazon CloudFront is a global content delivery network (CDN) service that securely delivers data, videos, applications, and APIs to your viewers with low latency and high transfer speeds. CloudFront is integrated with AWS – including physical locations that are directly connected to the AWS global infrastructure, as well as software that works seamlessly with services including AWS Shield for DDoS mitigation, Amazon S3, Elastic Load Balancing or Amazon EC2 as origins for your applications, and Lambda@Edge to run custom code close to your viewers. In this scenario, the major points of consideration are: your application may get unpredictable bursts of traffic, you need to improve the current infrastructure in the shortest period possible, and your web servers that are on-premises.

CloudFront caches content at edge locations for a period of time that you specify. If a visitor requests content that has been cached for longer than the expiration date, CloudFront checks the origin server to see if a newer version of the content is available. If a newer version is available, CloudFront copies the new version to the edge location. Changes that you make to the original content are replicated to edge locations as visitors request the content.

Since the time period at hand is short, instead of migrating the app to AWS, you need to consider different ways where the performance would improve without doing much modification to the existing infrastructure.



Therefore, the correct answer is: Set up a CloudFront distribution to cache objects from a custom origin to offload traffic from your on-premises environment. Customize your object cache behavior, and choose a time-to-live that will determine how long objects will reside in the cache. CloudFront is a highly scalable, highly available content delivery service, which can perform excellently even in case of sudden unpredictable burst of traffic. Plus, the only change you need to make is the on-premises load balancer as the custom origin of the CloudFront distribution.

The option that says: Create an AMI that can be used to launch new EC2 web servers. Then create an Auto Scaling group which will use the AMI to scale the web tier. Finally, place an Application Load Balancer to distribute traffic between your on-premises servers and servers running in AWS is incorrect. ELB cannot do load balancing to your on-premises instances if it is not connected to your VPC either through a DirectConnect connection or a VPN.

The option that says: Migrate your environment to AWS by using AWS VM Import to quickly convert your web server into an AMI. Then set up an Auto Scaling group that uses the imported AMI. Also, create an RDS read replica and migrate the Oracle database to an RDS instance through replication is incorrect. You are supposed to improve the current situation at the shortest time possible. Migrating to AWS would be more time consuming than simply setting up the CloudFront distribution.

The option that says: Set up an Amazon S3 bucket for website hosting. Migrate your DNS to Route 53 using zone import, and use DNS failover to failover to the hosted website in S3 is incorrect. You cannot host dynamic websites on S3 bucket. Also, this option provides insufficient infrastructure set up options.

 

References:

https://aws.amazon.com/cloudfront

https://aws.amazon.com/blogs/networking-and-content-delivery/improve-your-website-performance-with-amazon-cloudfront/

https://docs.aws.amazon.com/AmazonS3/latest/userguide/website-hosting-cloudfront-walkthrough.html

 

Check out this Amazon CloudFront Cheat Sheet:

https://tutorialsdojo.com/amazon-cloudfront/


22. Question
Category: CSAP – Security, Compliance, and Governance
A company hosts its application on several Amazon EC2 instances inside a VPC. A known security vulnerability was discovered in the outdated Operating System of the company’s EC2 fleet. The solutions architect is responsible for mitigating the vulnerability as soon as possible to safeguard your systems from various cybersecurity attacks. In addition, it is also required to record all of the changes to patches and association compliance statuses.

Which of the following options is the recommended way to meet the above requirements?

Create a new AMI that automatically installs the OS security patches every week on the provided maintenance window. Roll out the new AMI to the Amazon EC2 instances fleet.
Set up Amazon Control Tower to deploy OS security updates to the Amazon EC2 instances. Create an Amazon Managed Grafana dashboard to visualize the security compliance of the EC2 instance fleet.
Use AWS Systems Manager State Manager to ensure that OS security patches are installed on the Amazon EC2 instances. Use Amazon OpenSearch service to record, monitor, and visualize the patch statuses of the entire EC2 instance fleet.
Use AWS Systems Manager Patch Manager to deploy the OS security patches on the EC2 instances. Use AWS Config to manage, detect and record the security compliance of the EC2 instances.
Incorrect
AWS Systems Manager Patch Manager automates the process of patching managed instances with security-related updates. For Linux-based instances, you can also install patches for non-security updates. You can patch fleets of Amazon EC2 instances or your on-premises servers and virtual machines (VMs) by operating system type. This includes supported versions of Windows, Ubuntu Server, Red Hat Enterprise Linux (RHEL), SUSE Linux Enterprise Server (SLES), Amazon Linux, and Amazon Linux 2. You can scan instances to see only a report of missing patches, or you can scan and automatically install all missing patches.



Since you are also required to record all of the changes to patch and association compliance statuses, you can use AWS Config to meet this requirement. AWS Config is a service that enables you to assess, audit, and evaluate the configurations of your AWS resources. Config continuously monitors and records your AWS resource configurations and allows you to automate the evaluation of recorded configurations against desired configurations.

Therefore, the correct answer is: Use AWS Systems Manager Patch Manager to deploy the OS security patches on the EC2 instances. Use AWS Config to manage, detect and record the security compliance of the EC2 instances.

The option that says: Create a new AMI that automatically installs the OS security patches every week on the provided maintenance window. Roll out the new AMI to the Amazon EC2 instances fleet is incorrect. This approach is possible but is not recommended because you won’t have control over each particular patch that needs to be installed. And it will be cumbersome to have a rollback operation in case a certain update broke the normal operations of your servers.

The option that says: Set up Amazon Control Tower to deploy OS security updates to the Amazon EC2 instances. Create an Amazon Managed Grafana dashboard to visualize the security compliance of the EC2 instance fleet is incorrect. Amazon Control Tower is used to automate the setup of your multi-account AWS environment, not install security patches.

The option that says: Use AWS Systems Manager State Manager to ensure that OS security patches are installed on the Amazon EC2 instances. Use Amazon OpenSearch service to record, monitor, and visualize the patch statuses of the entire EC2 instance fleet is incorrect. AWS Systems Manager State Manager is designed to be a  configuration management service that automates the process of keeping your managed nodes and other AWS resources in a state that you define. Although it may be possible to use it to install security patches, AWS SSM Patch Manager is the recommended service for installing OS updates to your EC2 instances.

 

References:

https://docs.aws.amazon.com/systems-manager/latest/userguide/systems-manager-patch.html

https://aws.amazon.com/config/

 

Check out this AWS Systems Manager and AWS Config Cheat Sheet:

https://tutorialsdojo.com/aws-systems-manager/

https://tutorialsdojo.com/aws-config/


23. Question
Category: CSAP – Architecture Design and Implementation Built for the Cloud
A company runs a live flight tracking service hosted on the AWS cloud. The application gets updated every 10 minutes with the latest flight information from every airline. The tracking website has a global audience and uses an Auto Scaling group behind an Elastic Load Balancer and an Amazon RDS database. A simple web interface is hosted as static content on an Amazon S3 bucket. The Auto Scaling group is set to trigger a scale-up event at 90% CPU utilization. The average load time of the web page is around 7 seconds but the management wants to bring it down to less than 3 seconds.

Which combination of options will make the page load time faster in the MOST cost-effective way? (Select TWO.)

Add a caching layer using Amazon ElastiCache Service to be used for storing sessions and frequent DB queries.
Create a second installation in another region, and utilize Amazon Route 53's latency-based routing feature to direct requests to the appropriate region.
Scale more frequently by setting the scale up trigger of the Auto Scaling group to 30%.
Replace your existing Auto Scaling group with the AWS Systems Manager State Manager which provides a more effective way to manage and scale your EC2 instances.
Have CloudFront enable caching of re-usable content from your website.
Incorrect
You can use a content delivery network (CDN) like Amazon CloudFront to improve the performance of your website by securely delivering data, videos, applications, and APIs to customers globally with low latency and high transfer speeds. To improve performance, you can simply configure your website’s traffic to be delivered over CloudFront’s globally distributed edge network by setting up a CloudFront distribution. In addition, CloudFront offers a variety of optimization options.

Amazon ElastiCache allows you to seamlessly set up, run, and scale popular open-source compatible in-memory data stores in the cloud. Build data-intensive apps or boost the performance of your existing databases by retrieving data from high throughput and low latency in-memory data stores. Both Redis and MemCached are in-memory, open-source data stores. Memcached, a high-performance distributed memory cache service, is designed for simplicity while Redis offers a rich set of features that make it effective for a wide range of use cases.

In this scenario, you can improve the page load times of your application by using a combination of Amazon ElastiCache, CloudFront, or alternatively, an upgraded RDS instance to increase the read capacity.



The option that says: Add a caching layer using Amazon ElastiCache Service to be used for storing sessions and frequent DB queries is correct. This uses ElastiCache for storing sessions as well as frequent DB queries hence, reducing the load on the database. This should help increase the read performance.

The option that says: Having CloudFront enable caching of re-usable content from your website is correct. This uses CloudFront which is a network of globally distributed edge-locations that caches the content and improves the user experience.

The option that says: Scale more frequently by setting the scale up trigger of the Auto Scaling group to 30% is incorrect. This will increase the number of web server instances but will not reduce the load on the database and hence, will not improve the read performance.

The option that says: Create a second installation in another region, and utilize Amazon Route 53’s latency-based routing feature to direct requests to the appropriate region is incorrect. This will not improve read performance. In fact, this setup would add to the cost.

The option that says: Replace your existing Auto Scaling group with the AWS Systems Manager State Manager which provides a more effective way to manage and scale your EC2 instances is incorrect. The AWS Systems Manager State Manager is a secure and scalable service that automates the process of keeping your Amazon EC2 and hybrid infrastructure in a state that you define. It is not a suitable solution to improve the load times of your web application. This is primarily used to control the configuration detail of your instances in your VPC as well as your servers located in your on-premises data centers, such as server configurations, anti-virus definitions, firewall settings, and many others.

 

References:

https://aws.amazon.com/elasticache/

https://aws.amazon.com/cloudfront/dynamic-content/

https://aws.amazon.com/blogs/networking-and-content-delivery/improve-your-website-performance-with-amazon-cloudfront/

 

Check out these Amazon CloudFront, Amazon ElastiCache, and Amazon RDS Cheat Sheets:

https://tutorialsdojo.com/amazon-cloudfront/

https://tutorialsdojo.com/amazon-elasticache/

https://tutorialsdojo.com/amazon-relational-database-service-amazon-rds/


24. Question
Category: CSAP – Resilience, Migration, and Business Continuity
A company is hosting its three-tier web application in the us-east-1 AWS Region. The web and application tiers are stateless and each runs on a separate fleet of On-Demand Amazon EC2 instances, with its own Auto Scaling group. The database tier is running on an Amazon Aurora database with about 40 TB of data. As part of the business continuity strategy of the company, the Solutions Architect must design a disaster recovery plan in case the primary Region fails.

The application requires an RTO of 30 minutes and the data tier requires an RPO of 5 minutes. The company has verified through disaster recovery testing that the stateless application tiers can be launched from preconfigured images and made operational within the required RTO.

Which of the following options should the Solutions Architect implement to meet the company’s requirements in a cost-effective manner? (Select TWO.)

Configure an Aurora Global Database with a secondary DB cluster in the backup Region. Perform a cross-Region failover to promote the secondary cluster to the primary cluster in case of a disaster in the primary Region.
Configure an automated snapshot of the Aurora database every 5 minutes. Quickly restore the database on the backup region in case of a disaster in the primary region.
For a quick recovery time, set up a hot-standby of web and application tier on the backup region. Redirect the traffic to the backup region in case of a disaster in the primary region.
Create Amazon Machine Images (AMIs) of the EC2 instances for the web and application tiers and copy them to the backup Region. Configure launch templates and Auto Scaling groups in the backup Region with zero running instances during normal operations. Scale out the instances and redirect traffic to the backup Region in case of a disaster.
Use AWS Backup to create a backup job that will copy the EC2 Amazon EBS volumes and Amazon RDS data to an Amazon S3 bucket in another region. Restore the backups in case of a disaster in the primary region.
Incorrect
Amazon Elastic Block Store (Amazon EBS) provides persistent block storage for Amazon EC2 instances. With Amazon EBS, you can create point-in-time snapshots of volumes, which are stored in Amazon S3. After a snapshot is created, you can copy it from one AWS Region to another.

Snapshots are useful for backing up data and restoring resources across different geographical locations. However, restoring Amazon EC2 instances from snapshots alone does not guarantee that an application can recover within a specific Recovery Time Objective (RTO). Recovery time also depends on instance provisioning, application initialization, and traffic redirection.

For stateless web and application tiers, a cost-effective disaster recovery approach is to maintain Amazon Machine Images (AMIs), launch templates, and preconfigured Auto Scaling groups in a secondary Region. The Auto Scaling groups can have zero running instances during normal operations and launch the required instances when disaster recovery is initiated. This approach avoids the continuous compute costs of a hot standby environment.

Amazon Aurora Global Database supports cross-Region disaster recovery by replicating data from a primary Aurora DB cluster to secondary clusters in other AWS Regions. It uses storage-based replication with typically less than one second of replication lag. In the event of a Regional failure, a secondary cluster can be promoted to accept read and write operations through a cross-Region failover.

Cross Region Replica

Unlike conventional cross-Region read replicas that use database-engine replication, Aurora Global Database uses dedicated storage-based replication. This makes it suitable for applications requiring a low Recovery Point Objective (RPO) and fast database recovery. Actual replication lag and recovery time should still be monitored and validated through disaster recovery testing.

When restoring Amazon Aurora snapshots, or performing a point-in-time restore, the restoration process may take several minutes or longer. Consequently, relying on database restoration during a Regional disaster may not meet the required 30-minute RTO.

Hence, the correct answers are:

– Create Amazon Machine Images (AMIs) of the EC2 instances for the web and application tiers and copy them to the backup Region. Configure launch templates and Auto Scaling groups in the backup Region with zero running instances during normal operations. Scale out the instances and redirect traffic to the backup Region in case of a disaster.

– Configure an Aurora Global Database with a secondary DB cluster in the backup Region. Perform a cross-Region failover to promote the secondary cluster to the primary cluster in case of a disaster in the primary Region.

The option that says: For a quick recovery time, set up a hot standby of the web and application tiers in the backup Region. Redirect the traffic to the backup Region in case of a disaster in the primary Region is incorrect. Although a hot standby can provide faster application recovery, it requires additional compute resources to remain operational in the backup Region. Since the web and application tiers are stateless and the required RTO is 30 minutes, using preconfigured Auto Scaling groups that launch instances during recovery is a more cost-effective approach, provided that the recovery process has been tested to meet the RTO.

The option that says: Configure an automated snapshot of the Aurora database every 5 minutes. Quickly restore the database on the backup region in case of a disaster in the primary region is incorrect. Amazon Aurora automated backups are continuous and support point-in-time recovery, but they cannot be configured to create automated snapshots every 5 minutes. Moreover, restoring a 40 TB database from a backup may take longer than the required 30-minute RTO. A continuously replicated secondary Aurora cluster is more suitable for the stated disaster recovery requirements.

The option that says: Use AWS Backup to create a backup job that will copy the EC2 Amazon EBS volumes and Amazon RDS data to an Amazon S3 bucket in another region. Restore the backups in case of a disaster in the primary region is incorrect. AWS Backup stores recovery points in backup vaults rather than directly copying backups to a customer-specified Amazon S3 bucket. AWS Backup supports cross-Region backup copies and continuous backups for supported resources. However, cross-Region copies of continuous backups become snapshot recovery points and do not retain point-in-time recovery capabilities in the destination Region. Restoring a large database from a cross-Region backup may also exceed the required 30-minute RTO. Using Aurora Global Database provides a more suitable disaster recovery solution for the database tier.

 

References:

https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-global-database.html

https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-global-database-disaster-recovery.html

https://docs.aws.amazon.com/aws-backup/latest/devguide/point-in-time-recovery.html

https://docs.aws.amazon.com/aws-backup/latest/devguide/point-in-time-recovery-copying.html

https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ebs-copy-snapshot.html

 

Check out these Amazon EBS and Amazon RDS Cheat Sheets:

https://tutorialsdojo.com/amazon-ebs/

https://tutorialsdojo.com/amazon-relational-database-service-amazon-rds/


25. Question
Category: CSAP – Security, Compliance, and Governance
The www.tutorialsdojonews.com website uses the WordPress platform and runs on a fleet of Amazon EC2 instances behind an Application Load Balancer (ALB) to deliver news worldwide. The website supports OAuth 2.0 integrations and has received numerous customer complaints about slow loading times. To improve read performance, the solutions architect created an Amazon CloudFront distribution and configured the ALB as its origin.

After several days, the IT Security team reported that the setup was not secure and required end-to-end HTTPS connections from users’ browsers to the origin through CloudFront.

Which of the following options should the solutions architect implement to satisfy the above requirements?

Use third-party CA certificate on both the origin and CloudFront.
Use a self-signed certificate in both the origin and CloudFront.
Configure CloudFront to use its default cConfigure the CloudFront distribution to use its default certificate and redirect HTTP to HTTPS. Implement post-quantum cryptography for TLS security and generate an ACM certificate for the ALB.ertificate. Configure the CloudFront distribution to redirect HTTP to HTTPS protocol. For the origin, generate a new SSL certificate on AWS Certificate Manager.
Configure the CloudFront distribution to redirect HTTP to HTTPS and use HTTPS for origin connections. Generate SSL certificates using AWS Certificate Manager for the CloudFront distribution and the ALB.
Incorrect
The certificate issuer you must use depends on whether you want to require HTTPS between viewers and CloudFront or between CloudFront and your origin:

HTTPS between viewers and CloudFront

– You can use a certificate that was issued by a trusted certificate authority (CA) such as Comodo, DigiCert, Symantec or other third-party providers.

– You can use a certificate provided by AWS Certificate Manager (ACM)

HTTPS between CloudFront and a custom origin

– If the origin is not an ELB load balancer, such as Amazon EC2, the certificate must be issued by a trusted CA such as Comodo, DigiCert, Symantec or other third-party providers.

– If your origin is an ELB load balancer, you can also use a certificate provided by ACM.

SSL Certificate to CloudFront via ACM

If you’re using your own domain name, such as tutorialsdojo.com, you need to change several CloudFront settings. You also need to use an SSL/TLS certificate provided by AWS Certificate Manager (ACM), or import a certificate from a third-party certificate authority into ACM or the IAM certificate store.

Therefore, the correct answer is: Configure the CloudFront distribution to redirect HTTP to HTTPS and use HTTPS for origin connections. Generate SSL certificates using AWS Certificate Manager for the CloudFront distribution and the ALB. You can use ACM to generate a valid SSL certificate for your ALB and CloudFront distribution.

The option that says: Use a third-party CA certificate on both the origin and CloudFront is incorrect. You can use a third-party CA certificate on both the custom origin and CloudFront, however, it is cost-effective to just use an ACM-generated SSL as it also supports automatic renewal.

The options that says: Use a self-signed certificate in both the origin and CloudFront is incorrect. The website is hosted in Amazon EC2 and the certificate must be issued by a trusted CA such as Comodo, DigiCert, Symantec, or other third-party providers.

The option that says: Configure the CloudFront distribution to use its default certificate and redirect HTTP to HTTPS. Implement post-quantum cryptography for TLS security and generate an ACM certificate for the ALB is incorrect because the default CloudFront certificate only covers the *.cloudfront.net domain, not the website’s custom domain. Post-quantum cryptography does not resolve this limitation, and the option fails to enforce HTTPS connections between CloudFront and the ALB.

 

References:

https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/cnames-and-https-requirements.html

https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/using-https-viewers-to-cloudfront.html

https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/using-https-cloudfront-to-custom-origin.html

 

Check out this Amazon CloudFront Cheat Sheet:

https://tutorialsdojo.com/amazon-cloudfront/


26. Question
Category: CSAP – Security, Compliance, and Governance
A startup currently runs a web application on an extra-large Amazon EC2 instance. The application allows users to upload and download various pdf files from a private Amazon S3 bucket using a pre-signed URL. The web application checks if the file being requested actually exists in the S3 bucket before generating the URL.

In this scenario, how should the solutions architect configure the web application to access the Amazon S3 bucket securely?

1. Create an IAM user with the appropriate permissions allowing access and listing of all of the objects of the S3 bucket. Associate the EC2 instance with the IAM user.
2. Program your web application to retrieve the user credentials from the EC2 instance metadata.
1. Store your access keys inside the EC2 instance.
2. Program your web application to retrieve the AWS credentials from the instance to interact with the objects in the S3 bucket.
1. Create an IAM role with a policy that allows listing of the objects in the S3 bucket. Launch the EC2 instance with the IAM role.
2. Program your web application to retrieve the temporary security credentials from the EC2 instance user data.
1. Create an IAM role with a policy that allows listing and uploading of the objects in the S3 bucket. Launch the EC2 instance with the IAM role.
2. Program your web application to retrieve the temporary security credentials from the EC2 instance metadata.
Incorrect
Applications that run on an EC2 instance must include AWS credentials in their AWS API requests. You could store AWS credentials directly within the EC2 instance and allow applications in that instance to use those credentials. But you would then have to manage the credentials and ensure that they securely pass the credentials to each instance and update each EC2 instance when it’s time to rotate the credentials. That’s a lot of additional work. Instead, you can and should use an IAM role to manage temporary credentials for applications that run on an EC2 instance. When you use a role, you don’t have to distribute long-term credentials (such as a user name and password or access keys) to an EC2 instance.



Instead, the role supplies temporary permissions that applications can use when they make calls to other AWS resources. When you launch an EC2 instance, you specify an IAM role to associate with the instance. Applications that run on the instance can then use the role-supplied temporary credentials to sign API requests.

When the application runs, it obtains temporary security credentials from Amazon EC2 instance metadata. These are temporary security credentials that represent the role and are valid for a limited period of time to access various AWS resources. You can fetch the temporary security credentials from the instance by requesting it from this endpoint:

curl http://169.254.169.254/latest/meta-data/iam/security-credentials/s3access

In this particular scenario, you have to use a combination of IAM Role and EC2 instance metadata to provide the web application the required access it needs to access the S3 bucket. Hence, the correct answer is the following option:

1. Create an IAM role with a policy that allows listing and uploading of the objects in the S3 bucket. Launch the EC2 instance with the IAM role.

2. Program your web application to retrieve the temporary security credentials from the EC2 instance metadata.

 

The following option is incorrect because it is a security vulnerability to store the AWS credentials in your EC2 instances:

1. Store your access keys inside the EC2 instance.

2. Program your web application to retrieve the AWS credentials from the instance to interact with the objects in the S3 bucket.

Anyone who has access to that EC2 instance can find your AWS credentials and hence, this is not a recommended option.

 

The following option is incorrect because you should have used an IAM Role instead of an IAM User:

1. Create an IAM user with the appropriate permissions allowing access and listing of all of the objects of the S3 bucket. Associate the EC2 instance with the IAM user.

2. Program your web application to retrieve the user credentials from the EC2 instance metadata.

 

The following option is incorrect because you should retrieve the IAM role’s credentials from the EC2 instance metadata and not from the user data:

1. Create an IAM role with a policy that allows listing of the objects in the S3 bucket. Launch the EC2 instance with the IAM role.

2. Program your web application to retrieve the temporary security credentials from the EC2 instance user data.

 

References:

https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_use_switch-role-ec2.html

https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/iam-roles-for-amazon-ec2.html#instance-metadata-security-credentials

 

Check out this AWS IAM Cheat Sheet:

https://tutorialsdojo.com/aws-identity-and-access-management-iam/


27. Question
Category: CSAP – Security, Compliance, and Governance
A supermarket chain has a team that handles branded credit card transactions from major card schemes such as Mastercard, Visa, Discover, and AMEX. The company requested an external auditor to audit its AWS environment as part of the Payment Card Industry Data Security Standard (PCI DSS) security compliance. The auditor, operating from their own AWS account, has requested read-only access to the AWS resources across all the company’s accounts in order to conduct the necessary checks.

Which of the following options is the recommended action to give the auditor the required access?

Give the auditor each of your AWS users' username and password in your VPC and let the auditor use those credentials to login to a specific account and conduct the audit.
Create a new IAM User which has an access key ID and a secret access key for API calls that can be used by the auditor. Attach a read-only permissions to the IAM user.
Create an IAM role in each AWS account that requires auditing, with a trust policy that lists the auditor's ARN as a principal. Assign this role read-only permissions to access necessary resources.
Create an Active Directory account for the auditor and use identity federation for SSO to let the auditor log in to your AWS environment and conduct the audit.
Incorrect
In this scenario, it is recommended that you create an IAM Role that contains the required permissions needed by the auditor. This specific role can be revoked from the user once the compliance activities end.

An IAM role is similar to a user, in that it is an AWS identity with permission policies that determine what the identity can and cannot do in AWS. However, instead of being uniquely associated with one person, a role is intended to be assumable by anyone who needs it. Also, a role does not have standard long-term credentials (password or access keys) associated with it. Instead, if a user assumes a role, temporary security credentials are created dynamically and provided to the user.



Therefore, the correct answer is: Create an IAM role in each AWS account that requires auditing, with a trust policy that lists the auditor’s ARN as a principal. Assign this role read-only permissions to access necessary resources.

The options that says: Give the auditor each of your AWS users’ username and password in your VPC and let the auditor use those credentials to login to a specific account and conduct the audit is incorrect. Providing the username and password is in itself a major security breach that will result in compliance failure.

The options that says: Create an Active Directory account for the auditor and use identity federation for SSO to let the auditor log in to your AWS environment and conduct the audit is incorrect. While using Active Directory and SSO is a secure approach, this method is typically used for integrating an organization’s internal user management system with AWS, which is not necessary for an external auditor.

The options that says: Create a new IAM User which has an access key ID and a secret access key for API calls that can be used by the auditor. Attach a read-only permissions to the IAM user is incorrect. Creating a new IAM user for the auditor with read-only permissions is a valid approach, but it’s not as secure and manageable as using roles. IAM users with long-term credentials can pose a security risk if those credentials are compromised.

 

References:

https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles.html

https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_terms-and-concepts.html

 

Check out this AWS IAM Cheat Sheet:

https://tutorialsdojo.com/aws-identity-and-access-management-iam/


28. Question
Category: CSAP – Architecture Design and Implementation Built for the Cloud
A company is developing an application that will allow biologists from around the world to submit plant genomic information and share it with other biologists. The application will expect several submissions every minute and will push about 8KB of genomic data every second to the data platform. This data needs to be processed and analyzed to provide meaningful information back to the biologists. The following are the requirements for the data platform:

-The inbound genomic data must be processed near-real-time and provide analytics.

-The received data must be stored in a flexible, parallel, and durable manner.

-After processing the data, the resulting output must be delivered to a data warehouse.

Which of the following options should the Solutions Architect implement to meet the company’s requirements?

Create an Amazon Data Firehose stream to deliver the inbound data to an Amazon S3 bucket. Use a Kinesis client to analyze the stored data. For data warehousing, register the S3 bucket on AWS Lake Formation as a data lake. Use Amazon Quicksight to query the data lake.
Create a stream in Amazon Kinesis Data Streams to collect the inbound data. Use a Kinesis client to analyze the genomic data. After processing, use Amazon EMR to save the results to an Amazon Redshift cluster.
Store all inbound data files directly to an Amazon S3 bucket. Use Amazon Kinesis with Amazon SQS to analyze the data stored in the S3 bucket. After processing, send the results to an Amazon Redshift cluster.
Leverage Amazon API Gateway to accept the inbound data and send it to an Amazon SQS queue. Write an AWS Lambda function that will process the messages on the SQS queue. After processing, use Amazon EMR to save the results to an Amazon Redshift cluster.
Incorrect
Amazon Kinesis Data Streams (KDS) is a massively scalable and durable real-time data streaming service. KDS can continuously capture gigabytes of data per second from hundreds of thousands of sources, such as website clickstreams, database event streams, financial transactions, social media feeds, IT logs, and location-tracking events. The data collected is available in milliseconds to enable real-time analytics use cases such as real-time dashboards, real-time anomaly detection, dynamic pricing, and more.

You can make your streaming data available to multiple real-time analytics applications, to Amazon S3, or to AWS Lambda within 70 milliseconds of the data being collected. KDS is highly durable as it performs synchronous replication of your streaming data across three Availability Zones in an AWS Region and stores that data for up to 365 days to provide multiple layers of protection from data loss.

You can have your Kinesis Applications run real-time analytics on high-frequency event data, such as sensor data collected by Kinesis Data Streams, which enables you to gain insights from your data at a frequency of minutes instead of hours or days.



One of the methods of developing custom consumer applications that can process data from KDS data streams is to use the Kinesis Client Library (KCL). KCL helps you consume and process data from a Kinesis data stream by taking care of many of the complex tasks associated with distributed computing. These include load balancing across multiple consumer application instances, responding to consumer application instance failures, checkpointing processed records, and reacting to resharding.

Amazon Redshift is a fully managed, petabyte-scale data warehouse service in the cloud. An Amazon Redshift data warehouse is a collection of computing resources called nodes, which are organized into a group called a cluster. Each cluster runs an Amazon Redshift engine and contains one or more databases. With Redshift, you can query and combine exabytes of structured and semi-structured data across your data warehouse, operational database, and data lake using standard SQL.

Therefore, the correct answer is: Create a stream in Amazon Kinesis Data Streams to collect the inbound data. Use a Kinesis client to analyze the genomic data. After processing, use Amazon EMR to save the results to an Amazon Redshift cluster. Amazon Kinesis Data Streams (KDS) is a massively scalable and durable real-time data streaming service. Your data can be made available to real-time analytics applications and then saved to Amazon Redshift for data warehousing. 

The option that says: Create an Amazon Data Firehose stream to deliver the inbound data to an Amazon S3 bucket. Use a Kinesis client to analyze the stored data. For data warehousing, register the S3 bucket on AWS Lake Formation as a data lake. Use Amazon Quicksight to query the data lake is incorrect. You can’t use Amazon Quicksight to query data lakes from AWS Lake Formation. AWS recommends Amazon Reshift as a data warehouse solution.

The option that says: Store all inbound data files directly to an Amazon S3 bucket. Use Amazon Kinesis with Amazon SQS to analyze the data stored in the S3 bucket. After processing, send the results to an Amazon Redshift cluster is incorrect. Storing files to S3 first and then sending a message to an SQS queue takes some time. This solution may not meet the near-real-time requirement. You will also have to write your own Lambda function which increases operational overhead. 

The option that says: Leverage Amazon API Gateway to accept the inbound data and send it to an Amazon SQS queue. Write an AWS Lambda function that will process the messages on the SQS queue. After processing, use Amazon EMR to save the results to an Amazon Redshift cluster is incorrect. It is possible to integrate API Gateway with Amazon SQS. However, the messages will not be processed in an orderly manner required for near-real-time analysis. 

 

References:

https://aws.amazon.com/kinesis/data-streams/

https://docs.aws.amazon.com/streams/latest/dev/shared-throughput-kcl-consumers.html

https://docs.aws.amazon.com/redshift/latest/dg/welcome.html

 

Check out these Amazon Kinesis and Amazon Redshift Cheat Sheets:

https://tutorialsdojo.com/amazon-redshift/

https://tutorialsdojo.com/amazon-kinesis/


29. Question
Category: CSAP – Security, Compliance, and Governance
A technology firm is preparing for an upcoming financial audit. The company relies on AWS Cloud WAN to seamlessly connect its global branch offices. There is a plan in place to utilize an external web application, which necessitates specific AWS permissions to run several API calls. It will discover Amazon EC2 resources running within the enterprise’s account. The company has internal security policies that require any outside access to its environment to conform to the principles of least privilege. The solutions architect must ensure that the credentials used by the third-party vendor cannot be used by any other third party. The third-party vendor also has an AWS account where it runs its web application, and it already provided a unique customer ID, including the AWS account number.

Which of the following options would allow the solutions architect to give permissions to the third-party vendor in compliance with the company requirements?

Create an IAM user in the enterprise account that has permissions allowing only the actions required by the third-party application. Also generate a new access key and secret key from the user to be given to the third-party provider.

Create a new IAM role for the 3rd-party vendor. Add a permission policy that only allows the actions required by the third party application. Also, add a trust policy with a Condition element for the ExternalId context key. The Condition must test the ExternalId context key to ensure that it matches the unique customer ID from the 3rd party vendor.
Provide your own access key and secret key to the third-party software.

Use Amazon Connect to allow the third-party application to access your AWS resources. In the AWS Connect configuration, input the ExternalId context key to ensure that it matches the unique customer ID of the 3rd party vendor.
Incorrect
At times, you need to give third-party access to your AWS resources (delegate access). One important aspect of this scenario is the External ID, optional information that you can use in an IAM role trust policy to designate who can assume the role.

To use an external ID, update a role trust policy with the external ID of your choice. Then, when someone uses the AWS CLI or AWS API to assume that role, they must provide the external ID.

For example, let’s say that you decide to hire a third-party company called Boracay Corp to monitor your AWS account and help optimize costs. In order to track your daily spending, Boracay Corp needs to access your AWS resources. Boracay Corp also monitors many other AWS accounts for other customers.

AWS cross-account IAM role assumption with external ID diagram

Do not give Boracay Corp access to an IAM user and its long-term credentials in your AWS account. Instead, use an IAM role and its temporary security credentials. An IAM role provides a mechanism to allow a third party to access your AWS resources without needing to share long-term credentials (for example, an IAM user’s access key).

You can use an IAM role to establish a trusted relationship between your AWS account and the Boracay Corp account. After this relationship is established, a member of the Boracay Corp account can call the AWS STS AssumeRole API to obtain temporary security credentials. The Boracay Corp members can then use the credentials to access AWS resources in your account.

When a user, a resource, an application, or any service needs to access any AWS service or resource, always opt to create an appropriate role that has the least privileged access or only the required access, rather than using any other credentials such as keys.

Hence, the correct answer is: Create a new IAM role for the 3rd-party vendor. Add a permission policy that only allows the actions required by the third party application. Also, add a trust policy with a Condition element for the ExternalId context key. The Condition must test the ExternalId context key to ensure that it matches the unique customer ID from the 3rd party vendor.

The option that says: Use Amazon Connect to allow the third-party application to access your AWS resources. In the AWS Connect configuration, input the ExternalId context key to ensure that it matches the unique customer ID of the 3rd party vendor is incorrect because Amazon Connect is simply an easy to use omnichannel cloud contact center that helps companies provide superior customer service at a lower cost. You should use an IAM Role in this scenario instead of Amazon Connect.

The option that says: Provide your own access key and secret key to the third-party software is incorrect because you should never share your access and secret keys.

The option that says: Create an IAM user in the enterprise account that has permissions allowing only the actions required by the third-party application and generating a new access key and secret key from the user to be given to the third-party provider is incorrect because when a user is created, its security credentials are stored in the EC2 which can be compromised, and the creation of the appropriate role is always the better solution rather than creating a user.

 

References:

https://docs.aws.amazon.com/IAM/latest/UserGuide/tutorial_cross-account-with-roles.html

https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_create_for-user_externalid.html

 

Check out this AWS IAM Cheat Sheet:

https://tutorialsdojo.com/aws-identity-and-access-management-iam/


30. Question
Category: CSAP – Operational Excellence and Automation
A company has a large Microsoft Windows Server running on a public subnet. To gain centralized visibility across its fleet, the company utilizes Amazon CloudWatch for complex metric aggregation. There are Amazon EC2 instances hosted on a private subnet that allow Remote Desktop Protocol connections to the Windows Server via port 3389. The Microsoft administrators use these instances to troubleshoot server failures while also checking CloudWatch for metrics that might affect the availability of the EC2 resources.

The server must always have the latest operating system upgrades to improve security, and it must be accessible at any given point in time. The administrators are tasked with refactoring the existing solution and managing the server patching activities effectively even outside the regular maintenance window.

Which of the following provides the LEAST amount of administrative overhead in managing the server?

Launch the Windows Server on EC2 instances. Use AWS Systems Manager Patch Manager to manage the patching process for the server. Configure it to automatically apply patches as they become available, ensuring that the server is always up-to-date with the latest operating system upgrades.
Launch the Windows Server on an EC2 instance using On-Demand Capacity Reservations to ensure compute capacity is available. Configure Amazon EventBridge and AWS Lambda to periodically restart the instance and apply the latest Windows Server operating system updates.
Launch an AWS AppSync environment with a single EC2 instance that runs the Windows Server. Set up the environment with a custom AMI to utilize a hardened machine image that can be downloaded from AWS Marketplace. Configure the AWS Systems Manager Patch Manager to automatically apply the OS updates.
Launch a hardened machine image from the AWS Marketplace and host the server using AWS CloudShell. Set up AWS Systems Manager Patch Manager to automatically apply system updates. Use a public EC2 instance to act as a bastion host.
Incorrect
Amazon EC2 is a web service that provides secure, resizable compute capacity in the cloud. It is designed to make web-scale cloud computing easier for developers.

AWS Systems Manager Patch Manager can automate the process of patching managed instances, including both security-related updates and other types of updates. It uses the appropriate built-in mechanism for an operating system type to install updates on a managed node.

Patch Manager uses patch baselines, which include rules for auto-approving patches within days of their release, as well as optional lists of approved and rejected patches. This ensures that the server is always up-to-date with the latest operating system upgrades.

Patch Manager

You can also leverage patch groups to organize instances for patching, such as different environments/tagged instances like development, test, and production.

Furthermore, you can schedule patching to run as a Maintenance Windows task, ensuring that patching activities are managed effectively even outside the regular maintenance window.

This solution would provide the least amount of administrative overhead as it automates the patching process, reducing the need for manual intervention.

Hence, the correct answer is: Launch the Windows Server on EC2 instances. Use AWS Systems Manager Patch Manager to manage the patching process for the server. Configure it to automatically apply patches as they become available, ensuring that the server is always up-to-date with the latest operating system upgrades.

The option that says: Launch an AWS AppSync environment with a single EC2 instance that runs the Windows Server. Set up the environment with a custom AMI to utilize a hardened machine image that can be downloaded from AWS Marketplace. Configure the AWS Systems Manager Patch Manager to automatically apply the OS updates is incorrect because the AWS AppSync service is simply a fully managed service for developing GraphQL APIs, and not for creating an environment with a single Windows Server instance.

The option that says: Launch a hardened machine image from the AWS Marketplace and host the server using AWS CloudShell. Set up AWS Systems Manager Patch Manager to automatically apply system updates. Use a public EC2 instance to act as a bastion host is incorrect. AWS CloudShell is just a browser-based command-line tool intended for interacting with AWS resources through the CLI. It’s not suitable for hosting a production Windows Server. Additionally, using Amazon AppStream 2.0 as a bastion host adds unnecessary complexity and overhead to the solution. This approach has more administrative overhead compared to using AWS Systems Manager directly on an EC2 instance.

The option that says: Launch the Windows Server on an EC2 instance using On-Demand Capacity Reservations to ensure compute capacity is available. Configure Amazon EventBridge and AWS Lambda to periodically restart the instance and apply the latest Windows Server operating system updates is incorrect because On-Demand Capacity Reservations only reserve EC2 compute capacity in a specific Availability Zone and do not provide operating system patch management capabilities. Although Amazon EventBridge and AWS Lambda can automate instance restarts, simply restarting a Windows Server instance does not guarantee that the latest operating system patches are installed and requires additional custom automation, resulting in greater administrative overhead than using AWS Systems Manager Patch Manager.

 

References:

https://docs.aws.amazon.com/AWSEC2/latest/WindowsGuide/EC2_GetStarted.html

https://aws.amazon.com/blogs/mt/patching-your-windows-ec2-instances-using-aws-systems-manager-patch-manager/

 

Check out this AWS Systems Manager Cheat Sheet:

https://tutorialsdojo.com/aws-systems-manager/


31. Question
Category: CSAP – Operational Excellence and Automation
A company has a critical application running on an Auto Scaling group of Amazon EC2 instances. The application CI/CD pipelines are created on AWS CodePipeline and all of the relevant AWS resources are defined in AWS CloudFormation templates. During deployments, the Auto Scaling group spawns new instances and the user data script downloads the new artifact from a central Amazon S3 bucket. With several code updates during the development cycle, a recent update on the CloudFormation templates has caused a major application downtime.

Which of the following solutions should the Solutions Architect implement to reduce the chances of downtime during deployments?

Set up a blue/green deployment pattern on AWS CodeDeploy using CloudFormation to update the user data deployment scripts. Manually login to the instances and perform tests to verify that the deployment is successful and the application is running as expected.
Add an AWS CodeBuild stage on the deployment pipeline to automatically test on a non-production environment. Leverage change sets on AWS CloudFormation to preview changes before applying to production. Set up a blue/green deployment pattern on AWS CodeDeploy to deploy changes on a separate environment and to quickly rollback if needed.
Check the CloudFormation templates for errors with the help of plugins on the integrated development environment (IDE). Ensure that the templates are valid using AWS CLI. Include cfn helper scripts on the deployment code to detect and report for errors. Deploy on a non-production environment and perform manual testing before applying changes to production.
Update the CloudFormation templates to include cfn helper scripts. This will detect and report conditions during deployments to ensure that only healthy deployments are continued. Create test plans for the quality assurance team to ensure that changes are tested on a non-production environment before applying to production.
Incorrect
AWS CodeBuild is a fully managed build service in the cloud. CodeBuild compiles your source code, runs unit tests, and produces artifacts that are ready to deploy. CodeBuild eliminates the need to provision, manage, and scale your own build servers. It provides prepackaged build environments for popular programming languages and build tools such as Apache Maven, Gradle, and more. You can also customize build environments in CodeBuild to use your own build tools.

You can automate your release process by using AWS CodePipeline to test your code and run your builds with AWS CodeBuild. This involves two main steps:

– Create a continuous delivery (CD) pipeline with CodePipeline that automates builds with CodeBuild.

– Add test and build automation with CodeBuild to an existing pipeline in CodePipeline.

When you need to update a CloudFormation stack, understanding how your changes will affect running resources before you implement them can help you update stacks with confidence. Change sets allow you to preview how proposed changes to a stack might impact your running resources, for example, whether your changes will delete or replace any critical resources, AWS CloudFormation makes the changes to your stack only when you decide to execute the change set, allowing you to decide whether to proceed with your proposed changes or explore other changes by creating another change set.

AWS CodeDeploy is a fully managed deployment service that automates software deployments to a variety of compute services such as Amazon EC2, AWS Fargate, AWS Lambda, and your on-premises servers. AWS CodeDeploy makes it possible to automate the deployment of code to either Amazon EC2 or on-premises instances. AWS CodeDeploy supports blue/green deployments. AWS CodeDeploy offers two ways to perform blue/green deployments:

– In the first approach, AWS CodeDeploy makes a copy of an Auto Scaling group. It, in turn, provisions new Amazon EC2 instances, deploys the application to these new instances, and then redirects traffic to the newly deployed code.

– In the second approach, you use instance tags or an Auto Scaling group to select the instances that will be used for the green environment. AWS CodeDeploy then deploys the code to the tagged instances.

In the following figure, the release manager uses the workstation instance to push a new version of the application to AWS CodeDeploy and starts a blue-green deployment. AWS CodeDeploy creates a copy of the Auto Scaling group. It launches two new web server instances just like the original two. AWS CodeDeploy installs the new version of the application and then redirects the load balancer to the new instances.



Therefore, the correct answer is: Add an AWS CodeBuild stage on the deployment pipeline to automatically test on a non-production environment. Leverage change sets on AWS CloudFormation to preview changes before applying to production. Set up a blue/green deployment pattern on AWS CodeDeploy to deploy changes on a separate environment and to quickly rollback if needed. With AWS CodeBuild on your pipeline, you can add automated tests to verify that the artifact is working as expected. CloudFormation change sets allow you to preview proposed changes on templates before you apply them. AWS CodeDeploy can use a blue/green deployment strategy to have a separate deployment environment and easy rollback procedures. 

The option that says: Update the CloudFormation templates to include cfn helper scripts. This will detect and report conditions during deployments to ensure that only healthy deployments are continued. Create test plans for the quality assurance team to ensure that changes are tested on a non-production environment before applying to production is incorrect. This may be possible, however, it will rely on another team to do the testing. It is better to set up AWS CodeBuild to automate this verification which also reduces any human intervention or errors.  

The option that says: Check the CloudFormation templates for errors with the help of plugins on the integrated development environment (IDE). Ensure that the templates are valid using AWS CLI. Include cfn helper scripts on the deployment code to detect and report for errors. Deploy on a non-production environment and perform manual testing before applying changes to production is incorrect. Using plugins on IDEs only detects syntax errors on your CloudFormation codes. It won’t prevent the user from creating logical errors on the template that may have drastic effects on the current environment. 

The option that says: Set up a blue/green deployment pattern on AWS CodeDeploy using CloudFormation to update the user data deployment scripts. Manually login to the instances and perform tests to verify that the deployment is successful and the application is running as expected is incorrect. This is possible but not recommended since manual intervention is prone to human error. You should create automated testing instead to verify the application for every deployment. 

 

References:

https://aws.amazon.com/blogs/devops/performing-bluegreen-deployments-with-aws-codedeploy-and-auto-scaling-groups/

https://docs.aws.amazon.com/codebuild/latest/userguide/how-to-create-pipeline.html

https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/using-cfn-updating-stacks-changesets.html

https://aws.amazon.com/blogs/devops/automating-your-api-testing-with-aws-codebuild-aws-codepipeline-and-postman/

 

Check out these AWS CodeBuild, AWS CodeDeploy, and AWS CloudFormation Cheat Sheets:

https://tutorialsdojo.com/aws-codebuild/

https://tutorialsdojo.com/aws-codedeploy/

https://tutorialsdojo.com/aws-cloudformation/


32. Question
Category: CSAP – Security, Compliance, and Governance
A company has several financial applications hosted in AWS that uses Amazon S3 buckets to store static data. The Solutions Architect recently discovered that some employees store highly classified data into S3 buckets without proper approval. To mitigate any security risks, the Architect needs to determine all possible S3 objects that contain personally identifiable information (PII) and determine whether the data has been accessed. Due to the sheer volume of data, the Architect must implement an automated solution to accomplish this important task.

Which of the following should the solutions architect implement for this scenario?


Detect personally identifiable information (PII) on the specific S3 buckets using Amazon Athena. Set up Amazon CloudWatch to determine if the objects with PII have been recently accessed by tracking the GET API calls that are used to download these objects.

Install the Amazon Inspector agent on the Amazon S3 buckets. Use AWS CloudTrail to determine if the objects with personally identifiable information (PII) have been recently accessed by tracking the GET API calls that are used to fetch these objects.

Enable Amazon Macie on the S3 buckets to automatically classify the data and detect any objects with personally identifiable information (PII). Determine if the objects with PII have been recently accessed by tracking the GET API calls in AWS CloudTrail.

Use Amazon GuardDuty to detect personally identifiable information (PII) on the Amazon S3 buckets. Determine if the objects with PII have been recently accessed by tracking the GET API calls in AWS CloudTrail that are used to download these objects.
Incorrect
Amazon Macie is an ML-powered security service that helps you prevent data loss by automatically discovering, classifying, and protecting sensitive data stored in Amazon S3. Amazon Macie uses machine learning to recognize sensitive data such as personally identifiable information (PII) or intellectual property, assigns a business value, and provides visibility into where this data is stored and how it is being used in your organization.

Amazon Macie continuously monitors data access activity for anomalies and delivers alerts when it detects the risk of unauthorized access or inadvertent data leaks. Amazon Macie has the ability to detect global access permissions inadvertently being set on sensitive data, detect uploading of API keys inside source code, and verify sensitive customer data is being stored and accessed in a manner that meets their compliance standards.



Hence, the correct answer is: Enable Amazon Macie on the S3 buckets to automatically classify the data and detect any objects with personally identifiable information (PII). Determine if the objects with PII have been recently accessed by tracking the GET API calls in AWS CloudTrail.

The option that says: Detect personally identifiable information (PII) on the specific S3 buckets using Amazon Athena. Set up Amazon CloudWatch to determine if the objects with PII have been recently accessed by tracking the GET API calls that are used to download these objects is incorrect because Amazon Athena is not capable of detecting personally identifiable information (PII) in an Amazon S3 bucket. You have to use Amazon Macie instead. In addition, you have to use AWS CloudTrail to track the GET API calls that are used to fetch the objects with PII.

The option that says: Use Amazon GuardDuty to detect personally identifiable information (PII) on the Amazon S3 buckets. Determine if the objects with PII have been recently accessed by tracking the GET API calls in AWS CloudTrail that are used to download these objects is incorrect because GuardDuty is just a threat detection service that continuously monitors for malicious activity and unauthorized behavior to protect your AWS accounts and workloads. You have to use Amazon Macie instead.

The option that says: Install the Amazon Inspector agent on the Amazon S3 buckets. Use AWS CloudTrail to determine if the objects with personally identifiable information (PII) have been recently accessed by tracking the GET API calls that are used to fetch these objects is incorrect because you can only install the Amazon Inspector agent to EC2 instances and not to S3 buckets. Amazon Inspector is basically an automated security assessment service that helps improve the security and compliance of applications deployed on AWS. You have to use Amazon Macie instead.

 

References:

https://docs.aws.amazon.com/macie/latest/userguide/what-is-macie.html

https://aws.amazon.com/macie/faq/

https://docs.aws.amazon.com/macie/index.html

 

Check out this Amazon Macie Cheat Sheet:

https://tutorialsdojo.com/amazon-macie/


33. Question
Category: CSAP – Architecture Design and Implementation Built for the Cloud
A national library is planning to store around 50 TB of data containing all books, articles, and other written materials in AWS. One of the requirements is to have a search feature to enable users to look for the collection on a dynamic website.

What is the most suitable solution to implement in AWS to satisfy the required functionality?

Use AWS Elastic Beanstalk as the deployment service. Deploy the needed AWS resources, such as the Multi-AZ Amazon RDS for storage and an Amazon EC2 instance to host their website.
Utilize AWS CloudFormation as the deployment service to deploy the needed AWS resources such as an Amazon S3 bucket for storage, OpenSearch to provide the needed search functionality, and an Amazon EC2 instance to host their website.
Use AWS CodePipeline as the deployment service to deploy Amazon Kinesis as the storage service and an Amazon EC2 instance to serve their website.
Use Amazon CodeDeploy as the deployment service to deploy two Amazon S3 buckets, in which the first one serves as the storage service and the second one for hosting their dynamic website. Use the native search functionality of S3 to satisfy the search feature requirement.
Incorrect
Amazon S3 offers a highly durable, scalable, and secure destination for backing up and archiving your critical data. You can use S3’s versioning capability to provide even further protection for your stored data. Whether you’re storing pharmaceutical or financial data, or multimedia files such as photos and videos, Amazon S3 can be used as your data lake for big data analytics.

Amazon OpenSearch Service is a fully managed service that enables interactive search, real-time analytics, and logging on large datasets. It is ideal for providing search functionality for applications like a dynamic website that needs to index and query vast amounts of data, such as books and articles in this case. OpenSearch supports full-text search, faceting, and filtering, making it a perfect match for the library’s requirement to search their collection.

Amazon Elastic Compute Cloud (Amazon EC2) provides scalable computing capacity in the Amazon Web Services (AWS) Cloud. Using Amazon EC2 eliminates your need to invest in hardware up front, so you can develop and deploy applications faster. You can use Amazon EC2 to launch as many or as few virtual servers as you need, configure security and networking, and manage storage. Amazon EC2 enables you to scale up or down to handle changes in requirements or spikes in popularity, reducing your need to forecast traffic.

Amazon OpenSearch Service Sample

Amazon S3 is great for storage, but it lacks an effective search feature. Hence, it is better to use a service like Amazon OpenSearch Service to fulfill the requirements in the scenario.

Therefore, the correct answer is: Utilize AWS CloudFormation as the deployment service to deploy the needed AWS resources such as an Amazon S3 bucket for storage, OpenSearch to provide the needed search functionality, and an Amazon EC2 instance to host their website.

The option that says: Use AWS Elastic Beanstalk as the deployment service. Deploy the needed AWS resources, such as the Multi-AZ Amazon RDS for storage and an Amazon EC2 instance to host their website is incorrect. You can simply use RDS as your database for the application; however, this will be very expensive. It is recommended to use the Amazon OpenSearch service instead to have a cost-effective search solution for the website application.

The option that says: Use AWS CodePipeline as the deployment service to deploy Amazon Kinesis as the storage service and an Amazon EC2 instance to serve their website is incorrect. Although AWS CodePipeline is useful for automating release pipelines, it’s not designed to handle the complexities of deploying and managing applications. Additionally, though Amazon Kinesis is typically great for real-time data streaming, it’s not an ideal long-term storage service.

The option that says: Use Amazon CodeDeploy as the deployment service to deploy two Amazon S3 buckets, in which the first one serves as the storage service and the second one for hosting their dynamic website. Use the native search functionality of S3 to satisfy the search feature requirement is incorrect. You cannot host the dynamic application on Amazon S3, and there is no built-in search feature on Amazon S3 that will satisfy the application requirements.

 

References:

https://docs.aws.amazon.com/opensearch-service/latest/developerguide/what-is.html

https://aws.amazon.com/what-is-cloud-object-storage/

https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/concepts.html

 

Check out this Amazon OpenSearch Service Cheat Sheet:

https://tutorialsdojo.com/amazon-opensearch-service/


34. Question
Category: CSAP – Security, Compliance, and Governance
A company is running hundreds of Linux-based Amazon EC2 instances launched with custom AMIs that are dedicated to specific products and services. As part of the security compliance requirements, vulnerability scanning must be done on all EC2 instances wherein each instance must be scanned and pass a Common Vulnerabilities and Exposures (CVE) assessment. Since the development team relies heavily on the custom AMIs for their deployments, the company wants to have an automated process to run the security assessment on any new AMIs and properly tag them before they can be used by the developers. To ensure continuous compliance, the security-approved AMIs must also be scanned every 30 days to check for new vulnerabilities and apply the necessary patches.

Which of the following steps should the Solutions Architect implement to achieve the security requirements? (Select TWO.)

Write a Lambda function that will create automatic approval rules. Create a parameter on AWS SSM Parameter Store to save the list of all security-approved AMI. Set up a managed rule on AWS Config to continuously scan all running EC2 instances. For any detected vulnerability, run the designated SSM Automation document.
Create an Assessment template on Amazon Inspector to target the EC2 instances. Run a detailed CVE assessment scan on all running Amazon EC2 instances launched from the AMIs that need scanning.
Install the AWS Systems Manager (SSM) agent on all EC2 instances. With the agent running, run a detailed CVE assessment scan on the EC2 instances launched from the AMIs that need scanning.
Develop a Lambda function that will create automatic approval rules. Create a parameter on AWS SSM Parameter Store to save the list of all security-approved AMI. Set up a 30-day interval cron rule on Amazon EventBridge to trigger an AWS SSM Automation document run on all EC2 instances.
Check AWS CloudTrail logs to determine the Amazon EC2 instance IDs that were launched from the AMIs that need scanning. Use AWS Config managed rule to run CVE assessment and remediation on the instances.
Incorrect
AWS Systems Manager Automation simplifies common maintenance and deployment tasks of Amazon EC2 instances and other AWS resources. Automation enables you to do the following:

– Build automations to configure and manage instances and AWS resources.

– Create custom runbooks or use pre-defined runbooks maintained by AWS.

– Receive notifications about Automation tasks and runbooks by using Amazon EventBridge.

– Monitor Automation progress and details by using the AWS Systems Manager console.

SSM Automation offers one-click automation for simplifying complex tasks such as creating golden Amazon Machines Images (AMIs) and recovering unreachable EC2 instances. For example, you can use Use the AWS-UpdateLinuxAmi and AWS-UpdateWindowsAmi runbooks to create golden AMIs from a source AMI. You can run custom scripts before and after updates are applied. You can also include or exclude specific packages from being installed.



With AWS EventBridge, you can create rules that self-trigger on an automated schedule in EventBridge using cron or rate expressions. Rate expressions are simpler to define but don’t offer the fine-grained schedule control that cron expressions support. For example, with a cron expression, you can define a rule that triggers at a specified time on a certain day of each week or month. With this, you can schedule running AWS SSM Automation documents to remediate the vulnerable AMIs.

You can use Amazon Inspector to conduct a detailed scan for CVE in your fleet of EC2 instances. Amazon Inspector offers predefined software called an agent that you can optionally install in the operating system of the EC2 instances that you want to assess. Amazon Inspector also has rules packages that help verify whether the EC2 instances in your assessment targets are exposed to common vulnerabilities and exposures (CVEs). Attacks can exploit unpatched vulnerabilities to compromise the confidentiality, integrity, or availability of your service or data. The CVE system provides a reference method for publicly known information security vulnerabilities and exposures.

The option that says: Develop a Lambda function that will create automatic approval rules. Create a parameter on AWS SSM Parameter Store to save the list of all security-approved AMI. Set up a 30-day interval cron rule on Amazon EventBridge to trigger an AWS SSM Automation document run on all EC2 instances is correct because it satisfies the requirement for updating the security-approved AMI, along with scheduled patches every 30-days using SSM Automation document. AWS SSM Automation can automatically pack AMIs after patches are applied.

The option that says: Create an Assessment template on Amazon Inspector to target the EC2 instances. Run a detailed CVE assessment scan on all running Amazon EC2 instances launched from the AMIs that need scanning is correct because Amazon Inspector can run assessments on target EC2 instances to check if they are exposed to common vulnerabilities and exposures (CVEs).

The option that says: Install the AWS Systems Manager (SSM) agent on all EC2 instances. With the agent running, run a detailed CVE assessment scan on the EC2 instances launched from the AMIs that need scanning is incorrect because the SSM agent cannot run a detailed CVE assessment scan on EC2 instances. You have to use Amazon Inspector to satisfy the given requirement.

The option that says: Write a Lambda function that will create automatic approval rules. Create a parameter on AWS SSM Parameter Store to save the list of all security-approved AMI. Set up a managed rule on AWS Config to continuously scan all running EC2 instances. For any detected vulnerability, run the designated SSM Automation document is incorrect because AWS Config cannot automatically run checks on the operating system of your Amazon EC2 instances. The requirement is to run the assessment every 30-days only and not continuously.

The option that says: Check AWS CloudTrail logs to determine the Amazon EC2 instance IDs that were launched from the AMIs that need scanning. Use AWS Config managed rule to run CVE assessment and remediation on the instances is incorrect. Although it is possible to parse the EC2 instance IDs from CloudTrail and determine the vulnerable instances, you still cannot run the CVE assessment in AWS Config for your Amazon EC2 instances. Using Amazon Inspector is the most suitable service to use in running the CVE assessment.

 

References:

https://docs.aws.amazon.com/inspector/latest/userguide/inspector_walkthrough.html

https://docs.aws.amazon.com/systems-manager/latest/userguide/systems-manager-automation.html

https://docs.aws.amazon.com/eventbridge/latest/userguide/scheduled-events.html

 

Check out the AWS Systems Manager and AWS Inspector Cheat Sheet:

https://tutorialsdojo.com/aws-systems-manager/

https://tutorialsdojo.com/amazon-inspector/


35. Question
Category: CSAP – Architecture Design and Implementation Built for the Cloud
A company runs an application in a fleet of Amazon EC2 instances in the us-east-2 region. A database server is hosted in the on-premises data center and follows the BASE (Basically Available, Soft state, Eventual consistency) model rather than the ACID (Atomicity, Consistency, Isolation, Durability) model. The on-premises network has a 10 GB AWS Direct Connect connection to the Amazon VPC in us-east-2. The application relies on this database for normal operations and must meet strict recovery point objectives. When there are many database write requests, the application behaves erratically.

Which of the following options should the solutions architect implement to improve the performance of the application in a cost-effective way?

Create an Amazon SQS queue and develop a consumer process to flush the queue to the on-premises database server. Update the application to enable writing to the SQS queue.
Create a Hadoop cluster using Amazon Elastic Map Reduce (Amazon EMR) and use the S3DistCp tool to synchronize data between the on-premises database and the Hadoop cluster.
Configure Amazon Kinesis Data Streams to capture database write requests from the EC2 instances. Use Amazon Data Firehose to deliver the records to Amazon S3 and periodically synchronize the data with the on-premises database.
Update the application to write to an Amazon DynamoDB table. Feed the table to an Amazon EMR cluster and create a map function that will update the on-premises database for every table update.
Incorrect
Amazon Simple Queue Service (Amazon SQS) offers a secure, durable, and available hosted queue that lets you integrate and decouple distributed software systems and components. Since the application relies on an eventual consistency model, there should be no problem on adding an SQS queue in front of the database.

Decoupling message queuing from the database improves database availability and enables greater message queue scalability. It also provides a more cost-effective use of the database, and mitigates backpressure created when database performance is constrained by message management.

You can use standard message queues in many scenarios, as long as your application can process messages that arrive more than once and out of order, for example:

– Decouple live user requests from intensive background work: Let users upload media while resizing or encoding it.

– Allocate tasks to multiple worker nodes: Process a high number of credit card validation requests.

– Batch messages for future processing: Schedule multiple entries to be added to a database.

Amazon SQS

Since the application follows the eventual consistency model, an SQS can be used to temporarily hold the write requests, while a worker process flushes the queue to the on-premises database.

Therefore, the correct answer is: Create an Amazon SQS queue and develop a consumer process to flush the queue to the on-premises database server. Update the application to enable writing to the SQS queue.

The option that says: Create a Hadoop cluster using Amazon Elastic Map Reduce (Amazon EMR) and use the S3DistCp tool to synchronize data between the on-premises database and the Hadoop cluster is incorrect. S3DistCp tool is typically used to copy large amounts of data from Amazon S3 into HDFS. It is not suitable for synchronizing data to an on-premises database.

The option that says: Configure Amazon Kinesis Data Streams to capture database write requests from the EC2 instances. Use Amazon Data Firehose to deliver the records to Amazon S3 and periodically synchronize the data with the on-premises database is incorrect because Kinesis Data Streams and Firehose are primarily designed for streaming analytics and data ingestion workloads. Writing records to Amazon S3 and synchronizing them later would introduce additional latency and complexity, making it difficult to satisfy strict recovery point objectives for application data.

The option that says: Update the application to write to an Amazon DynamoDB table. Feed the table to an Amazon EMR cluster and create a map function that will update the on-premises database for every table update is incorrect. This may be possible but creating a DynamoDB table with a high WCU and an EMR cluster significantly increases operational costs compared to using an SQS queue.

 

References:

https://aws.amazon.com/blogs/architecture/modernized-database-queuing-using-amazon-sqs-and-aws-services/

https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/welcome.html

https://aws.amazon.com/sqs/features/

 

Check out this Amazon SQS Cheat Sheet:

https://tutorialsdojo.com/amazon-sqs/


36. Question
Category: CSAP – Cost-Optimized Architecture Design
A software development company uses AWS Organizations to manage separate sandbox accounts for its engineering departments. Engineers have administrative and billing permissions through IAM groups to provision and test AWS resources independently. An internal financial review reveals that several departments consistently exceed the allocated monthly spending limits. The company requires a centrally managed solution that automatically restricts new resource provisioning once a sandbox account reaches its monthly cost threshold. The restrictions must not be modifiable by the engineers and must be automatically lifted at the start of the next billing month.

Which solution will meet these requirements?

Configure a monthly cost budget within each sandbox account using AWS Budgets. Publish budget threshold notifications to an Amazon SNS topic that invokes an AWS Lambda function to create and attach a restrictive SCP to the account. Schedule another Lambda function using Amazon EventBridge to detach the SCP at the start of each month.
Configure a monthly cost budget within each sandbox account using AWS Budgets. Publish budget threshold notifications to an Amazon SNS topic that invokes an AWS Lambda function to attach a permissions boundary to the engineering IAM users. Schedule another Lambda function using Amazon EventBridge to remove the permissions boundary at the start of each month.
Configure a monthly cost budget for each sandbox account in the management account using AWS Budgets. Publish budget threshold notifications to an Amazon SNS topic that invokes an AWS Lambda function to create and attach a restrictive SCP to the affected account. Schedule another Lambda function using Amazon EventBridge to detach the SCP at the start of each month.
Configure a monthly cost budget for each sandbox account in the management account using AWS Budgets. Publish budget threshold notifications to an Amazon SNS topic that invokes an AWS Lambda function to attach a restrictive resource control policy (RCP) to the affected account. Schedule another Lambda function using Amazon EventBridge to detach the RCP at the start of each month.
Incorrect
Use AWS Budgets to track and act on your AWS costs and usage. You can use AWS Budgets to monitor your aggregate utilization and coverage metrics for your Reserved Instances (RIs) or Savings Plans.

A budget is only visible to users with access to the account that created the budget and to the budget itself. For example, a management account can create a budget that tracks a specific member account’s cost, but the member account can view the same budget only if it has access to the management account.

Service control policies (SCPs) are an organization-level policy you can use to manage permissions across your organization. SCPs provide central control over the maximum permissions available to IAM users and IAM roles in your organization. SCPs help you to ensure your accounts stay within your organization’s access control guidelines. SCPs are available only in organizations with all features enabled. SCPs aren’t available if your organization has enabled only consolidated billing.

SCPs do not grant permissions to the IAM users and IAM roles in your organization. No permissions are granted by an SCP. An SCP defines a permission guardrail, or sets limits, on the actions that the IAM users and IAM roles in your organization can perform. To grant permissions, the administrator must attach policies to control access, such as identity-based policies attached to IAM users and IAM roles, and resource-based policies attached to resources in your accounts.

AWS Budgets and Automated Cost Governance

When you create a budget that sends notifications to an Amazon Simple Notification Service (Amazon SNS) topic, you need to either have a preexisting Amazon SNS topic or create one. Amazon SNS topics let you send notifications via SNS in addition to email. Your budget must have permissions to send a notification to your topic.

You can use a Lambda Event Function to process Amazon Simple Notification Service (Amazon SNS) notifications. Amazon SNS supports Lambda Event Functions as a target for messages sent to a topic. You can subscribe your function to topics in the same account or in other AWS accounts.

Hence, the correct answer is: Configure a monthly cost budget for each sandbox account in the management account using AWS Budgets. Publish budget threshold notifications to an Amazon SNS topic that invokes an AWS Lambda function to create and attach a restrictive SCP to the affected account. Schedule another Lambda function using Amazon EventBridge to detach the SCP at the start of each month. AWS Budgets can be used to track spending for member accounts from the management account, providing centralized cost governance. When a budget threshold is exceeded, the automation can attach a restrictive Service Control Policy (SCP) to the affected account. SCPs act as organization-wide permission guardrails that limit the maximum permissions available to IAM users and roles in member accounts, regardless of the permissions granted through IAM policies. Because SCPs are managed through AWS Organizations, engineers within the sandbox account cannot modify or remove them. A scheduled EventBridge rule can invoke a Lambda function to remove the SCP at the beginning of the next billing cycle, automatically restoring provisioning permissions.

The option that says: Configure a monthly cost budget within each sandbox account using AWS Budgets. Publish budget threshold notifications to an Amazon SNS topic that invokes an AWS Lambda function to create and attach a restrictive SCP to the account. Schedule another Lambda function using Amazon EventBridge to detach the SCP at the start of each month is incorrect because the requirement calls for a centrally managed solution across AWS Organizations accounts. While the SCP mechanism would typically provide effective enforcement, placing and managing separate budgets within each sandbox account decentralizes budget administration and monitoring. The management account can centrally create and manage budgets for member accounts.

The option that says: Configure a monthly cost budget for each sandbox account in the management account using AWS Budgets. Publish budget threshold notifications to an Amazon SNS topic that invokes an AWS Lambda function to attach a restrictive resource control policy (RCP) to the affected account. Schedule another Lambda function using Amazon EventBridge to detach the RCP at the start of each month is incorrect because Resource Control Policies (RCPs) are resource-centric guardrails that control access to resources, whereas Service Control Policies (SCPs) are principal-centric guardrails that restrict the permissions available to IAM users and roles in member accounts. The requirement is to stop engineers from provisioning new resources after a spending threshold is reached. AWS documentation specifically indicates that SCPs should be used to limit permissions of principals within member accounts, making SCPs the appropriate control rather than RCPs.

The option that says: Configure a monthly cost budget within each sandbox account using AWS Budgets. Publish budget threshold notifications to an Amazon SNS topic that invokes an AWS Lambda function to attach a permissions boundary to the engineering IAM users. Schedule another Lambda function using Amazon EventBridge to remove the permissions boundary at the start of each month is incorrect because permissions boundaries are IAM-level controls that apply only to specific IAM users or roles. They do not provide the organization-wide, centrally enforced guardrails available through AWS Organizations SCPs. Since the engineers already have administrative permissions within their accounts, a permissions-boundary approach would not provide the same level of centralized governance and protection against modification as an SCP applied through AWS Organizations. SCPs are specifically designed to enforce non-bypassable permission guardrails across member accounts.

 

References:

https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html

https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scps.html

https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-sns-policy.html

https://docs.aws.amazon.com/lambda/latest/dg/with-sns.html

 

Check out this AWS Billing and Cost Management Cheat Sheet:

https://tutorialsdojo.com/aws-billing-and-cost-management/


37. Question
Category: CSAP – Cost-Optimized Architecture Design
A company offers a service that allows users to upload media files through a web portal. The web servers accept the media files and are directly uploaded to the on-premises Network Attached Storage (NAS server). For each uploaded media file, a corresponding message is sent to the message queue. A processing server picks up each message and processes each media file, which can take up to 30 minutes to process. The company noticed that the number of media files waiting in the processing queue is significantly higher during business hours, but the processing server quickly catches up after business hours. To save costs, the company hired a Solutions Architect to improve the media processing by migrating the workload to AWS Cloud.

Which of the following options is the most cost-effective solution?

Reconfigure the existing web servers to publish messages to a standard queue on Amazon SQS. Create an AWS Lambda function that will pull requests from the SQS queue and process the media files. Invoke the Lambda function every time a new message is sent to the queue. Send the processed media files to an Amazon S3 bucket.
Reconfigure the existing web servers to publish messages to a standard queue on Amazon SQS. Create an Auto Scaling group of Amazon EC2 instances that will pull requests from the queue and process the media files. Configure the Auto Scaling group to scale based on the length of the SQS queue. Send the processed media files to an Amazon S3 bucket.
Reconfigure the existing web servers to publish messages to a queue in Amazon MQ. Create an Auto Scaling group of Amazon EC2 instances that will pull requests from the queue and process the media files. Configure the Auto Scaling group to scale based on the length of the Amazon SQS queue. Send the processed media files to an Amazon EFS mount point and shut down the EC2 instances after processing is complete.
Reconfigure the existing web servers to publish messages to a queue in Amazon MQ. Create an AWS Lambda function that will pull requests from the Amazon SQS queue and process the media files. Invoke the Lambda function every time a new message is sent to the queue. Send the processed media files to an Amazon EFS volume.
Incorrect
Amazon Simple Queue Service (Amazon SQS) offers a secure, durable, and available hosted queue that lets you integrate and decouple distributed software systems and components. Amazon SQS offers “standard” as the default queue type. Standard queues support at-least-once message delivery.

You can use standard message queues in many scenarios, as long as your application can process messages that arrive more than once and out of order, for example:

– Decouple live user requests from intensive background work – Let users upload media while resizing or encoding it.

– Allocate tasks to multiple worker nodes – Process a high number of credit card validation requests.

– Batch messages for future processing – Schedule multiple entries to be added to a database.

You can scale-in/scale-out your Amazon EC2 Auto Scaling group in response to changes in system load in an Amazon Simple Queue Service (Amazon SQS) queue. For example, suppose that you have a web app that lets users upload images and use them online. In this scenario, each image requires resizing and encoding before it can be published. The app runs on EC2 instances in an Auto Scaling group, and it’s configured to handle your typical upload rates. Unhealthy instances are terminated and replaced to maintain current instance levels at all times.

Amazon SQS

The app places the raw bitmap data of the images in an SQS queue for processing. It processes the images and then publishes the processed images where they can be viewed by users. The architecture for this scenario works well if the number of image uploads doesn’t vary over time. But if the number of uploads changes over time, you might consider using dynamic scaling to scale the capacity of your Auto Scaling group. If you use a target tracking scaling policy based on a custom Amazon SQS queue metric, dynamic scaling can adjust to the demand curve of your application more effectively.

Amazon SQS is a queue service that is highly scalable, simple to use, and doesn’t require you to set up message brokers. AWS recommends this service for new applications that can benefit from nearly unlimited scalability and simple APIs.

Amazon MQ is a managed message broker service that provides compatibility with many popular message brokers. AWS recommends Amazon MQ for migrating applications from existing message brokers that rely on compatibility with APIs such as JMS or protocols such as AMQP, MQTT, OpenWire, and STOMP.

Hence, the correct answer is: Reconfigure the existing web servers to publish messages to a standard queue on Amazon SQS. Create an Auto Scaling group of Amazon EC2 instances that will pull requests from the queue and process the media files. Configure the Auto Scaling group to scale based on the length of the SQS queue. Send the processed media files to an Amazon S3 bucket.

The option that says: Reconfigure the existing web servers to publish messages to a standard queue on Amazon SQS. Create an AWS Lambda function that will pull requests from the SQS queue and process the media files. Invoke the Lambda function every time a new message is sent to the queue. Send the processed media files to an Amazon S3 bucket is incorrect. Although this answer is the most cost-effective, AWS Lambda only allows functions to run up to 15 minutes. Remember that the media files can take up to 30 minutes to process.

The option that says: Reconfigure the existing web servers to publish messages to a queue in Amazon MQ. Create an Auto Scaling group of Amazon EC2 instances that will pull requests from the queue and process the media files. Configure the Auto Scaling group to scale based on the length of the Amazon SQS queue. Send the processed media files to an Amazon EFS mount point and shut down the EC2 instances after processing is complete is incorrect. It is recommended to use Amazon SQS for this because it is not stated in the scenario to have compatibility with JMS or other protocols like MQTT AMQP, etc. Also, storing media files on Amazon EFS is more expensive than using Amazon S3.

The option that says: Reconfigure the existing web servers to publish messages to a queue in Amazon MQ. Create an AWS Lambda function that will pull requests from the Amazon SQS queue and process the media files. Invoke the Lambda function every time a new message is sent to the queue. Send the processed media files to an Amazon EFS volume is incorrect. Lambda functions cannot run for more than 15 minutes, while in the scenario, the processing time is 30 minutes. Moreover, storing media files on Amazon EFS is typically expensive than using Amazon S3.

 

References:

https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/standard-queues.html

https://docs.aws.amazon.com/autoscaling/ec2/userguide/as-using-sqs-queue.html

https://docs.aws.amazon.com/autoscaling/ec2/userguide/as-scale-based-on-demand.html

 

Check out these Amazon SQS and Amazon MQ Cheat Sheets:

https://tutorialsdojo.com/amazon-sqs/

https://tutorialsdojo.com/amazon-mq/


38. Question
Category: CSAP – Security, Compliance, and Governance
A company runs a finance-related application on a fleet of Amazon EC2 instances inside a private subnet of a VPC in AWS. To access the application, the instances are behind an internet-facing Application Load Balancer (ALB). As part of security compliance, the company is required to have a solution that allows it to inspect network payloads that are being sent to the application. Analyzing the network payloads will help in reverse-engineering sophisticated network attacks that the application may experience.

Which of the following options should the solutions architect implement to meet the company requirements?

Configure Traffic Mirroring on the elastic network interface of the EC2 instances. Send the mirrored traffic to a monitoring appliance for storage and inspection.
Go to the Amazon VPC console and create a VPC flow log. Set the destination of flow log data to an Amazon S3 bucket for analysis.
Create a new AWS web ACL with blank rules and a default “Allow” action. Associate the ALB to this web ACL. Enable logging on web ACL and send them to Amazon CloudWatch Logs for analysis.
Go to the Amazon EC2 console and enable “Access logs” for the ALB. Send the ALB access logs to Amazon AppFlow for payload inspection and to an Amazon S3 bucket for long-term storage.
Incorrect
Traffic Mirroring is an Amazon VPC feature that you can use to copy network traffic from an elastic network interface of Amazon EC2 instances. You can then send the traffic to out-of-band security and monitoring appliances for:

-Content inspection

-Threat monitoring

-Troubleshooting

The security and monitoring appliances can be deployed as individual instances or as a fleet of instances behind a Network Load Balancer with a UDP listener. Traffic Mirroring supports filters and packet truncation so that you only extract the traffic of interest to monitor by using monitoring tools of your choice.



Traffic Mirroring copies inbound and outbound traffic from the network interfaces that are attached to your Amazon EC2 instances. You can send the mirrored traffic to the network interface of another EC2 instance or a Network Load Balancer that has a UDP listener. The traffic mirror source and the traffic mirror target (monitoring appliance) can be in the same VPC. Or they can be in different VPCs that are connected through intra-Region VPC peering or a transit gateway.

Therefore, the correct answer is: Configure Traffic Mirroring on the elastic network interface of the EC2 instances. Send the mirrored traffic to a monitoring appliance for storage and inspection. Traffic Mirroring can copy network traffic from an elastic network interface and send it to a monitoring appliance for inspection.

The option that says: Go to the Amazon VPC console and create a VPC flow log. Set the destination of flow log data to an Amazon S3 bucket for analysis is incorrect. This will log network data on all resources on the VPC, not just the EC2 cluster in question. Additionally, VPC flow log data only contain OSI Layer 4 (Transport) information. This does not include payload contents.

The option that says: Go to the Amazon EC2 console and enable “Access logs” for the ALB. Send the ALB access logs to Amazon AppFlow for payload inspection and to an Amazon S3 bucket for long-term storage is incorrect. Amazon AppFlow is used for transferring data between Software-as-a-Service (SaaS) applications, not for payload inspection. ALB access logs have similar content to HTTP/HTTPS logs, however, it only contains the request path and some headers on the logs. The payload itself is not recorded.

The option that says: Create a new AWS web ACL with blank rules and a default “Allow” action. Associate the ALB to this web ACL. Enable logging on web ACL and send them to Amazon CloudWatch Logs for analysis is incorrect. You can capture information about the web requests that are evaluated by AWS WAF and send them to AWS CloudWatch Logs. However, CloudWatch Logs is designed for searching and querying logs. You will only see the details of the request packet and not the payload itself. If you need a more sophisticated analysis and inspection of the request payload, it would be better to use a dedicated monitoring appliance.

 

References:

https://docs.aws.amazon.com/vpc/latest/mirroring/what-is-traffic-mirroring.html

https://docs.aws.amazon.com/vpc/latest/mirroring/traffic-mirroring-how-it-works.html

https://docs.aws.amazon.com/vpc/latest/mirroring/tm-example-inbound-tcp.html

 

Check out this Amazon VPC Cheat Sheet:

https://tutorialsdojo.com/amazon-vpc/


39. Question
Category: CSAP – Cost-Optimized Architecture Design
A company is running a financial modeling application on the AWS cloud. The application tier runs on an Auto Scaling group of Amazon EC2 instances. A separate EC2 cluster with a fixed number of instances is hosting the 200 TB of financial data in a shared file system. The application reads and processes the data on the shared filesystem to generate an overall financial report, which takes about 72 hours to complete. This whole process only needs to run at the end of each month, but the storage tier instances are running continuously to retain all the data in the shared file system.

As the storage tier takes up a large percentage of operational costs, the management wants to reduce the cost of the storage tier while maintaining the high-performance access needed by the application during its 72-hour run.

Which of the following options should the solutions architect implement that will have the largest overall cost reduction?

For the data tier, create an Amazon S3 bucket and move the objects of the existing shared file system to it. Use S3 Glacier Instant Retrieval Storage class to save costs. Use lazy-loading on an Amazon FSx for Lustre filesystem to import the contents of the S3 bucket. Use this filesystem as shared storage for the application tier EC2 instances for the duration of the job and delete it once the job is completed.
For the data tier, use Mountpoint for Amazon S3 to access the financial data directly from an S3 bucket. This will eliminate the need for a shared file system and reduce costs. Mount the S3 bucket on the application tier EC2 instances and run the job directly from it.
For the data tier, create an Amazon S3 bucket and move the objects of the existing shared file system to it. Use S3 Intelligent-Tiering Storage class to save costs. Use lazy-loading on an Amazon FSx for Lustre filesystem to import the contents of the S3 bucket. Use this filesystem as shared storage for the application tier EC2 instances for the duration of the job and delete it once the job is completed.
For the data tier, create an Amazon EFS filesystem and move the objects of the existing shared file system to it. Since the data will only be used once a month, use EFS Standard–Infrequent Access (IA) class to save costs. Mount this filesystem as shared storage for the application tier EC2 instance for the duration of the job.
Incorrect
Amazon FSx for Lustre is a large-scale, distributed parallel file system powering the workloads of most of the largest supercomputers. It is popular among AWS customers for high-performance computing workloads, such as meteorology, life science, and engineering simulations. It is also used in media and entertainment, as well as the financial services industry. If your workloads require fast, POSIX-compliant file system access to your S3 buckets, then you can use FSx for Lustre to link your S3 buckets to a file system and keep data synchronized between the file system and S3 in both directions.

Amazon FSx for Lustre offers a choice of solid-state drive (SSD) and hard disk drive (HDD) storage types that are optimized for different data processing requirements.

FSx for Lustre integrates with Amazon S3, making it easier for you to process cloud datasets using the Lustre high-performance file system. When linked to an Amazon S3 bucket, an FSx for Lustre file system transparently presents S3 objects as files. Amazon FSx imports listings of all existing files in your S3 bucket at file system creation. Amazon FSx can also import listings of files added to the data repository after the file system is created. You can set the import preferences to match your workflow needs. The file system also makes it possible for you to write file system data back to S3. Data repository tasks simplify the transfer of data and metadata between your FSx for Lustre file system and its durable data repository on Amazon S3.

FSx for Lustre integrates with Amazon S3

Therefore, the correct answer is: For the data tier, create an Amazon S3 bucket and move the objects of the existing shared file system to it. Use S3 Intelligent-Tiering Storage class to save costs. Use lazy-loading on an Amazon FSx for Lustre filesystem to import the contents of the S3 bucket. Use this filesystem as shared storage for the application tier EC2 instances for the duration of the job and delete it once the job is completed. The FSx for Lustre filesystem can temporarily load the data from S3 and share it among the application tier instances. This is cheaper as we can use S3 for long-term storage and FSx for Lustre for the temporary shared file system.

The option that says: For the data tier, create an Amazon EFS filesystem and move the objects of the existing shared file system to it. Since the data will only be used once a month, use EFS Standard–Infrequent Access (IA) class to save costs. Mount this filesystem as shared storage for the application tier EC2 instance for the duration of the job is incorrect. Amazon EFS Filesystem costs significantly more than standard Amazon S3 storage costs.

The option that says: For the data tier, create an Amazon S3 bucket and move the objects of the existing shared file system to it. Use S3 Glacier Instant Retrieval Storage class to save costs. Use lazy-loading on an Amazon FSx for Lustre filesystem to import the contents of the S3 bucket. Use this filesystem as shared storage for the application tier EC2 instances for the duration of the job and delete it once the job is completed is incorrect. S3 Glacier is typically recommended for long-lived archive data accessed once a quarter. Also, S3 Glacier has additional charges for retrieving data from cold storage.

The option that says: For the data tier, use Mountpoint for Amazon S3 to access the financial data directly from an S3 bucket. This will eliminate the need for a shared file system and reduce costs. Mount the S3 bucket on the application tier EC2 instances and run the job directly from it is incorrect because Mountpoint for Amazon S3 is optimized for read-heavy workloads with sequential access patterns, but it does not offer the high-throughput, low-latency performance required for intensive data processing like financial modeling. It lacks POSIX compliance and does not support full file system semantics, which may cause compatibility issues with applications expecting traditional shared file systems. Additionally, it doesn’t primarily support parallel access with the same efficiency as FSx for Lustre.

 

References:

https://aws.amazon.com/blogs/storage/persistent-storage-for-high-performance-workloads-using-amazon-fsx-for-lustre/

https://aws.amazon.com/blogs/aws/enhanced-amazon-s3-integration-for-amazon-fsx-for-lustre/

https://docs.aws.amazon.com/fsx/latest/LustreGuide/what-is.html

 

Check out these Amazon S3 and Amazon FSx for Lustre Cheat Sheets:

https://tutorialsdojo.com/amazon-s3/

https://tutorialsdojo.com/amazon-efs-vs-amazon-fsx-for-windows-vs-amazon-fsx-for-lustre/


40. Question
Category: CSAP – Security, Compliance, and Governance
An Amazon partner company plans to host its application on a fleet of Amazon EC2 instances in an Auto Scaling group on a public subnet inside a VPC. A single security group is associated with all the EC2 instances. On a private subnet in the same region, an Amazon Aurora MySQL DB Cluster is created to be accessed by the application. A different security group is associated with the DB Cluster. The solutions architect has been tasked to provide access from the application to the DB Cluster.

Which of the following options is the recommended implementation to meet the application requirements while providing the least-privilege permissions? (Select TWO.)

On the Amazon EC2 instances’ security group, create an inbound rule with the source as the DB cluster’s security group using the default Aurora port 3306.
On the Amazon Aurora cluster’s security group, create an outbound rule with the destination as the Amazon EC2 instances’ security group using the default Aurora port 3306.
To restrict communication in a different subnet, update the inbound Network Access Control List (NACL) of the private subnet to allow access from the public subnet CIDR with default Aurora port 3306.
To restrict communication in a different subnet, update the outbound Network Access Control List (NACL) of the public subnet to allow access to the private subnet CIDR with the default Aurora port 3306.
On the Amazon Aurora cluster’s security group, create an inbound rule with the source as the Amazon EC2 instances’ security group using the default Aurora port 3306.
On the Amazon EC2 instances’ security group, create an outbound rule with the destination as the DB cluster’s security group using the default Aurora port 3306.
Incorrect
A security group controls the traffic that is allowed to reach and leave the resources that it is associated with. For example, after you associate a security group with an EC2 instance, it controls the inbound and outbound traffic for the instance.

When you create a VPC, it comes with a default security group. You can create additional security groups for each VPC. You can associate a security group only with resources in the VPC for which it is created. For each security group, you add rules that control the traffic based on protocols and port numbers. There are separate sets of rules for inbound traffic and outbound traffic.

The rules of a security group control the inbound traffic that’s allowed to reach the resources that are associated with the security group. The rules also control the outbound traffic that’s allowed to leave them.

You can add or remove rules for a security group (also referred to as authorizing or revoking inbound or outbound access). A rule applies either to inbound traffic (ingress) or outbound traffic (egress). You can grant access to a specific source or destination.

Security groups are stateful. For example, if you send a request from an instance, the response traffic for that request is allowed to reach the instance regardless of the inbound security group rules. Responses to allowed inbound traffic are allowed to leave the instance, regardless of the outbound rules.



The option that says: On the Amazon EC2 instances’ security group, create an outbound rule with the destination as the DB cluster’s security group using the default Aurora port 3306 is correct. The application on the EC2 instance will initiate the connection to the DB cluster, thus, an outbound rule is needed on the instances security group with the destination set as the DB cluster security group.

The option that says: On the Amazon Aurora cluster’s security group, create an inbound rule with the source as the Amazon EC2 instances’ security group using the default Aurora port 3306 is correct. The DB cluster will be receiving requests from the EC2 instances, thus, an inbound rule is needed, and the source is the EC2 instances security group.

The option that says: On the Amazon EC2 instances’ security group, create an inbound rule with the source as the DB cluster’s security group using the default Aurora port 3306 is incorrect. The application on the EC2 instance will initiate the connection to the DB cluster, thus, an outbound rule is needed on the instances security group.

The option that says: On the Amazon Aurora cluster’s security group, create an outbound rule with the destination as the Amazon EC2 instances’ security group using the default Aurora port 3306 is incorrect. You don’t need to add an outbound rule on the DB security because the DB clusters do not initiate connections. Any request received with the inbound rule will be automatically allowed to reply to the source.

The option that says: To restrict communication in a different subnet, update the outbound Network Access Control List (NACL) of the public subnet to allow access to the private subnet CIDR with the default Aurora port 3306 is incorrect. This may be possible, however, you should not use CIDR as this will open the communication from other EC2 instances on the subnet as well. It is recommended to use security group IDs for this scenario.

The option that says: To restrict communication in a different subnet, update the inbound Network Access Control List (NACL) of the private subnet to allow access from the public subnet CIDR with default Aurora port 3306 is incorrect. This may be possible, however, you should not use CIDR as this will open the communication from other EC2 instances on the subnet as well. It is recommended to use security group IDs for this scenario.

 

References:

https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html

https://docs.aws.amazon.com/vpc/latest/userguide/VPC_SecurityGroups.html

https://docs.aws.amazon.com/vpc/latest/userguide/vpc-network-acls.html

https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/CHAP_Tutorials.WebServerDB.CreateVPC.html

 

Check out this Amazon VPC Cheat Sheet:

https://tutorialsdojo.com/amazon-vpc/

 

Check out this Security Group vs. NACL comparison:

https://tutorialsdojo.com/security-group-vs-nacl/


41. Question
Category: CSAP – Security, Compliance, and Governance
A world-renowned logistics company runs its global enterprise e-commerce platform on the AWS cloud. The company has built a multi-tier web application running in a VPC that uses an Elastic Load Balancer in front of both the web tier and the app tier, with static assets served directly from an Amazon S3 bucket. It uses a combination of Amazon RDS and DynamoDB for the dynamic data and then archiving nightly into an Amazon S3 bucket for further processing with Amazon Elastic MapReduce. After a routine audit, the company found questionable log entries and suspected that someone is attempting to gain unauthorized access to the system. The solutions architect has been tasked to improve the security of the architecture from DDoS, SQL injection, and HTTP flood attacks as well as from bad bots (content scrapers).

Which of the following approach provides the MOST suitable and scalable solution to protect the infrastructure from these kinds of security attacks?

Insert the identified suspect's source IP as an explicit inbound deny to the network ACL rules of the web tier's subnet. Set up AWS Config to periodically audit the network ACLs and ensure that the blacklisted IP addresses are always in place.
Create an identical application stack that acts as a standby environment in another AWS region by using an AWS CloudFormation template. Use AWS CloudFormation StackSets to deploy the new stack and configure the security groups as well as network ACLs of the EC2 instances. Use Amazon Macie to protect the data stored in the Amazon S3 bucket. Create a Route 53 failover routing policy and configure an active-passive failover.
Establish an AWS Direct Connect (DX) connection to the VPC through a Direct Connect partner. Configure Internet connectivity to filter the traffic in hardware Web Application Firewall (WAF) and then reroute the traffic through the DX connection into the application. Use the company's wide area network (WAN) to send traffic over the DX connection.
Set up AWS WAF and AWS Shield Advanced on all web endpoints. Launch AWS WAF rules against SQL injection and other common web exploits.
Incorrect
AWS Shield is a managed Distributed Denial of Service (DDoS) protection service that safeguards applications running on AWS. AWS Shield provides always-on detection and automatic inline mitigations that minimize application downtime and latency, so there is no need to engage AWS Support to benefit from DDoS protection.

AWS WAF is a web application firewall that helps protect your web applications from common web exploits that could affect application availability, compromise security, or consume excessive resources. AWS WAF gives you control over which traffic to allow or block to your web applications by defining customizable web security rules. You can use AWS WAF to create custom rules that block common attack patterns, such as SQL injection or cross-site scripting, and rules that are designed for your specific application. New rules can be deployed within minutes, letting you respond quickly to changing traffic patterns. Also, AWS WAF includes a full-featured API that you can use to automate the creation, deployment, and maintenance of web security rules.



Hence, the correct answer is: Set up AWS WAF and AWS Shield Advanced on all web endpoints. Launch AWS WAF rules against SQL injection and other common web exploits.

The option that says: Create an identical application stack that acts as a standby environment in another AWS region by using an AWS CloudFormation template. Use AWS CloudFormation StackSets to deploy the new stack and configure the security groups as well as network ACLs of the EC2 instances. Use Amazon Macie to protect the data stored in the Amazon S3 bucket. Create a Route 53 failover routing policy and configure an active-passive failover is incorrect because this solution doesn’t provide the necessary security protection against DDoS and other web vulnerability attacks. It only provides a disaster recovery plan in the event that your primary environment goes down. You have to set up AWS WAF and AWS Shield Advanced instead.

The option that says: Insert the identified suspect’s source IP as an explicit inbound deny to the network ACL rules of the web tier’s subnet. Set up AWS Config to periodically audit the network ACLs and ensure that the blacklisted IP addresses are always in place is incorrect. Even though blocking certain IPs will mitigate the risk, the attacker could maneuver the IP address and circumvent the IP check by NACL, and it does not prevent attacks from new sources of threat.

The option that says: Establish an AWS Direct Connect (DX) connection to the VPC through a Direct Connect partner. Configure Internet connectivity to filter the traffic in hardware Web Application Firewall (WAF) and then reroute the traffic through the DX connection into the application. Use the company’s wide area network (WAN) to send traffic over the DX connection is incorrect. Although this option could work, the setup is very complex and it is not a cost-effective solution. Using the AWS Shield Advanced and AWS WAF combination is still the better solution.

 

References:

https://aws.amazon.com/waf/

https://www.slideshare.net/AmazonWebServices/aws-august-webinar-series-ddos-resiliency

 

Check out these AWS WAF and Shield Cheat Sheets:

https://tutorialsdojo.com/aws-waf/

https://tutorialsdojo.com/shield/


42. Question
Category: CSAP – Resilience, Migration, and Business Continuity
A major telecommunications company is planning to set up a disaster recovery solution for its Amazon Redshift cluster which is being used by its online data analytics application. Database encryption is enabled on their clusters using AWS KMS and it is required that the recovery site should be at least 500 miles from their primary cloud location.

Which of the following is the most suitable solution to meet these requirements and to make its architecture highly available?


Set up a snapshot copy grant for a master key in the destination region and enable cross-region snapshots in your Redshift cluster to copy snapshots of the cluster to another region.
In your Redshift cluster, enable the cross-region snapshot copy feature to copy snapshots to another region.
Create a new AWS CloudFormation stack that will deploy the cluster in another region and will regularly back up the data to an S3 bucket, configured with cross-region replication. In case of an outage in the primary region, just use the snapshot from the S3 bucket and then start the cluster.
Develop a scheduled job using AWS Lambda which will regularly take a snapshot of the Redshift cluster and copy it to another region.
Incorrect
Snapshots are point-in-time backups of a cluster. There are two types of snapshots: automated and manual. Amazon Redshift stores these snapshots internally in Amazon S3 by using an encrypted Secure Sockets Layer (SSL) connection. Amazon Redshift automatically takes incremental snapshots that track changes to the cluster since the previous automated snapshot.



Automated snapshots retain all of the data required to restore a cluster from a snapshot. You can take a manual snapshot any time. When you restore from a snapshot, Amazon Redshift creates a new cluster and makes the new cluster available before all of the data is loaded, so you can begin querying the new cluster immediately. The cluster streams data on demand from the snapshot in response to active queries, then loads the remaining data in the background.

When you launch an Amazon Redshift cluster, you can choose to encrypt it with a master key from the AWS Key Management Service (AWS KMS). AWS KMS keys are specific to a region. If you want to enable cross-region snapshot copy for an AWS KMS-encrypted cluster, you must configure a snapshot copy grant for a master key in the destination region so that Amazon Redshift can perform encryption operations in the destination region.

Therefore, the correct answer is: Set up a snapshot copy grant for a master key in the destination region and enable cross-region snapshots in your Redshift cluster to copy snapshots of the cluster to another region.

The option that says: Create a new AWS CloudFormation stack that will deploy the cluster in another region and will regularly back up the data to an S3 bucket, configured with cross-region replication. In case of an outage in the primary region, just use the snapshot from the S3 bucket and then start the cluster is incorrect. Using a combination of CloudFormation and a separate S3 bucket entails a lot of configuration and set up compared with just enabling cross-region snapshot copy in your Redshift cluster.

The option that says: Develop a scheduled job using AWS Lambda which will regularly take a snapshot of the Redshift cluster and copy it to another region is incorrect. It is not recommended to use AWS Lambda to copy data on your Redshift cluster to another region. You simply have to enable cross-region snapshot copy in your Redshift cluster in order to meet the requirement.

The option that says: In your Redshift cluster, enable the cross-region snapshot copy feature to copy snapshots to another region is incorrect. Although it is right to use the cross-region snapshot copy feature, you still have to configure a snapshot copy grant for a master key in the destination region so that Amazon Redshift can perform encryption operations in the destination region.

 

References:

https://docs.aws.amazon.com/redshift/latest/mgmt/managing-snapshots-console.html#snapshot-crossregioncopy-configure

https://docs.aws.amazon.com/redshift/latest/mgmt/working-with-snapshots.html

 

Check out this Amazon Redshift Cheat Sheet:

https://tutorialsdojo.com/amazon-redshift/

 

Tutorials Dojo’s AWS Certified Solutions Architect Professional Exam Study Guide:

https://tutorialsdojo.com/aws-certified-solutions-architect-professional/


43. Question
Category: CSAP – Resilience, Migration, and Business Continuity
A company is building an innovative AI-powered traffic monitoring portal and uses the AWS Global Infrastructure to host its cloud infrastructure. The application should track key performance indicators (KPIs) such as traffic flow, congestion levels, and incident response times across the city.

For the initial deployment, the application would be used by an entire city. The application must meet strict recovery point objectives and recovery time objectives to ensure it remains highly available and fault-tolerant to avoid unnecessary downtime.

Which of the following options is the MOST suitable architecture to implement?

Launch an AWS Auto Scaling group of Amazon EC2 instances on three Availability Zones. Attach an application load balancer to the Auto Scaling Group. Use Amazon Aurora with Aurora Replicas as the database tier. Use Amazon Route 53 and create an Alias record that points to the ELB.
Use Amazon ElastiCache for the database caching of the portal. Launch an AWS Auto Scaling group of Amazon EC2 instances on four Availability Zones. Attach an application load balancer to the Auto Scaling Group. Use a MySQL RDS instance with Multi-AZ deployments configuration and Read Replicas. Use Amazon Route 53 and create a CNAME that points to the ELB.
Launch an AWS Auto Scaling group of Amazon EC2 instances on two Availability Zones. Attach an application load balancer to the Auto Scaling Group. Use a MySQL RDS instance with Multi-AZ deployments configuration. Use Amazon Route 53 and create an A record that points to the ELB.
Use Amazon DynamoDB as the database of the portal. Launch an AWS Auto Scaling group of Amazon EC2 instances on four Availability Zones. Attach an application load balancer to the Auto Scaling Group. Use Amazon Route 53 and create an A record that points to the ELB.
Incorrect
Suppose that you start out running your app or website on a single EC2 instance, and over time, traffic increases to the point that you require more than one instance to meet the demand. You can launch multiple EC2 instances from your AMI and then use Elastic Load Balancing to distribute incoming traffic for your application across these EC2 instances. This increases the availability of your application. Placing your instances in multiple Availability Zones also improves the fault tolerance in your application. If one Availability Zone experiences an outage, traffic is routed to the other Availability Zone.



You can use Amazon EC2 Auto Scaling to maintain a minimum number of running instances for your application at all times. Amazon EC2 Auto Scaling can detect when your instance or application is unhealthy and replace it automatically to maintain the availability of your application. You can also use Amazon EC2 Auto Scaling to scale your Amazon EC2 capacity up or down automatically based on demand, using criteria that you specify.

In this scenario, all of the options are highly available architectures. The main difference here is how they use Route 53.

The correct answer is the option that says: Launch an Auto Scaling group of EC2 instances on three Availability Zones. Attach an application load balancer to the Auto Scaling Group. Use Amazon Aurora with Aurora Replicas as the database tier. Use Route 53 and create an Alias record that points to the ELB. It uses the correct type of record in Route 53, which is an alias record, to point to the ELB.

The option that says: Launch an Auto Scaling group of EC2 instances on two Availability Zones. Attach an application load balancer to the Auto Scaling Group. Use a MySQL RDS instance with Multi-AZ deployments configuration. Use Route 53 and create an A record that points to the ELB is incorrect. You need to create an Alias record with the DNS name and not a normal A-record that points to an IP address.

The option that says: Use DynamoDB as the database of the portal. Launch an Auto Scaling group of EC2 instances on four Availability Zones. Attach an application load balancer to the Auto Scaling Group. Use Route 53 and create an A record that points to the ELB is incorrect. To route domain traffic to an ELB load balancer, use Amazon Route 53 to create an alias resource record set that points to your load balancer.

The option that says: Use ElastiCache for the database caching of the portal. Launch an Auto Scaling group of EC2 instances on four Availability Zones. Attach an application load balancer to the Auto Scaling Group. Use a MySQL RDS instance with Multi-AZ deployments configuration and Read Replicas. Use Route 53 and create a CNAME that point to the ELB is incorrect. You have to use an Alias record to route to the ELB and not a CNAME record.

 

References:

https://docs.aws.amazon.com/AmazonS3/latest/dev/WebsiteHosting.html

https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/routing-to-elb-load-balancer.html

https://docs.aws.amazon.com/autoscaling/ec2/userguide/attach-load-balancer-asg.html

 

Check out this Amazon Route 53 Cheat Sheet:

https://tutorialsdojo.com/amazon-route-53/

 

Tutorials Dojo’s AWS Certified Solutions Architect Professional Exam Study Guide:

https://tutorialsdojo.com/aws-certified-solutions-architect-professional/


44. Question
Category: CSAP – Architecture Design and Implementation Built for the Cloud
A data analytics company is running simulations on a high-performance computing (HPC) cluster in AWS. The compute node and storage are tightly coupled to achieve the best performance possible. The running simulations on the cluster produce thousands of large files stored on an Amazon EFS share that is shared across 200 Amazon EC2 instances. Several more simulation jobs need to be run on the cluster so the number of nodes has been increased to 1000 instances. However, the bigger cluster performed below the expectations of the company. The Solutions Architect was tasked to implement a solution that will achieve maximum performance from the HPC cluster.

Which of the following options are the recommended actions to achieve this? (Select THREE.)

Improve the storage performance by using Amazon EBS Throughput Optimized volumes configured on RAID 0 mode. This allows for much higher IOPS compared to Amazon EFS.
Improve the performance and scalability of the HPC cluster by spreading the Amazon EC2 instances into multiple Availability Zones. Improve the storage performance by using Amazon EBS volumes configured on RAID 0 mode. This allows for much higher IOPS compared to Amazon EFS.
Improve the performance by placing all the compute nodes as close to each other. Re-launch all the Amazon EC2 instances within a single Availability Zone in a cluster placement group.
Improve the network performance of each node by attaching multiple network interfaces to the Amazon EC2 instances. This ensures that the network bandwidth is not a bottleneck.
Improve the storage performance by implementing Amazon FSx for Lustre instead of using Amazon EFS.
Improve the network performance of each node by using Amazon EC2 instances with an Elastic Fabric Adapter (EFA) network interface.
Incorrect
In this scenario, the shared Amazon EFS storage and the spreading of the compute nodes on multiple AZs cause sluggishness on both the storage and network performance of the HPC cluster. For a tightly-coupled HPC cluster, you want the Amazon EC2 instances to be launched on a single Availability Zone.



When you launch a new EC2 instance, the EC2 service attempts to place the instance in such a way that all of your instances are spread out across underlying hardware to minimize correlated failures. You can use placement groups to influence the placement of a group of interdependent instances to meet the needs of your workload. Depending on the type of workload, you can create a placement group using one of the following placement strategies:

Cluster – packs instances close together inside an Availability Zone. This strategy enables workloads to achieve the low-latency network performance necessary for tightly-coupled node-to-node communication that is typical of HPC applications.

Partition – spreads your instances across logical partitions such that groups of instances in one partition do not share the underlying hardware with groups of instances in different partitions. This strategy is typically used by large distributed and replicated workloads, such as Hadoop, Cassandra, and Kafka.

Spread – strictly places a small group of instances across distinct underlying hardware to reduce correlated failures.

Elastic Fabric Adapter (EFA) is a network interface for Amazon EC2 instances that enables customers to run applications requiring high levels of inter-node communications at scale on AWS. Its custom-built operating system (OS) bypass hardware interface enhances the performance of inter-instance communications, which is critical to scaling these applications. EFA’s unique OS bypass networking mechanism provides a low-latency, low-jitter channel for inter-instance communications. This enables your tightly-coupled HPC or distributed machine learning applications to scale to thousands of cores, making your applications run faster.



Amazon FSx for Lustre makes it easy and cost-effective to launch and run the popular, high-performance Lustre file system. You use Lustre for workloads where speed matters, such as machine learning, high-performance computing (HPC), video processing, and financial modeling. Amazon FSx file systems provide up to multiple GB/s of throughput and hundreds of thousands of IOPS. The specific amount of throughput and IOPS that your workload can drive on your file system depends on the throughput capacity and storage capacity configuration of your file system, along with the nature of your workload, including the size of the active working set.

The open-source Lustre file system is designed for applications that require fast storage—where you want your storage to keep up with your computing capacity. Lustre was built to solve the problem of quickly and cheaply processing the world’s ever-growing datasets. It’s a widely used file system designed for the fastest computers in the world. It provides submillisecond latencies, up to hundreds of Gbps of throughput, and up to millions of IOPS.

Therefore, the correct answers are:

– Improve the performance by placing all the compute nodes as close to each other. Re-launch all the Amazon EC2 instances within a single Availability Zone in a cluster placement group.

– Improve the network performance of each node by using Amazon EC2 instances with an Elastic Fabric Adapter (EFA) network interface.

– Improve the storage performance by implementing Amazon FSx for Lustre instead of using Amazon EFS.

The option that says: Improve the network performance of each node by attaching multiple network interfaces to the Amazon EC2 instances. This ensures that the network bandwidth is not a bottleneck is incorrect. Although this may increase the network performance of the individual compute node, the Amazon EFS could still be a bottleneck because there are too many instances accessing the EFS shared storage simultaneously. A better solution is to use Amazon FSx for Lustre which supports multiple GB/s of throughput and hundreds of thousands of IOPS.

The option that says: Improve the performance and scalability of the HPC cluster by spreading the Amazon EC2 instances into multiple Availability Zones is incorrect. The HPC cluster relies on tight communication between the compute nodes and the storage solution. Spreading the EC2 instances into multiple Availability Zones will lower the performance of the cluster because the underlying physical servers will have to communicate with each other over long distances.

The option that says: Improve the storage performance by using Amazon EBS Throughput Optimized volumes configured on RAID 0 mode. This allows for much higher IOPS compared to Amazon EFS is incorrect. The cluster relies on shared storage across all the compute nodes. A Throughput Optimized EBS volume cannot be shared between EC2 instances. The Amazon EBS Multi-Attach feature is only applicable for Provisioned IOPS SSD volumes.

 

References:

https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/placement-groups.html

https://aws.amazon.com/hpc/efa/

https://aws.amazon.com/fsx/lustre/

https://docs.aws.amazon.com/fsx/latest/LustreGuide/what-is.html

 

Check out the Amazon FSx Cheat Sheet:

https://tutorialsdojo.com/amazon-fsx/


45. Question
Category: CSAP – Operational Excellence and Automation
An online logistics provider has adopted a multi-account AWS architecture to isolate its development and production environments. The provider runs its microservices as containers on Amazon ECS using AWS Fargate. A dedicated shared services account hosts an Amazon ECR registry, where registry policies authorize production accounts to pull container images. The provider manages application releases through AWS CodePipeline and AWS CodeDeploy using a blue/green deployment strategy integrated with Amazon CloudWatch alarms.

Following a security audit, the provider must introduce vulnerability detection into its release workflow. The provider must inspect operating system and language-specific software packages for vulnerabilities before the build process uploads container images to ECR. Vulnerability assessments must remain active after publication to account for emerging security threats. The release workflow must automatically restrict the promotion of container images with critical-severity findings to production. If a microservice’s error rate exceeds 3%, the deployment must automatically revert to the last stable application version within 10 minutes.

Which of the following should be implemented?

Configure an Amazon Inspector scan action in the build stage of CodePipeline to enforce a critical-severity threshold. Enable ECR enhanced scanning with continuous scanning in the shared services account. Configure an AWS Step Functions workflow to evaluate vulnerability findings and initiate a CodeDeploy rollback when critical-severity vulnerabilities are identified in production.
Incorporate an Amazon Inspector scan action into the build stage of CodePipeline. Configure ECR enhanced scanning to use continuous scanning in the shared services account. Configure Amazon EventBridge rules to send notifications to the security team whenever critical-severity vulnerabilities are identified in container images.
Incorporate an Amazon Inspector scan action into the build stage of CodePipeline and configure the pipeline execution to fail when critical-severity vulnerabilities are identified. Configure ECR enhanced scanning to use continuous scanning in the shared services account. Configure Amazon EventBridge rules to fail CodePipeline actions upon detecting new critical-severity findings.
Configure Amazon Inspector to scan container images using the Scan API during the AWS CodeBuild build process. Enable ECR enhanced scanning with continuous scanning in the shared services account. Configure Amazon EventBridge rules to invoke an AWS Lambda function that tags images with critical-severity findings for security remediation.
Incorrect
Amazon Inspector is a vulnerability management service that automatically discovers workloads and continually scans them for software vulnerabilities and unintended network exposure. The InspectorScan action in CodePipeline automates detecting and fixing security vulnerabilities in your open-source code. The action is a managed compute action with security scanning capabilities. You can use InspectorScan with application source code in a third-party repository, such as GitHub or Bitbucket Cloud, or with container application images. Your action will scan and report on vulnerability levels and alerts that you configure.

Amazon Inspector InspectorScan

Amazon ECR enhanced scanning integrates with Amazon Inspector to provide vulnerability scanning for your container images. Your container images are scanned for both operating systems and programming language package vulnerabilities. You can view scan findings directly in both Amazon ECR and Amazon Inspector.  With enhanced scanning, you can choose which repositories are configured for automatic, continuous scanning and which are configured for scan on push. This is done by setting scan filters.

When enhanced scanning is enabled, Amazon ECR sends an event to EventBridge when a repository’s scan frequency changes. Amazon Inspector sends events to EventBridge when an initial scan is completed and when an image scan finding is created, updated, or closed.

Hence, the correct answer is: Incorporate an Amazon Inspector scan action into the build stage of CodePipeline and configure the pipeline execution to fail when critical-severity vulnerabilities are identified. Configure ECR enhanced scanning to use continuous scanning in the shared services account. Configure Amazon EventBridge rules to fail CodePipeline actions upon detecting new critical-severity findings. It satisfies all the stated requirements. The Amazon Inspector Scan action can be integrated into CodePipeline and configured with critical vulnerability thresholds that automatically fail the pipeline when critical findings are detected, preventing vulnerable images from progressing through the release process. Additionally, Amazon ECR Enhanced Scanning with Continuous Scanning uses Amazon Inspector to continuously monitor container images for operating system and programming language package vulnerabilities after they have been published, ensuring that newly discovered vulnerabilities are detected over time. EventBridge can then react to those findings and enforce controls that prevent vulnerable images from being promoted to production.

The option that says: Incorporate an Amazon Inspector scan action into the build stage of CodePipeline. Configure ECR enhanced scanning to use continuous scanning in the shared services account. Configure Amazon EventBridge rules to send notifications to the security team whenever critical-severity vulnerabilities are identified in container images is incorrect because although it performs pre-release scanning and continuous post-publication scanning, it only generates notifications when critical vulnerabilities are found. The requirement explicitly states that the release workflow must automatically restrict the promotion of container images with critical-severity findings to production. Sending notifications alone does not enforce deployment restrictions or prevent vulnerable images from being promoted.

The option that says: Configure Amazon Inspector to scan container images using the Scan API during the AWS CodeBuild build process. Enable ECR enhanced scanning with continuous scanning in the shared services account. Configure Amazon EventBridge rules to invoke an AWS Lambda function that tags images with critical-severity findings for security remediation is incorrect because tagging images for remediation typically provides visibility into vulnerable images but does not automatically block or restrict their promotion to production. While the solution performs vulnerability assessments before and after publication, it does not implement an enforcement mechanism that prevents deployment of images containing critical-severity vulnerabilities, which is a core requirement of the scenario.

The option that says: Configure an Amazon Inspector scan action in the build stage of CodePipeline to enforce a critical-severity threshold. Enable ECR enhanced scanning with continuous scanning in the shared services account. Configure an AWS Step Functions workflow to evaluate vulnerability findings and initiate a CodeDeploy rollback when critical-severity vulnerabilities are identified in production is incorrect because the requirement is to prevent the promotion of container images that contain critical vulnerabilities, not to deploy them and then perform a rollback afterward. Additionally, the scenario already includes a blue/green deployment strategy integrated with CloudWatch alarms, which provides automated rollback capabilities when application health metrics indicate a failed deployment. Introducing a separate Step Functions workflow focused on vulnerability-driven rollbacks does not directly address the requirement to stop vulnerable images from reaching production in the first place. CodeDeploy can already work with CloudWatch alarms to stop deployments and perform automatic rollback when alarm thresholds are exceeded.

 

References:

https://docs.aws.amazon.com/codepipeline/latest/userguide/action-reference-InspectorScan.html

https://docs.aws.amazon.com/AmazonECR/latest/userguide/image-scanning-enhanced.html

https://docs.aws.amazon.com/AmazonECR/latest/userguide/image-scanning-enhanced-events.html

https://docs.aws.amazon.com/codedeploy/latest/userguide/deployments-rollback-and-redeploy.html

 

Check out this Amazon Inspector Cheat Sheet:

https://tutorialsdojo.com/amazon-inspector/


46. Question
Category: CSAP – Architecture Design and Implementation Built for the Cloud
A leading financial company runs its application in an Amazon ECS Cluster. The application processes a large stream of intraday data and stores the generated result in a DynamoDB table. To comply with the financial regulatory policy, the solutions architect was tasked to design a system that detects new entries in the DynamoDB table and then automatically run tests to verify the results using a Lambda function.

Which of the following options can satisfy the company’s requirement with minimal configuration changes?

Migrate the table to Amazon DocumentDB to take advantage of its integration with Amazon EventBridge which can invoke a Lambda function for specific database events.
Detect the new entries in the DynamoDB table using Systems Manager Automation then automatically invoke the Lambda function for processing.
Run an AWS Lambda function using Amazon SNS as a trigger each time the ECS Cluster successfully processes financial data.
Set up a DynamoDB stream to detect the new entries and automatically trigger the Lambda function.
Incorrect
Amazon DynamoDB is integrated with AWS Lambda so that you can create triggers—pieces of code that automatically respond to events in DynamoDB Streams. With triggers, you can build applications that react to data modifications in DynamoDB tables.

If you enable DynamoDB Streams on a table, you can associate the stream ARN with a Lambda function that you write. Immediately after an item in the table is modified, a new record appears in the table’s stream. AWS Lambda polls the stream and invokes your Lambda function synchronously when it detects new stream records.



You can create a Lambda function which can perform a specific action that you specify, such as sending a notification or initiating a workflow. For instance, you can set up a Lambda function to simply copy each stream record to persistent storage, such as EFS or S3, to create a permanent audit trail of write activity in your table.

Suppose you have a mobile gaming app that writes to a TutorialsDojoCourses table. Whenever the TopCourse attribute of the TutorialsDojoScores table is updated, a corresponding stream record is written to the table’s stream. This event could then trigger a Lambda function that posts a congratulatory message on a social media network. (The function would simply ignore any stream records that are not updates to TutorialsDojoCourses or that do not modify the TopCourse attribute.)

Therefore, the correct answer is: Set up a DynamoDB stream to detect the new entries and automatically trigger the Lambda function. In this way, the requirement can be met with a minimal configuration change. DynamoDB streams can be used as an event source to automatically trigger Lambda functions whenever there is a new entry.

The option that says: Run an AWS Lambda function using Amazon SNS as a trigger each time the ECS Cluster successfully processes financial data is incorrect. You don’t need to create an SNS topic just to invoke Lambda functions. You can simply enable DynamoDB streams to meet the requirement with less configuration.

The option that says: Migrate the table to Amazon DocumentDB to take advantage of its integration with Amazon EventBridge which can invoke a Lambda function for specific database events is incorrect. The question requires minimal configuration changes so migrating the database to another service is not recommended as this will require a effort and changes on the application.

The option that says: Detect the new entries in the DynamoDB table using Systems Manager Automation then automatically invoking the Lambda function for processing is incorrect. The Systems Manager Automation service is primarily used to simplify common maintenance and deployment tasks of Amazon EC2 instances and other AWS resources. It does not have the capability to detect new entries in a DynamoDB table.

 

References:

https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Streams.Lambda.html

https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Streams.html

 

Check out this Amazon DynamoDB cheat sheet:

https://tutorialsdojo.com/amazon-dynamodb/


47. Question
Category: CSAP – Cost-Optimized Architecture Design
The European Organization for Nuclear Research, also known as CERN, is a research organization that operates the largest particle accelerator in the world and generates terabytes of experimental data every day. A group of data scientists is planning to use an Elastic MapReduce cluster for their data analysis, which will only be run once. The cluster is designed to ingest 300 TB of data with a total of 200 EC2 instances and is expected to run for about 8 hours. The resulting data set must be stored temporarily until it is permanently stored in their AWS Redshift database.

Which of the following options is the best and most cost-effective solution to satisfy the above requirements?

Use On-Demand EC2 instances for both the master and core nodes and use Spot EC2 instances for the task nodes.
Use a combination of On-Demand instance and Spot instance types for both the master and core nodes. Use Spot EC2 instances for the task nodes.
Use Reserved EC2 instances for the master node; On-Demand instances for the core nodes; and use Spot EC2 instances for the task nodes.
Use Reserved EC2 instances for both the master and core nodes and use Spot EC2 instances for the task nodes.
Incorrect
In this scenario, the scientists are doing a one-time processing of their data in 8 hours. Hence, a Reserved instance is not a suitable type to use as this project is not for the long term.

Amazon EMR provides a managed Hadoop framework that makes it easy, fast, and cost-effective to process vast amounts of data using EC2 instances. When using Amazon EMR, you don’t need to worry about installing, upgrading, and maintaining Spark software (or any other tool from the Hadoop framework). You also don’t need to worry about installing and maintaining underlying hardware or operating systems. Instead, you can focus on your business applications and use Amazon EMR to remove the undifferentiated heavy lifting.

The central component of Amazon EMR is the cluster. A cluster is a collection of Amazon Elastic Compute Cloud (Amazon EC2) instances. Each instance in the cluster is called a node. Each node has a role within the cluster, referred to as the node type. Amazon EMR also installs different software components on each node type, giving each node a role in a distributed application like Apache Hadoop.

The node types in Amazon EMR are as follows:

Master node: A node that manages the cluster by running software components to coordinate the distribution of data and tasks among other nodes for processing. The master node tracks the status of tasks and monitors the health of the cluster. Every cluster has a master node, and it’s possible to create a single-node cluster with only the master node.

Core node: A node with software components that run tasks and store data in the Hadoop Distributed File System (HDFS) on your cluster. Multi-node clusters have at least one core node.

Task node: A node with software components that only runs tasks and does not store data in HDFS. Task nodes are optional.

For optimizing costs and performance in choosing the instance types:

Master node: Unless your cluster is very short-lived and the runs are cost-driven, avoid running your Master node on a Spot Instance. We suggest this because a Spot interruption on the Master node terminates the entire cluster. Alternatively to On-Demand, you can set up the Master node on a Spot Block. You do so by setting the defined duration of the node and failing over to On-Demand if the Spot Block capacity is unavailable.

Core nodes: Avoid using Spot Instances for Core nodes if the jobs on the cluster use HDFS. That prevents a situation where Spot interruptions cause data loss for data that was written to the HDFS volumes on the instances.

Task nodes: Use Spot Instances for your task nodes by selecting up to five instance types that match your hardware requirement. Amazon EMR fulfills the most suitable capacity by price and capacity availability.



Therefore, the correct answer is: Use On-Demand EC2 instances for both the master and core nodes and use Spot EC2 instances for the task nodes.

The option that says: Use a combination of On-Demand instance and Spot instance types for both the master and core nodes. Use Spot EC2 instances for the task nodes is incorrect. It is not recommended to use a Spot instance for the Master node. Also, if dealing with a large amount of data shared on the cluster, you don’t want to use spot instances for the Core nodes as it may cause data loss or interruption on your processing.

The option that says: Use Reserved EC2 instances for both the master and core nodes and use Spot EC2 instances for the task nodes is incorrect. The scenario is not a long-term project so a Reserved instance is not a suitable type to use in this case.

The option that says: Use Reserved EC2 instances for the master node; On-Demand instances for the core nodes; and use Spot EC2 instances for the task nodes is incorrect. The scenario is not a long-term project so a Reserved instance is not a suitable type to use in this case.

 

References:

https://docs.aws.amazon.com/emr/latest/ManagementGuide/emr-overview.html

https://aws.amazon.com/blogs/big-data/best-practices-for-running-apache-spark-applications-using-amazon-ec2-spot-instances-with-amazon-emr/

https://docs.aws.amazon.com/emr/latest/ManagementGuide/emr-instance-fleet.html#emr-instance-fleet-allocation-strategy

 

Check out this Amazon EMR Cheat Sheet:

https://tutorialsdojo.com/amazon-emr/


48. Question
Category: CSAP – Security, Compliance, and Governance
A company hosts an internal web portal on a fleet of Amazon EC2 instances that are organized using AWS Resource Group. The portal allows access to confidential files stored in an encrypted Amazon S3 bucket. Because the files contain sensitive information, the company does not want any files to traverse the public Internet. Bucket access should be restricted to only allow the web portal’s EC2 instances. To comply with the requirements, the Solutions Architect created an S3 VPC endpoint and associated it with the web portal’s VPC.

Which of the following actions should the Solutions Architect take to fully comply with the company requirements?

Create a VPC endpoint policy that restricts access to the specific S3 bucket on the current region. Apply an S3 bucket policy that only allows access from the VPC private subnets. Update the VPC’s Network Access Control List (NACL) to deny other EC2 instances from accessing the gateway prefix list.
Create a VPC endpoint policy that restricts access to the specific S3 bucket. Apply an S3 bucket policy that only allows access from the VPC endpoint. Update the VPC’s Network Access Control List (NACL) to deny other EC2 instances from accessing S3 using a managed prefix list.

Apply an S3 bucket policy that includes the aws:SourceIp condition to deny all access except those coming from the application EC2 instances IP addresses. Update the route table for the VPC to ensure that the VPC endpoint is associated only with the application instances subnets.
Create a VPC endpoint policy that restricts access to the specific S3 bucket. Create an IAM role that grants access to the S3 bucket and attach it to the application EC2 instances. Apply an S3 bucket policy that only allows access from the VPC endpoint and those using the IAM role.
Incorrect
When you create an interface or gateway endpoint, you can attach an endpoint policy to it that controls access to the service to which you are connecting. Endpoint policies must be written in JSON format. Not all services support endpoint policies.

private S3 access via gateway endpoint

A VPC endpoint policy is an IAM resource policy that you attach to an endpoint when you create or modify the endpoint. If you do not attach a policy when you create an endpoint, we attach a default policy for you that allows full access to the service. If a service does not support endpoint policies, the endpoint allows full access to the service. An endpoint policy does not override or replace IAM user policies or service-specific policies (such as S3 bucket policies). It is a separate policy for controlling access from the endpoint to the specified service.

You cannot attach more than one policy to an endpoint. However, you can modify the policy at any time. If you do modify a policy, it can take a few minutes for the changes to take effect.

Your endpoint policy can be like any IAM policy; however, take note of the following:

– Your policy must contain a Principal element.

– The size of an endpoint policy cannot exceed 20,480 characters.

When you create or modify an endpoint, you specify the VPC route tables that are used to access the service via the endpoint. A route is automatically added to each of the route tables with a destination that specifies the AWS prefix list ID of the service (pl-xxxxxxxx), and a target with the endpoint ID (vpce-xxxxxxxx).

The following example bucket policy blocks traffic to the bucket unless the request is from specified VPC endpoints (aws:sourceVpce):

{
  "Id": "VPCe",
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "VPCe",
      "Action": "s3:*",
      "Effect": "Deny",
      "Resource": [
        "arn:aws:s3:::DOC-EXAMPLE-BUCKET",
        "arn:aws:s3:::DOC-EXAMPLE-BUCKET/*"
      ],
      "Condition": {
        "StringNotEquals": {
          "aws:SourceVpce": [
            "vpce-1111111",
            "vpce-2222222"
          ]
        }
      },
      "Principal": "*"
    }
  ]
}
– To use this policy with the aws:sourceVpce condition, you must attach a VPC endpoint for Amazon S3. The VPC endpoint must be attached to the route table of the EC2 instance’s subnet, and in the same AWS Region as the bucket.

– To allow users to perform S3 actions on the bucket from the VPC endpoints or IP addresses, you must explicitly allow the user-level permissions. You can explicitly allow user-level permissions on either an AWS Identity and Access Management (IAM) policy or another statement in the bucket policy.

Therefore, the correct answer is: Create a VPC endpoint policy that restricts access to the specific S3 bucket. Create an IAM role that grants access to the S3 bucket and attach it to the application EC2 instances. Apply an S3 bucket policy that only allows access from the VPC endpoint and those using the IAM role. This ensures that traffic to the S3 bucket are all coming from the VPC endpoint and that the application EC2 instances are the only ones allowed to access it.

The option that says: Create a VPC endpoint policy that restricts access to the specific S3 bucket. Apply an S3 bucket policy that only allows access from the VPC endpoint. Update the VPC’s Network Access Control List (NACL) to deny other EC2 instances from accessing S3 using a managed prefix list is incorrect because network ACLs cannot reference managed prefix lists in their rules. Although the endpoint and bucket policies can restrict access to the S3 bucket, NACLs primarily control traffic at the subnet level and cannot enforce access restrictions for specific EC2 instances.

The option that says: Apply an S3 bucket policy that includes the aws:SourceIp condition to deny all access except those coming from the application EC2 instances IP addresses. Update the route table for the VPC to ensure that the VPC endpoint is associated only with the application instances subnets is incorrect. The aws:SourceIp is used for specifying external IP addresses (from the public Internet or from within the VPC). You cannot use the aws:SourceIp condition in your bucket policies for Amazon S3 requests coming from a VPC endpoint. When you associate a VPC endpoint to your VPC, the route tables are automatically updated to include the AWS prefix list ID.

The option that says: Create a VPC endpoint policy that restricts access to the specific S3 bucket on the current region. Apply an S3 bucket policy that only allows access from the VPC private subnets. Update the VPC’s Network Access Control List (NACL) to deny other EC2 instances from accessing the gateway prefix list is incorrect. You cannot input subnet IDs as restrictions on the bucket policies. You should use VPC endpoint or source IPs instead.

 

References:

https://docs.aws.amazon.com/vpc/latest/userguide/vpce-gateway.html

https://docs.aws.amazon.com/vpc/latest/userguide/vpc-endpoints-access.html#vpc-endpoint-policies

https://aws.amazon.com/premiumsupport/knowledge-center/block-s3-traffic-vpc-ip/

 

Check out these Amazon VPC and Amazon S3 Cheat Sheets:

https://tutorialsdojo.com/amazon-vpc/

https://tutorialsdojo.com/amazon-s3/


49. Question
Category: CSAP – Security, Compliance, and Governance
A company is running a serverless backend API service on AWS. It has several AWS Lambda functions written in Python and an Amazon API Gateway that is configured to invoke the functions. The company wants to secure the API endpoint by ensuring that only authorized IAM users or roles can access the Amazon API Gateway endpoint. The Solutions Architect was also tasked to provide the ability to inspect each request end-to-end to check the latency of the request and to generate service maps.

Which of the following implementation will fulfill the above company requirements?


Ensure that the API Gateway resource is secured by only returning the company’s domain in Access-Control-Allow-Origin headers and enabling Cross-origin resource sharing (CORS). Create the IAM users or roles that have the execute-api:Invoke permission to the ARN of the API resource. Trace and analyze each user request on API Gateway using Amazon CloudWatch Logs.

Configure authorization to use AWS_IAM for the API Gateway method. Create the IAM users or roles that have the execute-api:Invoke permission to the ARN of the API resource. Enable request signing with AWS Signature for every call to the API endpoint. Trace and analyze each user request on API Gateway by using AWS X-Ray.
Generate a new client certificate on Amazon API Gateway. Distribute this certificate to all AWS users or roles that require access to the API endpoint. Ensure that each user will pass the client certification for every request made to the API endpoint. Trace and analyze each user request on API Gateway using Amazon CloudWatch Logs.
Write a separate AWS Lambda function that will act as a custom authorizer. For every call to the API gateway, require the client to pass the access key and secret key. Use the Lambda function to validate the key/secret pair against a valid IAM user. Trace and analyze each user request on API Gateway by using AWS X-Ray.
Incorrect
API Gateway supports multiple mechanisms for controlling and managing access to your API.

You can use the following mechanisms for authentication and authorization:

Resource policies let you create resource-based policies to allow or deny access to your APIs and methods from specified source IP addresses or VPC endpoints.
Standard AWS IAM roles and policies offer flexible and robust access controls that can be applied to an entire API or individual methods. IAM roles and policies can be used for controlling who can create and manage your APIs, as well as who can invoke them.
IAM tags can be used together with IAM policies to control access.
Endpoint policies for interface VPC endpoints allow you to attach IAM resource policies to interface VPC endpoints to improve the security of your private APIs.
Lambda authorizers are Lambda functions that control access to REST API methods using bearer token authentication—as well as information described by headers, paths, query strings, stage variables, or context variables request parameters. Lambda authorizers are used to control who can invoke REST API methods.
Amazon Cognito user pools let you create customizable authentication and authorization solutions for your REST APIs. Amazon Cognito user pools are used to control who can invoke REST API methods.


You can enable IAM authentication for an API method in the API Gateway console. Then, you can use IAM policies and resource policies to designate permissions for your API’s users. Here are the general steps to implement this:

In the API Gateway console, enable IAM authentication for your API method by going to Settings > Authorization, and choosing AWS_IAM.
Deploy the API to ensure the changes are applied.
Grant API authorization to a group of IAM users by creating an IAM policy document with the required permissions.
For the IAM policy, ensure that it allows the execute-api:Invoke action and the resource is set to the ARN of the API gateway method.
Attach this policy to the required IAM users or IAM roles.
AWS X-Ray helps developers analyze and debug production, distributed applications, such as those built using a microservices architecture. AWS X-Ray provides an end-to-end view of requests as they travel through your application, and shows a map of your application’s underlying components. You can use X-Ray to analyze both applications in development and in production, from simple three-tier applications to complex microservices applications consisting of thousands of services.

Therefore, the correct answer is: Configure authorization to use AWS_IAM for the API Gateway method. Create the IAM users or roles that have the execute-api:Invoke permission to the ARN of the API resource. Enable request signing with AWS Signature for every call to the API endpoint. Trace and analyze each user request on API Gateway by using AWS X-Ray.

The option that says: Ensure that the API Gateway resource is secured by only returning the company’s domain in Access-Control-Allow-Origin headers and enabling Cross-origin resource sharing (CORS). Create the IAM users or roles that have the execute-api:Invoke permission to the ARN of the API resource. Trace and analyze each user request on API Gateway using Amazon CloudWatch Logs is incorrect because CORS does not provide any IAM authentication capability. Although API Gateway can send execution logs to CloudWatch Logs, you can only view the logs with it for monitoring purposes. It does not provide end-to-end tracing or inspection for the request.

The option that says: Write a separate AWS Lambda function that will act as a custom authorizer. For every call to the API gateway, require the client to pass the access key and secret key. Use the Lambda function to validate the key/secret pair against a valid IAM user. Trace and analyze each user request on API Gateway by using AWS X-Ray is incorrect. Creating a custom Lambda authorizer will require more work compared to just using the AWS_IAM authorizer. Sending AWS access and secret key as part of each HTTPS call is not recommended from a security standpoint since these are sensitive security credentials.

The option that says: Generate a new client certificate on Amazon API Gateway. Distribute this certificate to all AWS users or roles that require access to the API endpoint. Ensure that each user will pass the client certification for every request made to the API endpoint. Trace and analyze each user request on API Gateway using Amazon CloudWatch Logs is incorrect. Using client certificates for authentication does not provide any IAM authentication capability and although API Gateway can send execution logs to CloudWatch Logs, the logs do not provide end-to-end tracing or inspection for request.

 

References:

https://docs.aws.amazon.com/apigateway/latest/developerguide/api-gateway-iam-policy-examples-for-api-execution.html

https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-control-access-to-api.html

https://aws.amazon.com/premiumsupport/knowledge-center/iam-authentication-api-gateway/

 

Check out the AWS X-Ray and Amazon API Gateway Cheat Sheets:

https://tutorialsdojo.com/amazon-api-gateway/

https://tutorialsdojo.com/aws-x-ray/


50. Question
Category: CSAP – Security, Compliance, and Governance
A multinational manufacturing company has multiple AWS accounts in multiple AWS regions across North America, Europe, and Asia. The solutions architect has been tasked to set up AWS Organizations to centrally manage policies and have full administrative control across the multiple AWS accounts owned by the company.

Which of the following options is the recommended implementation to achieve this requirement with the LEAST effort?

Use AWS Control Tower from the master account and enroll all the member AWS accounts of the company. AWS Control Tower will automatically provision the needed IAM permissions to have full administrative control across all member accounts.

Set up AWS Organizations by sending an invitation to all member accounts of the company from the master account of your organization. Create an OrganizationAccountAccessRole IAM role in the member account and grant permission to the master account to assume the role.
Set up AWS Organizations by establishing cross-account access from the master account to all member AWS accounts of the company. The master account will automatically have full administrative control across all member accounts.

Set up AWS Organizations by sending an invitation to the master account of your organization from each of the member accounts of the company. Create an OrganizationAccountAccessRole IAM role in the member account and grant permission to the master account to assume the role.
Incorrect
After you create an Organization and verify that you own the email address associated with the master account, you can invite existing AWS accounts to join your organization. When you invite an account, AWS Organizations sends an invitation to the account owner, who decides whether to accept or decline the invitation. You can use the AWS Organizations console to initiate and manage invitations that you send to other accounts. You can send an invitation to another account only from the master account of your organization.

If you are the administrator of an AWS account, you also can accept or decline an invitation from an organization. If you accept, your account becomes a member of that organization. Your account can join only one organization, so if you receive multiple invitations to join, you can accept only one.

AWS Organizations

When an invited account joins your organization, you do not automatically have full administrator control over the account, unlike created accounts. If you want the master account to have full administrative control over an invited member account, you must create the  OrganizationAccountAccessRole IAM role in the member account and grant permission to the master account to assume the role.

Therefore, the correct answer is: Set up AWS Organizations by sending an invitation to all member accounts of the company from the master account of your organization. Create an OrganizationAccountAccessRole IAM role in the member account and grant permission to the master account to assume the role.

The option that says: Set up AWS Organizations by establishing cross-account access from the master account to all member AWS accounts of the company. The master account will automatically have full administrative control across all member accounts is incorrect. Cross-account access is primarily used for scenarios where you need to grant your IAM users permission to switch to roles within your AWS account or to roles defined in other AWS accounts that you own.

The option that says: Set up AWS Organizations by sending an invitation to the master account of your organization from each of the member accounts of the company. Create an OrganizationAccountAccessRole IAM role in the member account and grant permission to the master account to assume the role is incorrect. It entails a lot of effort to send an individual invitation to the master account from each of the member accounts of the company. It’s stated in the scenario that you should achieve this requirement with the LEAST effort, and you can do this by sending an invitation to all member accounts of the company from the master account of your organization.

The option that says: Use AWS Control Tower from the master account and enroll all the member AWS accounts of the company. AWS Control Tower will automatically provision the needed IAM permissions to have full administrative control across all member accounts is incorrect. AWS Control Tower can be typically used to set up and manage multiple AWS accounts. However, it will not automatically provision IAM permissions for all member accounts.

 

References:

https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_accounts_invites.html

https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_accounts.html

https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_accounts_create.html

 

Check out this AWS Organizations Cheat Sheet:

https://tutorialsdojo.com/aws-organizations/


51. Question
Category: CSAP – Security, Compliance, and Governance
A company wants to improve the security of its cloud resources by ensuring that all running EC2 instances were launched from pre-approved AMIs only, which are set by the Security team. Their Development team has an agile CI/CD process which should not be stalled by the new automated solution that they’ll implement. Any new application release must be deployed first before the solution could analyze if it is using a pre-approved AMI or not.

Which of the following options enforces the required controls with the LEAST impact on the development process? (Select TWO.)

Set up the required policies, roles, and permissions to a centralized IT Operations team, which will manually process the security approval steps to ensure that EC2 instances are only launched from pre-approved AMIs.
Set up AWS Config rules to determine any launches of EC2 instances based on non-approved AMIs and then trigger an AWS Lambda function to automatically terminate the instance. Afterward, publish a message to an SNS topic to inform the Security team about the occurrence.
Set up IAM policies to restrict the ability of users to launch EC2 instances based on a specific set of pre-approved AMIs which were tagged by the Security team.
Set up a scheduled Lambda function to search through the list of running EC2 instances within your VPC and determine if any of these are based on unauthorized AMIs. Afterward, publish a new message to an SNS topic to inform the Security team that this occurred and then terminate the EC2 instance.
Set up Amazon Inspector to do regular scans using a custom assessment template to determine if the EC2 instance is based upon a pre-approved AMI. Terminate the instances and inform the Security team by email about the security breach.
Incorrect
When you run your applications on AWS, you usually use AWS resources, which you must create and manage collectively. As the demand for your application keeps growing, so does your need to keep track of your AWS resources. AWS Config is designed to help you oversee your application resources.



AWS Config provides a detailed view of the configuration of AWS resources in your AWS account. This includes how the resources are related to one another and how they were configured in the past so that you can see how the configurations and relationships change over time. With AWS Config, you can do the following:

 – Evaluate your AWS resource configurations for desired settings.

– Get a snapshot of the current configurations of the supported resources that are associated with your AWS account.

– Retrieve configurations of one or more resources that exist in your account.

– Retrieve historical configurations of one or more resources.

– Receive a notification whenever a resource is created, modified, or deleted.

– View relationships between resources. For example, you might want to find all resources that use a particular security group.

AWS Config provides AWS managed rules, which are predefined, customizable rules that AWS Config uses to evaluate whether your AWS resources comply with common best practices. In this scenario, you can use the approved-amis-by-id AWS manage rule which checks whether running instances are using specified AMIs. You can also use a Lambda function which is scheduled to run regularly to scan all of the running EC2 instances in your VPC and check if there is an instance that was launched using an unauthorized AMI. Hence, the following options are the correct answers:

– Set up AWS Config rules to determine any launches of EC2 instances based on non-approved AMIs and then trigger an AWS Lambda function to automatically terminate the instance. Afterward, publish a message to an SNS topic to inform the Security team about the occurrence.

– Set up a scheduled Lambda function to search through the list of running EC2 instances within your VPC and determine if any of these are based on unauthorized AMIs. Afterward, publish a new message to an SNS topic to inform the Security team that this occurred and then terminate the EC2 instance.

The option that says: Set up the required policies, roles, and permissions to a centralized IT Operations team, which will manually process the security approval steps to ensure that EC2 instances are only launched from pre-approved AMIs is incorrect because having manual information security approval will impact the development process. A better solution is to implement an automated process using AWS Config and a scheduled AWS Lambda function.

The option that says: Set up IAM policies to restrict the ability of users to launch EC2 instances based on a specific set of pre-approved AMIs which were tagged by the Security team is incorrect because setting up an IAM Policy will totally restrict the development team from launching EC2 instances with unapproved AMIs which could impact their CI/CD process. The scenario clearly says that the solution should not have any interruption in the company’s development process.

The option that says: Set up Amazon Inspector to do regular scans using a custom assessment template to determine if the EC2 instance is based upon a pre-approved AMI. Terminate the instances and inform the Security team by email about the security breach is incorrect because the Amazon Inspector service is just an automated security assessment service that helps improve the security and compliance of applications deployed on AWS. It does not have the capability to detect EC2 instances that are using unapproved AMIs, unlike AWS Config.

 

References:

https://docs.aws.amazon.com/config/latest/developerguide/approved-amis-by-id.html

https://docs.aws.amazon.com/config/latest/developerguide/evaluate-config_use-managed-rules.html

 

Check out this AWS Config Cheat Sheet:

https://tutorialsdojo.com/aws-config/


52. Question
Category: CSAP – Architecture Design and Implementation Built for the Cloud
A company has multiple database servers hosted on extra-large Reserved Amazon EC2 instances which are all deployed to a private subnet. A single NAT instance is in place to allow the servers to fetch data from the Internet. The solutions architect noticed that whenever there is a new database patch update, the processing takes a lot of time which results in request time-outs. As a workaround, the developers just manually re-run the database patch update on the servers that failed to complete the process the first time.

What could be the possible root cause of the issue and what steps should the solutions architect implement to solve it?

The timeout behavior of a NAT instance is that, when there is a connection time out, it sends a FIN packet to resources behind the NAT instance to close the connection. It does not attempt to continue the connection which is why some database updates are failing. For better performance, use a NAT Gateway instead.
The database servers are not in a Placement Group, which means that the inter-instance communications are not optimal. This is causing the timeout issue. Place all the database servers on either a Spread or a Cluster type Placement group to fix the problem.
There is no Virtual Private Gateway attached to the VPC that links up to the Customer Gateway of the database provider. Simply add the missing gateway and the issue will be resolved
There is no Internet Gateway (IGW) attached to the VPC. Simply add an IGW and the issue will be resolved.
Incorrect
A NAT gateway is a Network Address Translation (NAT) service. You can use a NAT gateway so that instances in a private subnet can connect to services outside your VPC but external services cannot initiate a connection with those instances.

The NAT gateway replaces the source IPv4 address of the instances with the private IP address of the NAT gateway. When sending response traffic to the instances, the NAT device translates the addresses back to the original source IPv4 addresses.

When you create a NAT gateway, you specify one of the following connectivity types:

Public – (Default) Instances in private subnets can connect to the internet through a public NAT gateway, but cannot receive unsolicited inbound connections from the internet. You create a public NAT gateway in a public subnet and must associate an elastic IP address with the NAT gateway at creation. You route traffic from the NAT gateway to the internet gateway for the VPC. Alternatively, you can use a public NAT gateway to connect to other VPCs or your on-premises network. In this case, you route traffic from the NAT gateway through a transit gateway or a virtual private gateway.

Private – Instances in private subnets can connect to other VPCs or your on-premises network through a private NAT gateway. You can route traffic from the NAT gateway through a transit gateway or a virtual private gateway. You cannot associate an elastic IP address with a private NAT gateway. You can attach an internet gateway to a VPC with a private NAT gateway, but if you route traffic from the private NAT gateway to the internet gateway, the internet gateway drops the traffic.

Take note of the following difference between a NAT Instance and a NAT Gateway when handling a timeout:

NAT Instance – When there is a connection time out, a NAT instance sends a FIN packet to resources behind the NAT instance to close the connection.

NAT Gateway – When there is a connection time out, a NAT gateway returns an RST packet to any resources behind the NAT gateway that attempt to continue the connection (it does not send a FIN packet).



Therefore, the correct answer is: The timeout behavior of a NAT instance is that, when there is a connection time out, it sends a FIN packet to resources behind the NAT instance to close the connection. It does not attempt to continue the connection which is why some database updates are failing. For better performance, use a NAT Gateway instead.

The option that says: There is no Internet Gateway (IGW) attached to the VPC. Simply add an IGW and the issue will be resolved is incorrect. If there is no Internet Gateway attached to the VPC, any communication to the outside internet will fail, which is not the case here.

The option that says: There is no Virtual Private Gateway attached to the VPC that links up to the Customer Gateway of the database provider. Simply add the missing gateway and the issue will be resolved is incorrect. A Virtual Private Gateway is used for VPN connections. This will not resolve the issue for this scenario.

The option that says: The database servers are not in a Placement Group, which means that the inter-instance communications are not optimal. This is causing the timeout issue. Place all the database servers on either a Spread or a Cluster type Placement group to fix the problem is incorrect. Placement groups are just allocation of servers to be as close together as possible. This does not improve the performance of the NAT instance.

References:

https://docs.aws.amazon.com/vpc/latest/userguide/vpc-nat-comparison.html

https://docs.aws.amazon.com/vpc/latest/userguide/vpc-nat-gateway.html

 

Check out this Amazon VPC Cheat Sheet:

https://tutorialsdojo.com/amazon-vpc/

 

Tutorials Dojo’s AWS Certified Solutions Architect Professional Exam Study Guide:

https://tutorialsdojo.com/aws-certified-solutions-architect-professional/


53. Question
Category: CSAP – Architecture Design and Implementation Built for the Cloud
A company has a CRM application that uses a MySQL database hosted in Amazon RDS and a central data warehouse running on Amazon Redshift with row-level security enabled. A daily batch analytics process reads data from RDS, causing database utilization to spike and the CRM application to become unresponsive.

The top management dashboard must also be updated with new data immediately after the batch analytics process completes. However, the dashboard runs on an on-premises system that cannot be modified directly. The only way to update the dashboard is to send an email containing the new data via SMTP, which the system then parses and processes.

How should the solutions architect optimize the architecture to resolve the performance issues and automate the process as much as possible?

Add read replicas for the RDS database to speed up batch analytics and use Amazon SNS with exponential backoff for failed message deliveries to notify the on-premises system to update the dashboard.
Add read replicas for the RDS database to speed up batch analytics and use Amazon SQS to notify the on-premises system to update the dashboard.
Consider using Redshift instead of RDS as the database for the CRM application. Use Amazon SQS to notify the on-premises system to update the dashboard.
Consider using Redshift as the main OLTP transactional database instead of RDS for the batch analytics and use Redshift Spectrum to run SQL queries directly against Exabytes of structured or unstructured data in Amazon S3 without the need for unnecessary data movement. Utilize Amazon SNS to notify the on-premises system to update the dashboard.
Incorrect
Read replicas in Amazon RDS improve database performance by offloading read-intensive workloads from the primary DB instance. They use asynchronous replication to maintain copies of the source database, allowing applications to distribute read queries across multiple instances and increase aggregate read throughput. This is particularly beneficial for workloads such as reporting, data analysis, and batch processing that require frequent database reads without affecting the performance of transactional applications.

To automate notifications, Amazon Simple Notification Service (Amazon SNS) provides a fully managed publish/subscribe messaging service that delivers messages to subscribed endpoints, including email addresses. For email delivery through SMTP, Amazon SNS automatically retries eligible delivery failures using exponential backoff, progressively increasing the delay between retry attempts. This helps improve message delivery reliability without requiring custom retry logic.

RDS read replica promote to standalone

In this scenario, configuring Amazon RDS Read Replicas allows the daily batch analytics process to retrieve data from a replica rather than the primary MySQL database, reducing resource contention and maintaining the responsiveness of the CRM application. Once the batch process finishes, the application can publish a notification containing the updated data to an Amazon SNS topic with a confirmed email subscription for the on-premises dashboard. This automates the delivery of updated information while allowing Amazon SNS to handle eligible delivery retries.

Therefore, the correct answer is: Add read replicas for the RDS database to speed up batch analytics and use Amazon SNS with exponential backoff for failed message deliveries to notify the on-premises system to update the dashboard.

The option that says: Consider using Redshift as the main OLTP transactional database instead of RDS for the batch analytics and use Redshift Spectrum to run SQL queries directly against Exabytes of structured or unstructured data in Amazon S3 without the need for unnecessary data movement. Utilize Amazon SNS to notify the on-premises system to update the dashboard is incorrect because Redshift is primarily used for OLAP scenarios whereas RDS is used for OLTP scenarios. Hence, replacing RDS with Redshift is not a valid solution. Although using Redshift Spectrum to run SQL queries is valid, it is still incorrect to replace RDS with Redshift as your main OLTP database.

The option that says: Consider using Redshift instead of RDS as the database for the CRM application. Use Amazon SQS to notify the on-premises system to update the dashboard is incorrect because Redshift is primarily designed for online analytical processing (OLAP) and large-scale data warehousing rather than transactional workloads. Replacing RDS with Redshift would not be appropriate for the CRM application’s OLTP requirements.

The option that says: Adding read replicas for the RDS database to speed up batch analytics and using Amazon SQS to notify the on-premises system to update the dashboard is incorrect because although read replicas can improve database performance, Amazon SQS is typically used for asynchronous message queuing rather than direct email notifications. It requires a consumer to poll and process messages and does not natively deliver emails through SMTP.

 

References:

https://aws.amazon.com/rds/details/read-replicas/

https://aws.amazon.com/big-data/datalakes-and-analytics/

https://docs.aws.amazon.com/sns/latest/dg/sns-message-delivery-retries.html

 

Check out these Amazon RDS and Amazon SNS Cheat Sheets:

https://tutorialsdojo.com/amazon-relational-database-service-amazon-rds/

https://tutorialsdojo.com/amazon-sns/


54. Question
Category: CSAP – Architecture Design and Implementation Built for the Cloud
A business news portal is visited by thousands of readers each day to check on the latest hot topics in the world of business and technology. The news portal runs on a fleet of Spot Amazon EC2 instances behind an Application Load Balancer (ALB). Readers can also submit comments in every article. Currently, the system’s database is running on an on-premises data center, and the CTO is concerned that the content delivery time is not meeting company objectives. The portal’s page load time is of utmost importance for the company to maintain its daily visitors.

Which of the following options would allow the solutions architect to quickly and cost-effectively modify the current infrastructure to reduce latency for customers?

Add an in-memory datastore using Amazon ElastiCache for Redis to reduce the burden on the database. Enable Redis replication to scale database reads and to have highly available clusters.
Migrate your database on-premises to Amazon Aurora using the AWS Database Migration Service (AWS DMS) and AWS Schema Conversion Tool (SCT). Create Aurora Replicas across Availability Zones and reconfigure the web servers to query from the Aurora database instead.
Create an Amazon CloudFront web distribution to speed up the delivery of data to their readers around the globe. Migrate the entire portal to an Amazon S3 bucket and then enable static web hosting. Set the S3 bucket as the origin of your CloudFront distribution.
Replace the on-premises database of the news portal with a fast, scalable full-text search engine using Amazon OpenSearch Service by setting up an ELK stack (Elasticsearch, Logstash, and Kibana). Use an Amazon CloudFront web distribution to speed up the delivery of data to your users across the globe.
Incorrect
The success of the website and business is significantly affected by the speed at which you deliver content. Even the most optimized database query or remote API call is going to be noticeably slower than retrieving a flat key from an in-memory cache.

The primary purpose of an in-memory key-value store is to provide ultrafast (submillisecond latency) and inexpensive access to copies of data. Most data stores have areas of data that are frequently accessed but seldom updated. Additionally, querying a database is always slower and more expensive than locating a key in a key-value pair cache. By caching such query results, you pay the price of the query once and then are able to quickly retrieve the data multiple times without having to re-execute the query.

in-memory key-value store

With the cache inside the VPC along with the web servers and application servers, the application doesn’t have to constantly go from AWS to the local data center. This change makes the physical distance between servers irrelevant. The new architecture should greatly improve the customer experience.

Amazon ElastiCache

Therefore, the correct answer is: Add an in-memory datastore using Amazon ElastiCache for Redis to reduce the burden on the database. Enable Redis replication to scale database reads and to have highly available clusters. The main issue in this problem involves latency to the backend database. This solution dramatically reduces data retrieval latency. It also scales request volume considerably, because Amazon ElastiCache can deliver extremely high request rates, measured at over 20 million per second.

The option that says: Migrate your database on-premises to Amazon Aurora using the AWS Database Migration Service (AWS DMS) and AWS Schema Conversion Tool (SCT). Create Aurora Replicas across Availability Zones and reconfigure the web servers to query from the Aurora database instead is incorrect. There is no guarantee that the database engine currently being used by the news portal is supported by Amazon Aurora. It is also important to take note that the question asks for a quick and cost-effective solution. Migrating the database may typically take a long amount of time, and the number of requests being sent each day can rack up costs.

The option that says: Replace the on-premises database of the news portal with a fast, scalable full-text search engine using Amazon OpenSearch Service by setting up an ELK stack (Elasticsearch, Logstash, and Kibana). Use an Amazon CloudFront web distribution to speed up the delivery of data to your users across the globe is incorrect. OpenSearch is primarily used for log analytics, full-text search, security intelligence, business analytics, and operational intelligence use cases but not as a full-fledged database. A search engine could possibly be beneficial to the news portal as an additional layer but not as its sole data source. This solution might provide some advantages when they are both integrated together.

The option that says: Create an Amazon CloudFront web distribution to speed up the delivery of data to their readers around the globe. Migrate the entire portal to an Amazon S3 bucket and then enable static web hosting. Set the S3 bucket as the origin of your CloudFront distribution is incorrect. It is stated in the scenario that the readers can also submit their comments in every article, which means that the news portal is a dynamic website and not static. Hence, using S3 is not suitable for this scenario which is why this option is incorrect, even though it mentions the use of CloudFront web distribution.

 

References:

https://docs.aws.amazon.com/AmazonElastiCache/latest/mem-ug/elasticache-use-cases.html

https://docs.aws.amazon.com/AmazonElastiCache/latest/red-ug/Replication.Redis-RedisCluster.html

 

Check out this Amazon ElastiCache Cheat Sheet:

https://tutorialsdojo.com/amazon-elasticache/


55. Question
Category: CSAP – Security, Compliance, and Governance
A financial company is building a new online document portal system that allows its employees and developers to upload yearly and bi-annual corporate earnings report files to a private Amazon S3 bucket in which other confidential corporate files will also be stored. A Solutions Architect was instructed to create the private S3 bucket as well as the IAM users for the application developers to begin development. The required policies in IAM were assigned to the developers, granting read and write access to the S3 bucket. After a few weeks, the new online portal was completed and hosted on a fleet of Amazon EC2 Spot instances.

One of the application developers created a pre-signed URL that points to the correct S3 bucket, and after a few tests, the developer successfully uploaded the files from a laptop using the generated URL. The developer then made the necessary code change to the online portal to generate the pre-signed URL to upload the files to S3. However, after a few days, the development team complained that uploading files using the online portal was no longer possible.

Which of the following options are valid reasons for this behavior? (Select TWO.)


The required AWS credentials in the ~/.aws/credentials configuration file located on the EC2 instances of the online portal were misconfigured
The application developers do not have access to either read or upload objects to the S3 bucket.
The ACL of the S3 bucket blocks the online portal and prevents the developers from uploading any files.
There was a recent change in the S3 bucket that allows object versioning which invalidates all presigned URLs.
The expiration date of the pre-signed URL is incorrectly set to expire too quickly and thus, may have already expired when they used it.
Incorrect
In this scenario, the main issue is that the online portal cannot upload files to the S3 bucket, but the application developers can successfully upload files on their laptops. Take note that in this scenario, the online portal is deployed to a group of EC2 instances, and it was not mentioned that you attached an IAM Role to these instances, nor added security credentials in the ~/.aws/credentials configuration file.

With all of this data in mind, we can deduce that the online portal is generating pre-signed URLs that are set to have an overly tight expiration date, which causes the issue. In addition, there might be no security credentials added in the EC2 instances that host the online portal, considering that it is not mentioned in the scenario. Remember that this is required to properly generate the pre-signed URLs.

AWS CLI Credentials

When deploying applications on EC2 instances that interact with AWS services such as Amazon S3, the recommended approach is to attach an IAM Role to the EC2 instances via an instance profile rather than storing long-lived IAM credentials in the ~/.aws/credentials configuration file.

An instance profile allows EC2 instances to automatically receive temporary, rotating credentials through the EC2 Instance Metadata Service (IMDS), removing the need to manually manage or rotate static access keys. This is particularly important when using Spot EC2 instances, which can be interrupted and replaced at any time, making static credential files both a security risk and an operational burden.

While the absence or misconfiguration of credentials in the ~/.aws/credentials.The file is a valid root cause of the failure in this scenario; the proper remediation is to assign the appropriate IAM Role to the EC2 instances so that the online portal can securely and reliably generate pre-signed URLs on behalf of the application.

Therefore, the correct answers are:

– The expiration date of the pre-signed URL is incorrectly set to expire too quickly and thus, may have already expired when they used it.

– The required AWS credentials in the ~/.aws/credentials configuration file located on the EC2 instances of the online portal were misconfigured.

The option that says: There was a recent change in the S3 bucket that allows object versioning which invalidates all presigned URLs is incorrect. Enabling object versioning in S3 will simply not hinder uploads that are done via a pre-signed URL.

The options that says: The application developers do not have access to either read or upload objects to the S3 bucket is incorrect. You have already assigned the required IAM policies to the developers’ IAM users that grant them read and write access to the S3 bucket.

The option that says: The ACL of the S3 bucket blocks the online portal and prevents the developers from uploading any files is incorrect because this is primarily not an issue; one developer has already successfully uploaded a file to the S3 bucket, which confirms that the bucket ACL is not the root cause of the problem.

 

References:

https://docs.aws.amazon.com/AmazonS3/latest/dev/PresignedUrlUploadObject.html

https://docs.aws.amazon.com/sdk-for-go/v1/developer-guide/s3-example-presigned-urls.html

 

Check out this Amazon S3 Cheat Sheet:

https://tutorialsdojo.com/amazon-s3/


56. Question
Category: CSAP – Resilience, Migration, and Business Continuity
A company plans to migrate its on-premises workload to the AWS cloud. The solutions architect has been tasked to perform a Total Cost of Ownership (TCO) analysis and prepare a cost-optimized migration plan for the systems hosted in your on-premises network to AWS. It is required to collect detail about configuration, usage, and behavioral data from the on-premises servers to help better understand the current workloads before doing the migration.

Which of the following option is the recommended solution that should be implemented to meet the company requirements?

Use the AWS SAM service to move your data to AWS which will also help you perform the TCO analysis.
Use the AWS Migration Hub service to collect data from each server in your on-premises data center and perform the TCO analysis.
Use the AWS Application Discovery Service to gather data about your on-premises data center and perform the TCO analysis.
Use the AWS Application Migration Service (MGN) to migrate VM servers to AWS and collect the data required to complete your TCO analysis.
Incorrect
AWS Application Discovery Service helps enterprise customers plan migration projects by gathering information about their on-premises data centers.

Planning data center migrations can involve thousands of workloads that are often deeply interdependent. Server utilization data and dependency mapping are important early first steps in the migration process. AWS Application Discovery Service collects and presents configuration, usage, and behavior data from your servers to help you better understand your workloads.



The collected data is retained in encrypted format in an AWS Application Discovery Service data store. You can export this data as a CSV file and use it to estimate the Total Cost of Ownership (TCO) of running on AWS and to plan your migration to AWS. In addition, this data is also available in AWS Migration Hub, where you can migrate the discovered servers and track their progress as they get migrated to AWS.

Therefore, the correct answer is: Use the AWS Application Discovery Service to gather data about your on-premises data center and perform the TCO analysis.

The option that says: Use the AWS SAM service to move your data to AWS which will also help you perform the TCO analysis is incorrect. The AWS Serverless Application Model (AWS SAM) service is just an open-source framework that you can use to build serverless applications on AWS. It is not a suitable migration service to be used for your on-premises systems.

The option that says: Use the AWS Migration Hub service to collect data from each server in your on-premises data center and performing the TCO analysis is incorrect. AWS Migration Hub simply provides a single location to track the progress of application migrations across multiple AWS and partner solutions. Using Migration Hub just allows you to choose the AWS and partner migration tools that best fits your needs while providing visibility into the status of migrations across your portfolio of applications. Although AWS Application Discovery Service can be integrated with AWS Migration Hub, this service alone is not enough to meet the requirement in this scenario.

The option that says: Use the AWS Application Migration Service (MGN) to migrate VM servers to AWS and collect the data required to complete your TCO analysis is incorrect. Although AWS Application Migration Service is a migration tool, it is used to replicate or mirror your on-premises VMs to the AWS cloud. It does not provide a helpful dashboard on applications running on each VM, unlike AWS Application Discovery Service.

 

References:

https://aws.amazon.com/application-discovery/

https://aws.amazon.com/server-migration-service/?nc=sn&loc=1

https://aws.amazon.com/cloud-migration/

 

Check out this AWS Application Migration (MGN) Service Cheat Sheet:

https://tutorialsdojo.com/aws-application-migration-service/


57. Question
Category: CSAP – Security, Compliance, and Governance
A cryptocurrency startup owns multiple AWS accounts which are all linked under AWS Organizations. Due to the financial nature of the business, the DevOps lead has been instructed by the CTO to prepare for IT auditing activities to meet industry compliance requirements.

Which of the following provides the most durable and secure logging solution that can be used to track changes made to all of the company’s AWS resources globally?

1. Launch a new CloudTrail trail using the AWS console with one new S3 bucket to store the logs and with the “Enable for all accounts in my organization” checkbox enabled.
2. Enable MFA Delete and Log Encryption on the S3 bucket.
1. Launch three new CloudTrail trails using three new S3 buckets to store the logs for the AWS Management console, for AWS SDKs, and for the AWS CLI.
2. Enable MFA Delete and Log Encryption on the S3 bucket.
1. Launch a new CloudTrail with one new S3 bucket to store the logs.
2. Configure SNS to send log file delivery notifications to your management system.
3. Enable MFA Delete and Log Encryption on the S3 bucket.
1. Launch a new CloudTrail trail using the AWS console with an existing S3 bucket to store the logs and with the “Apply trail to all regions” checkbox
2. Enable MFA Delete on the S3 bucket.
Incorrect
AWS CloudTrail is an AWS service that helps you enable governance, compliance, and operational and risk auditing of your AWS account. Actions taken by a user, role, or an AWS service are recorded as events in CloudTrail. Events include actions taken in the AWS Management Console, AWS Command Line Interface, and AWS SDKs and APIs.



CloudTrail is enabled on your AWS account when you create it. When activity occurs in your AWS account, that activity is recorded in a CloudTrail event. You can easily view recent events in the CloudTrail console by going to Event history. You can also enable the tracking of multi-region and global events. By default, the log files delivered by CloudTrail to your bucket are encrypted by Amazon server-side encryption with Amazon S3-managed encryption keys (SSE-S3). To provide a security layer that is directly manageable, you can instead use server-side encryption with AWS KMS keys (SSE-KMS) for your CloudTrail log files.

If you have created an organization in AWS Organizations, you can create a trail that will log all events for all AWS accounts in that organization. This is sometimes referred to as an organization trail. You can also choose to edit an existing trail in the management account and apply it to an organization, making it an organization trail. Organization trails log events for the management account, and all member accounts in the organization.

Organization trails are similar to regular trails in many ways. You can create multiple trails for your organization and choose whether to create an organization trail in all regions or a single region, and what kinds of events you want logged in your organization trail, just as in any other trail.

To create an organization trail, ensure that the “Enable for all accounts in my organization” option is checked when you create a new CloudTrail trail.



To protect your logs, you can encrypt the S3 bucket and add MFA Delete to protect your trail logs from accidental deletions. In this scenario, the following option is the best answer as it provides all of the things mentioned above:

1. Launch a new CloudTrail trail using the AWS console with one new S3 bucket to store the logs and with the “Enable for all accounts in my organization” checkbox enabled.

2. Enable MFA Delete and Log Encryption on the S3 bucket.

The following option is incorrect because although CloudTrail encrypts the data by default using SSE-S3, it is still more secure if you enabled log encryption and use SSE-KMS. Take note that the scenario asked for the most durable and secure logging solution:

1. Launch a new CloudTrail trail using the AWS console with an existing S3 bucket to store the logs and with the “Apply trail to all regions” checkbox

2. Enable MFA Delete on the S3 bucket.

The following option is incorrect because the multi-region option is not enabled which is needed to fetch all CloudTrail trail from all AWS regions:

1. Launch a new CloudTrail with one new S3 bucket to store the logs.

2. Configure SNS to send log file delivery notifications to your management system.

3. Enable MFA Delete and Log Encryption on the S3 bucket.

The following option is incorrect because this option creates too many S3 buckets that are unnecessary, whereas all of the events can be easily logged in just a single S3 bucket:

1. Launch three new CloudTrail trails using three new S3 buckets to store the logs for the AWS Management console, for AWS SDKs, and for the AWS CLI.

2. Enable MFA Delete and Log Encryption on the S3 bucket.

 

References:

https://docs.aws.amazon.com/IAM/latest/UserGuide/cloudtrail-integration.html

https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-log-file-encryption-cli.html

https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-create-a-trail-using-the-console-first-time.html

 

Check out this AWS CloudTrail Cheat Sheet:

https://tutorialsdojo.com/aws-cloudtrail/


58. Question
Category: CSAP – Security, Compliance, and Governance
A financial technology company manages multiple AWS accounts under AWS Organizations, grouped into several organizational units (OUs) based on business functions. The security team requires a dedicated security account to retain ownership of encryption keys and perform all key lifecycle management operations. Application teams in other member accounts must be able to perform authorized cryptographic operations using these keys.

The key access controls must accommodate newly added member accounts without manually updating key policies. Additionally, the company must provide employees with centralized access to AWS accounts using temporary security credentials.

Which of the following should be implemented?

Provision AWS KMS keys separately within each member account. Establish key policies that delegate lifecycle management to the security account administrators. Authorize designated IAM roles to perform cryptographic operations using their account's keys. Enable an AWS IAM Identity Center organization instance and assign permission sets to IAM Identity Center user groups.
Centralize AWS KMS key provisioning in the designated security account. Establish key policies that permit cryptographic operations based on organization membership. Authorize designated IAM roles within member accounts to perform the necessary operations. Enable an AWS IAM Identity Center organization instance and assign permission sets to IAM Identity Center user groups.
Centralize AWS KMS key provisioning in the designated security account. Establish key policies that permit cryptographic operations based on organization membership. Authorize designated IAM roles within member accounts to perform the necessary operations. Enable separate AWS IAM Identity Center account instances and assign permission sets to IAM Identity Center user groups within each account.
Centralize AWS KMS key provisioning in the designated security account. Establish key policies that permit both cryptographic and administrative operations based on organization membership. Delegate these permissions to application administrators through IAM policies. Enable an AWS IAM Identity Center organization instance and assign permission sets to IAM Identity Center user groups.
Incorrect
You can allow users or roles in a different AWS account to use a KMS key in your account. Cross-account access requires permission in the key policy of the KMS key and in an IAM policy in the external user’s account.

To control access to the KMS key, in the key policy you can use the aws:PrincipalOrgID and aws:PrincipalOrgPaths condition keys to allow only specific principals permission to the specified actions. A principal can be a user, IAM role, federated user, or AWS account root user.

PrincipalOrgID

The condition keys are used as follows:

– aws:PrincipalOrgID – Allows any principal belonging to the organization represented by the specified ID.

– aws:PrincipalOrgPaths – Allows any principal belonging to the OUs represented by the specified paths.

When you enable IAM Identity Center in conjunction with AWS Organizations, you are creating an organization instance of IAM Identity Center. Your organization instance must be enabled in your management account and you can centrally manage the access of users and groups with a single organization instance. You can have only one organization instance for each management account in AWS Organizations.

You can choose to enable permission sets, allowing you to manage AWS account access for users and groups. This cannot be disabled once enabled.

Hence, the correct answer is: Centralize AWS KMS key provisioning in the designated security account. Establish key policies that permit cryptographic operations based on organization membership. Authorize designated IAM roles within member accounts to perform the necessary operations. Enable an AWS IAM Identity Center organization instance and assign permission sets to IAM Identity Center user groups. This satisfies all the requirements in the scenario. The security account retains ownership and lifecycle management of the AWS KMS keys, while member accounts can perform only the required cryptographic operations through authorized IAM roles. Using organization-based conditions such as aws:PrincipalOrgID in KMS key policies allows newly added AWS Organizations accounts to gain access automatically without requiring manual key policy updates. Additionally, an AWS IAM Identity Center organization instance provides centralized workforce access to AWS accounts using temporary credentials and permission sets.

The option that says: Provision AWS KMS keys separately within each member account. Establish key policies that delegate lifecycle management to the security account administrators. Authorize designated IAM roles to perform cryptographic operations using their account’s keys. Enable an AWS IAM Identity Center organization instance and assign permission sets to IAM Identity Center user groups is incorrect because the requirement states that the company wants a dedicated security account to retain ownership of encryption keys and perform all key lifecycle management operations. Creating separate KMS keys in each member account primarily distributes key ownership across accounts rather than centralizing it in the security account, making it more difficult to enforce centralized key management and governance.

The option that says: Centralize AWS KMS key provisioning in the designated security account. Establish key policies that permit both cryptographic and administrative operations based on organization membership. Delegate these permissions to application administrators through IAM policies. Enable an AWS IAM Identity Center organization instance and assign permission sets to IAM Identity Center user groups is incorrect because application administrators in member accounts would receive administrative permissions to the KMS keys. The scenario explicitly requires that the security team perform all key lifecycle management operations. Administrative actions such as modifying key policies, rotating keys, disabling keys, or scheduling key deletion should remain under the control of the security account rather than being delegated broadly to organization members.

The option that says: Centralize AWS KMS key provisioning in the designated security account. Establish key policies that permit cryptographic operations based on organization membership. Authorize designated IAM roles within member accounts to perform the necessary operations. Enable separate AWS IAM Identity Center account instances and assign permission sets to IAM Identity Center user groups within each account is incorrect because the company requires centralized access to AWS accounts using temporary security credentials. Deploying separate IAM Identity Center instances in individual accounts would typically create a decentralized access management model and increase administrative overhead. An AWS IAM Identity Center organization instance is designed to centrally manage user access and permission sets across accounts within AWS Organizations.

 

References:

https://docs.aws.amazon.com/kms/latest/developerguide/key-policy-modifying-external-accounts.html

https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/allow-org-ou-to-use-key.html

https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_condition-keys.html

https://docs.aws.amazon.com/singlesignon/latest/userguide/organization-instances-identity-center.html

 

Check out this AWS Key Management Service Cheat Sheet:

https://tutorialsdojo.com/aws-key-management-service-aws-kms/


59. Question
Category: CSAP – Operational Excellence and Automation
A cryptocurrency trading platform uses a Lambda function which has recently been integrated with DynamoDB Streams as its event source. Whenever there is a new deployment, the incoming traffic to the function must be shifted in two increments using CodeDeploy. Ten percent of the incoming traffic should be shifted to the new version and then the remaining 90 percent should be deployed five minutes later. It is also required to trace the event source that invoked the Lambda function including the downstream calls that the function made.

Which of the following options should the solutions architect implement to satisfy this requirement?


Configure a Linear deployment configuration for your Lambda function and use AWS Config to trace the event source and downstream calls.

Configure a Canary deployment configuration for your Lambda function. Enable active tracing to integrate AWS X-Ray to your AWS Lambda function.

Configure an All-at-once deployment configuration for your Lambda function and use AWS Config to trace the event source and downstream calls.

Configure a Rolling with additional batch deployment configuration for your Lambda function and use X-Ray to trace the event source and downstream calls.
Incorrect
CodeDeploy is a deployment service that automates application deployments to Amazon EC2 instances, on-premises instances, serverless Lambda functions, or Amazon ECS services. CodeDeploy can deploy application content that runs on a server and is stored in Amazon S3 buckets, GitHub repositories, or Bitbucket repositories. CodeDeploy can also deploy a serverless Lambda function. You do not need to make changes to your existing code before you can use CodeDeploy.

When you deploy to an AWS Lambda compute platform, the deployment configuration specifies the way traffic is shifted to the new Lambda function versions in your application.



In a Canary deployment configuration, the traffic is shifted in two increments. You can choose from predefined canary options that specify the percentage of traffic shifted to your updated Lambda function version in the first increment and the interval, in minutes, before the remaining traffic is shifted in the second increment.

Therefore, the correct answer is: Configure a Canary deployment configuration for your Lambda function. Enable active tracing to integrate AWS X-Ray to your AWS Lambda function.

The option that says: Configure an All-at-once deployment configuration for your Lambda function and using AWS Config to trace the event source and downstream calls is incorrect. If you use this deployment configuration, the traffic is shifted from the original Lambda function to the updated Lambda function version all at once. In addition, you can’t use AWS Config to trace the event source and downstream calls. You have to use X-Ray instead and this can be done by simply enabling active tracing.

The option that says: Configure a Linear deployment configuration for your Lambda function and using AWS Config to trace the event source and downstream calls is incorrect. A deployment configuration will cause the traffic to be shifted in equal increments with an equal number of minutes between each increment. You can choose from predefined linear options that specify the percentage of traffic shifted in each increment and the number of minutes between each increment.

The option that says: Configure a Rolling with additional batch deployment configuration for your Lambda function and using X-Ray to trace the event source and downstream calls is incorrect. Although X-Ray can be used to trace the event source and downstream calls,Rolling with additional batch is only applicable in Elastic Beanstalk and not for Lambda.

 

References:

https://docs.aws.amazon.com/codedeploy/latest/userguide/deployment-configurations.html

https://docs.aws.amazon.com/codedeploy/latest/userguide/welcome.html

 

Check out this AWS CodeDeploy Cheat Sheet:

https://tutorialsdojo.com/aws-codedeploy/


60. Question
Category: CSAP – Security, Compliance, and Governance
A leading commercial bank has a hybrid network architecture and extensively uses AWS for its day-to-day operations, with an AWS Enterprise Support plan for its cloud infrastructure. The bank uses an Amazon S3 bucket to store sensitive bank records. It has versioning enabled but does not have any encryption. The bank has assigned a new solutions architect to enhance the security of its S3 bucket by configuring Server-Side Encryption with Customer-Provided Encryption Keys (SSE-C), ensuring that sensitive records remain protected at rest and in transit.

Which of the following options should the solutions architect implement to achieve the company requirements? (Select TWO.)

Configure WebSocket Secure (WSS) to encrypt connections between the application and S3. Enable server-side encryption with S3 managed keys (SSE-S3) for all uploaded objects.

For presigned URLs, specify the algorithm using the x-amz-server-side​-encryption​-customer-key-MD5 request header


For S3 REST API calls, use the following HTTP Request Headers:

x-amz-server-side​-encryption​-customer-algorithm
x-amz-server-side​-encryption​-customer-key
x-amz-server-side​-encryption​-customer-key-MD5

For presigned URLs, specify the algorithm using the x-amz-server-side​-encryption​-customer-algorithm request header
Configure Amazon Security Lake to centralize S3 security logs. Apply an S3 bucket policy requiring encrypted connections and enable SSE-S3 for stored objects.
Incorrect
Server-side encryption is about protecting data at rest. Using server-side encryption with customer-provided encryption keys (SSE-C) allows you to set your own encryption keys. With the encryption key you provide as part of your request, Amazon S3 manages both the encryption as it writes to disks, and decryption when you access your objects. Therefore, you don’t need to maintain any code to perform data encryption and decryption. The only thing you do is manage the encryption keys you provide.

When you upload an object, Amazon S3 uses the encryption key you provide to apply AES-256 encryption to your data and removes the encryption key from memory. Amazon S3 will reject any requests made over HTTP when using SSE-C. For security reasons, it is recommended that you consider any key you send erroneously using HTTP to be compromised. You should discard the key and rotate as appropriate.

At the time of object creation—that is, when you are uploading a new object or making a copy of an existing object—you can specify if you want Amazon S3 to encrypt your data by adding the x-amz-server-side-encryption header to the request. Set the value of the header to the encryption algorithm AES256 that Amazon S3 supports. Amazon S3 confirms that your object is stored using server-side encryption by returning the response header x-amz-server-side-encryption.

S3 SSE encryption diagram

Therefore, the following options are correct:

– For S3 REST API calls, use the following HTTP Request Headers:

x-amz-server-side-encryption-customer-algorithm

x-amz-server-side-encryption-customer-key

x-amz-server-side-encryption-customer-key-MD5 

– For presigned URLs, you should specify the algorithm using the x-amz-server-side-encryption-customer-algorithm request header.

The option that says: Configure WebSocket Secure (WSS) to encrypt connections between the application and S3. Enable server-side encryption with S3 managed keys (SSE-S3) for all uploaded objects is incorrect because S3 primarily uses HTTPS for secure REST API communication rather than WebSocket Secure (WSS). Additionally, SSE-S3 uses Amazon S3 managed encryption keys instead of the customer-provided keys required for SSE-C.

The option that says: Specifying the algorithm using the x-amz-server-side​-encryption​-customer-key-MD5 request header for presigned URLs is incorrect. You should use the x-amz-server-side-encryption-customer-algorithm request header instead.

The option that says: Configure Amazon Security Lake to centralize S3 security logs. Apply an S3 bucket policy requiring encrypted connections and enable SSE-S3 for stored objects is incorrect because Security Lake only centralizes security data for analysis and does not provide SSE-C encryption. Although the bucket policy enforces encrypted connections, SSE-S3 uses Amazon S3 managed keys rather than customer-provided encryption keys, failing to meet the bank’s SSE-C requirement.

 

References:

https://docs.aws.amazon.com/AmazonS3/latest/dev/ServerSideEncryptionCustomerKeys.html

https://aws.amazon.com/blogs/security/how-to-use-the-rest-api-to-encrypt-s3-objects-by-using-aws-kms/

https://docs.aws.amazon.com/AmazonS3/latest/userguide/specifying-s3-encryption.html

 

Check out this Amazon S3 Cheat Sheet:

https://tutorialsdojo.com/amazon-s3/


61. Question
Category: CSAP – Security, Compliance, and Governance
An enterprise has several development and production AWS accounts managed under its AWS Organization. Consolidated billing is enabled in the organization but the management wants more visibility on the AWS Billing and Cost Management. With the sudden increase in the Amazon RDS and Amazon DynamoDB costs, the management required all CloudFormation templates to enforce a consistent tagging with cost center numbers and project ID numbers on all resources that will be provisioned. The management also wants these tags to be enforced in all existing and future DynamoDB and RDS instances.

Which of the following options is the recommended strategy to meet the company requirements?

Create an AWS Config rule to check for any untagged resource and send a notification email to the finance team. Write a Lambda function that has a cross-account role to tag all RDS databases and DynamoDB resources on all accounts under the organization. Schedule this function to run every hour.
Tag all existing resources in bulk using the Tag Editor. On the Billing and Cost Management page, create new cost allocation tags for the cost center and project ID. Wait for at least 24 hours to allow AWS to propagate the tags and gather cost reports.
Tag all existing resources in bulk using the Tag Editor. On the Billing and Cost Management page, create new cost allocation tags for the cost center and project ID. Apply an SCP on the organizational unit that denies users from creating resources that do not have the cost center and project ID tags.
On the Billing and Cost Management page, create new cost allocation tags for the cost center and project ID. Wait for at least 24 hours to allow AWS to propagate the tags and gather cost reports. Update existing federated roles to deny users from creating resources that do not have the cost center and project ID tags.
Incorrect
Tags are words or phrases that act as metadata that you can use to identify and organize your AWS resources. A resource can have up to 50 user-applied tags. It can also have read-only system tags. Each tag consists of a key and one optional value.

You can add tags to resources when you create the resource. You can use the resource’s service console or API to add, change, or remove those tags one resource at a time. To add tags to—or edit or delete tags of—multiple resources at once, use Tag Editor. With Tag Editor, you search for the resources that you want to tag, and then manage tags for the resources in your search results.

For each resource, each tag key must be unique, and each tag key can have only one value. You can use tags to organize your resources, and cost allocation tags to track your AWS costs on a detailed level. After you activate cost allocation tags, AWS uses the cost allocation tags to organize your resource costs on your cost allocation report, to make it easier for you to categorize and track your AWS costs. AWS provides two types of cost allocation tags, AWS generated tags and user-defined tags. AWS, or AWS Marketplace ISV defines, creates, and applies the AWS generated tags for you, and you define, create, and apply user-defined tags. You must activate both types of tags separately before they can appear in Cost Explorer or on a cost allocation report.



User-defined tags are tags that you define, create, and apply to resources. After you have created and applied the user-defined tags, you can activate them by using the Billing and Cost Management console for cost allocation tracking. Cost Allocation Tags appear on the console after you’ve enabled Cost Explorer, Budgets, AWS Cost and Usage Reports, or legacy reports. After you activate the AWS services, they appear on your cost allocation report. You can then use the tags on your cost allocation report to track your AWS costs. Tags are not applied to resources that were created before the tags were created.

Service control policies (SCPs) are a type of organization policy that you can use to manage permissions in your organization. SCPs offer central control over the maximum available permissions for all accounts in your organization. SCPs help you to ensure your accounts stay within your organization’s access control guidelines. SCPs are available only in an organization that has all features enabled. SCPs aren’t available if your organization has enabled only the consolidated billing features.

Therefore, the correct answer is: Tag all existing resources in bulk using the Tag Editor. On the Billing and Cost Management page, create new cost allocation tags for the cost center and project ID. Apply an SCP on the organizational unit that denies users from creating resources that do not have the cost center and project ID tags. Tag Editor allows bulk tagging to easily tag your AWS resources. The SCP rules will enforce the company tagging policy by preventing users from creating resources that do not have the appropriate tags. 

The option that says: Tag all existing resources in bulk using the Tag Editor. On the Billing and Cost Management page, create new cost allocation tags for the cost center and project ID. Wait for at least 24 hours to allow AWS to propagate the tags and gather cost reports is incorrect. This solution is incomplete. It does not prevent users from creating untagged resources in the future. 

The option that says: Create an AWS Config rule to check for any untagged resource and send a notification email to the finance team. Write a Lambda function that has a cross-account role to tag all RDS databases and DynamoDB resources on all accounts under the organization. Schedule this function to run every hour is incorrect. This solution does not prevent users from creating untagged resources in the future and the AWS Config rule does not automatically tag non-compliant resources. 

The option that says: On the Billing and Cost Management page, create new cost allocation tags for the cost center and project ID. Wait for at least 24 hours to allow AWS to propagate the tags and gather cost reports. Update existing federated roles to deny users from creating resources that do not have the cost center and project ID tags is incorrect. This may be possible but it will be cumbersome to edit all IAM policies across all the company AWS accounts. It is better to use an SCP applied at the organization unit level to enforce the tagging policy. 

 

References:

https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scps_examples.html#example-require-tag-on-create

https://d1.awsstatic.com/whitepapers/aws-tagging-best-practices.pdf

https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/cost-alloc-tags.html

https://docs.aws.amazon.com/ARG/latest/userguide/tag-editor.html

 

Check out this AWS Billing and Cost Management Cheat Sheet:

https://tutorialsdojo.com/aws-billing-and-cost-management/


62. Question
Category: CSAP – Resilience, Migration, and Business Continuity
A global finance company has multiple data centers around the globe. Due to the ever-growing data that your company is storing, the solutions architect was instructed to set up a durable, cost-effective solution to archive sensitive data from the existing on-premises tape-based backup infrastructure to AWS Cloud.

Which of the following options is the recommended implementation to achieve the company requirements?

Set up a Stored Volume Gateway to back up your data in Amazon S3 with point-in-time backups as EBS snapshots.
Set up a Tape Gateway to back up your data in Amazon S3 and archive it in Amazon Glacier using your existing tape-based processes.
Set up a Tape Gateway to back up your data in Amazon S3 with point-in-time backups as tapes which will be stored in the Virtual Tape Shelf.
Set up a File Gateway to back up your data in Amazon S3 and archive in Amazon Glacier using your existing tape-based processes.
Incorrect
AWS Storage Gateway connects an on-premises software appliance with cloud-based storage to provide seamless integration with data security features between your on-premises IT environment and the AWS storage infrastructure. You can use the service to store data in the Amazon Web Services Cloud for scalable and cost-effective storage that helps maintain data security.

AWS Storage Gateway offers file-based file gateways (Amazon S3 File and Amazon FSx File), volume-based (Cached and Stored), and tape-based storage solutions.

Tape Gateway offers a durable, cost-effective solution to archive your data in the AWS Cloud. With its virtual tape library (VTL) interface, you use your existing tape-based backup infrastructure to store data on virtual tape cartridges that you create on your tape gateway. Each tape gateway is preconfigured with a media changer and tape drives. These are available to your existing client backup applications as iSCSI devices. You add tape cartridges as you need to archive your data.



Therefore, the correct answer is: Set up a Tape Gateway to back up your data in Amazon S3 and archive it in Amazon Glacier using your existing tape-based processes.

The option that says: Set up a Stored Volume Gateway to back up your data in Amazon S3 with point-in-time backups as EBS snapshots is incorrect. Stored Volume Gateway is not recommended for Tape archives, you should use Tape Gateway instead.

The option that says: Set up a Tape Gateway to back up your data in Amazon S3 with point-in-time backups as tapes which will be stored in the Virtual Tape Shelf is incorrect. The archival should be on Amazon Glacier for cost-effectiveness.

The option that says: Set up a File Gateway to back up your data in Amazon S3 and archive in Amazon Glacier using your existing tape-based processes is incorrect. A File Gateway is not recommended for Tape archives, you should use Tape Gateway instead.

 

References:

https://docs.aws.amazon.com/storagegateway/latest/userguide/StorageGatewayConcepts.html#storage-gateway-vtl-concepts

https://docs.aws.amazon.com/storagegateway/latest/userguide/WhatIsStorageGateway.html

https://docs.aws.amazon.com/storagegateway/latest/userguide/create-tape-gateway.html

 

Check out this AWS Storage Gateway Cheat Sheet:

https://tutorialsdojo.com/aws-storage-gateway/


63. Question
Category: CSAP – Resilience, Migration, and Business Continuity
A fashion company in France sells bags, clothes, and other luxury items in its online web store. The online store is currently hosted on the company’s on-premises data center. The company has recently decided to move all of its on-premises infrastructure to the AWS cloud. The main application is running on an NGINX web server and a database with an Oracle Real Application Clusters (RAC) One Node configuration.

Which of the following is the best way to migrate the application to AWS and set up an automated backup?

Launch an On-Demand EC2 instance and run an NGINX server to host the application. Deploy an RDS instance with a Multi-AZ deployment configuration and enable automated backups on the RDS RAC cluster.
Launch an EC2 instance for both the NGINX server as well as for the database. Attach EBS Volumes on the EC2 instance of the database and then write a shell script that runs the manual snapshot of the volumes.
Launch an EC2 instance for both the NGINX server as well as for the database. Attach EBS volumes to the EC2 instance of the database and then use the Data Lifecycle Manager to automatically create scheduled snapshots against the EBS volumes.
Launch an EC2 instance and run an NGINX server to host the application. Deploy an RDS instance and enable automated backups on the RDS RAC cluster.
Incorrect
Oracle RAC is not supported by RDS. That is why you need to deploy the database in an EC2 instance and then either create a shell script to automate the backup or use the Data Lifecycle Manager to automate the process.

An Oracle Real Application Clusters (RAC) One Node option provides virtualized servers on a single machine. This provides an ‘always on’ availability for single-instance databases for a fraction of a cost.



Amazon Data Lifecycle Manager (DLM) for EBS Snapshots provides a simple, automated way to back up data stored on Amazon EBS volumes. You can define backup and retention schedules for EBS snapshots by creating lifecycle policies based on tags. With this feature, you no longer have to rely on custom scripts to create and manage your backups.

Hence, the correct answer is: Launch an EC2 instance for both the NGINX server as well as for the database. Attach EBS volumes to the EC2 instance of the database and then use the Data Lifecycle Manager to automatically create scheduled snapshots against the EBS volumes.

The option that says: Launch an EC2 instance for both the NGINX server as well as for the database. Attach EBS Volumes on the EC2 instance of the database and then write a shell script that runs the manual snapshot of the volumes is incorrect. Although this approach is valid, a more suitable option is to use the Data Lifecycle Manager (DLM) to automatically take the snapshot of the EC2 instance. The DLM can also reduce storage costs by deleting outdated backups.

The following options are incorrect as these two use Amazon RDS, which doesn’t natively support Oracle RAC:

– Launch an EC2 instance and run an NGINX server to host the application. Deploy an RDS instance and enable automated backups on the RDS RAC cluster.

– Launch an On-Demand EC2 instance and run an NGINX server to host the application. Deploy an RDS instance with a Multi-AZ deployment configuration and enable automated backups on the RDS RAC cluster.

 

References:

https://aws.amazon.com/rds/oracle/faqs/

https://aws.amazon.com/about-aws/whats-new/2015/11/self-managed-oracle-rac-on-ec2/

https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/snapshot-lifecycle.html

 

Check out this Amazon RDS Cheat Sheet:

https://tutorialsdojo.com/amazon-relational-database-service-amazon-rds/


64. Question
Category: CSAP – Security, Compliance, and Governance
A financial services company uses hardware security modules (HSMs) to generate encryption master keys. Since the company application logs include personally identifiable information, encryption is required as part of regulatory compliance. The application logs are going to be stored on a central Amazon S3 bucket and should be encrypted at rest. The security team wants to use the company HSMs to generate the key material for encryption on the S3 bucket.

Which of the following options should the solutions architect implement to meet the company’s requirements?

Request to provision an AWS Direct Connect connection from the on-premises data center to AWS VPC. Ensure that the network addresses do not overlap. Apply an Amazon S3 bucket policy on the central logging bucket to allow only encrypted object uploads. Configure the application to generate a unique KMS key for each logging event by querying the on-premises HSMs through the Direct Connection network.
Create a new AWS CloudHSM cluster and set it as the key material source in AWS Key Management Service (KMS) when you generate a new KMS key. Set a 1-year duration for the KMS key automatic key rotation. Apply an Amazon S3 bucket policy on the central logging bucket to require AWS KMS as the encryption source and deny unencrypted object uploads.
Using AWS CLI, create a new KMS key with no key material and use EXTERNAL as the origin of the key. Generate a key from the on-premises HSMs and import it as KMS key using the public key and import token from AWS. Apply an Amazon S3 bucket policy on the central logging bucket to require AWS KMS as the encryption source and deny unencrypted object uploads.
Using AWS CLI, create a new KMS key with AWS-provided key material and use AWS_KMS as the origin of the key. Overwrite this KMS key with a generated key from the on-premises HSMs by using the public key and import token provided by AWS. Set a 1-year duration for the KMS key automatic key rotation. Apply an Amazon S3 bucket policy on the central logging bucket to require AWS KMS as the encryption source and deny unencrypted object uploads.
Incorrect
You can protect data at rest in Amazon S3 by using different modes of server-side encryption:

– SSE-S3: All Amazon S3 buckets have encryption configured by default. The default option for server-side encryption is with Amazon S3 managed keys (SSE-S3). Each object is encrypted with a unique key. As an additional safeguard, SSE-S3 encrypts the key itself with a root key that it regularly rotates. SSE-S3 uses one of the strongest block ciphers available, 256-bit Advanced Encryption Standard (AES-256), to encrypt your data.

– SSE-C: With server-side encryption with customer-provided keys (SSE-C), you manage the encryption keys, and Amazon S3 manages the encryption as it writes to disks and the decryption when you access your objects

– SSE-KMS: Server-side encryption with AWS KMS keys (SSE-KMS) is provided through an integration of the AWS KMS service with Amazon S3. With AWS KMS, you have more control over your keys.

– DSSE-KMS: Dual-layer server-side encryption with AWS KMS keys (DSSE-KMS) is similar to SSE-KMS, but DSSE-KMS applies two individual layers of object-level encryption instead of one layer. Because both layers of encryption are applied to an object on the server side, you can use a wide range of AWS services and tools to analyze data in S3 while using an encryption method that can satisfy your compliance requirements.

Server-side encryption is the encryption of data at its destination by the application or service that receives it. AWS Key Management Service (AWS KMS) is a service that combines secure, highly available hardware and software to provide a key management system scaled for the cloud. Amazon S3 uses server-side encryption with AWS KMS (SSE-KMS) to encrypt your S3 object data. Also, when SSE-KMS is requested for the object, the S3 checksum (as part of the object’s metadata) is stored in encrypted form.

If you use KMS keys, you use AWS KMS via the AWS Management Console or AWS KMS APIs to centrally create KMS keys, define the policies that control how KMS keys can be used, and audit their usage to prove that they are being used correctly. You can use these KMS keys to protect your data in Amazon S3 buckets. When you use SSE-KMS encryption with an S3 bucket, the AWS KMS keys must be in the same Region as the bucket. If you want to use a customer managed key for SSE-KMS, create a symmetric encryption customer managed key before you configure SSE-KMS. Then, when you configure SSE-KMS for your bucket, specify the existing customer managed key.

Creating a customer managed key gives you more flexibility and control. For example, you can create, rotate, and disable customer managed keys. You can also define access controls and audit the customer managed key that you use to protect your data.



Using existing on-premises Hardware Security Modules (HSMs) to generate the encryption key materials is essential for regulatory compliance in the financial industry, where strict controls are mandated for handling sensitive data like personally identifiable information (PII) present in the application logs. By generating the key material from their trusted on-premises HSMs and importing it into AWS Key Management Service (KMS), the company can ensure that the encryption keys used to protect their data originate from a secure and compliant source. Furthermore, the capabilities of AWS KMS for key management, provides benefits such as key rotation, auditing, and integration with other AWS services. This allows the company to take advantage of the robust key management features offered by AWS while still maintaining control over the key material generation process. Lastly, by applying an S3 bucket policy that enforces encryption using the KMS key with the imported key material from the on-premises HSMs, the company can ensure that all objects uploaded to the central logging bucket are encrypted, protecting the PII data and meeting regulatory compliance requirements.

Therefore, the correct answer is: Using AWS CLI, create a new KMS key with no key material and use EXTERNAL as the origin of the key. Generate a key from the on-premises HSMs and import it as KMS key using the public key and import token from AWS. Apply an Amazon S3 bucket policy on the central logging bucket to require AWS KMS as the encryption source and deny unencrypted object uploads.

The option that says: Create a new AWS CloudHSM cluster and set it as the key material source in AWS Key Management Service (KMS) when you generate a new KMS key. Set a 1-year duration for the KMS key automatic key rotation. Apply an Amazon S3 bucket policy on the central logging bucket to require AWS KMS as the encryption source and deny unencrypted object uploads is incorrect because it uses an AWS CloudHSM cluster instead of the company’s existing on-premises HSMs to generate the key material.

The option that says: Request to provision an AWS Direct Connect connection from the on-premises data center to AWS VPC. Ensure that the network addresses do not overlap. Apply an Amazon S3 bucket policy on the central logging bucket to allow only encrypted object uploads. Configure the application to generate a unique KMS key for each logging event by querying the on-premises HSMs through the Direct Connection network is incorrect because it involves setting up an AWS Direct Connect connection from the on-premises data center to AWS VPC, which may not be necessary if the on-premises HSMs can securely communicate with AWS over the internet. It also requires generating a unique KMS key for each logging event by querying the on-premises HSMs through the Direct Connect network. This approach is not scalable or efficient, as it would result in a large number of KMS keys being created and managed. Lastly, it does not explicitly enforce encryption on the central Amazon S3 bucket using the KMS key with the imported key material from the on-premises HSMs.

The option that says: Using AWS CLI, create a new KMS key with AWS-provided key material and use AWS_KMS as the origin of the key. Overwrite this KMS key with a generated key from the on-premises HSMs by using the public key and import token provided by AWS. Set a 1-year duration for the KMS key automatic key rotation. Apply an Amazon S3 bucket policy on the central logging bucket to require AWS KMS as the encryption source and deny unencrypted object uploads is incorrect because it creates a KMS key with AWS-provided key material (origin set to AWS_KMS) and then overwrites this key material with the key generated from the on-premises HSMs. This approach is not recommended, as overwriting an existing key material can lead to security risks and potential data loss if not handled correctly. It is better to create a new KMS key with no key material (origin set to EXTERNAL) and import the key material from the on-premises HSMs.

 

References:

https://docs.aws.amazon.com/AmazonS3/latest/userguide/serv-side-encryption.html

https://docs.aws.amazon.com/kms/latest/developerguide/importing-keys.html

https://docs.aws.amazon.com/AmazonS3/latest/userguide/UsingKMSEncryption.html

 

Check out these AWS KMS and Amazon S3 Cheat Sheets:

https://tutorialsdojo.com/aws-key-management-service-aws-kms/

https://tutorialsdojo.com/amazon-s3/


65. Question
Category: CSAP – Resilience, Migration, and Business Continuity
A small telecommunications company has recently adopted a hybrid cloud architecture with AWS. To coordinate failover for its other mission-critical multi-region workloads, the company relies on Amazon Application Recovery Controller. The company is storing static files of its on-premises web application on a 5 TB gateway-stored volume in AWS Storage Gateway, which is attached to the application server via an iSCSI interface. As part of its disaster recovery plan, the company should be able to run the web application on AWS in case its on-premises network encounters any technical issues.

Which of the following options is the MOST suitable solution to implement?

Restore the static content by attaching the Storage Gateway to the Amazon EC2 instance that hosts the application server.
Restore the static content from a Storage Gateway to an Amazon S3 bucket and link it to the Amazon EC2 instance where the app server is running.
For the static content, create an Amazon EFS file system from the Storage Gateway service and mount it to the AmazonEC2 instance where the application server is hosted.
Generate an Amazon EBS snapshot of the static content from the Storage Gateway service. Afterward, restore it to an EBS volume that you can then attach to the Amazon EC2 instance where the application server is hosted.
Incorrect
By using stored volumes, you can store your primary data locally while asynchronously backing up that data to AWS. Stored volumes provide your on-premises applications with low-latency access to their entire datasets. At the same time, they provide durable, offsite backups. You can create storage volumes and mount them as iSCSI devices from your on-premises application servers. Data written to your stored volumes is stored on your on-premises storage hardware. This data is asynchronously backed up to Amazon S3 as Amazon Elastic Block Store (Amazon EBS) snapshots.

AWS Storage Gateway stored volume architecture diagram

You can restore an Amazon EBS snapshot to an on-premises gateway storage volume if you need to recover a backup of your data. You can also use the snapshot as a starting point for a new Amazon EBS volume, which you can then attach to an Amazon EC2 instance.

Since this is using a Volume Storage Gateway, you have to generate an EBS snapshot and generate an EBS Volume to restore the data.

Hence, the correct answer is: Generate an Amazon EBS snapshot of the static content from the Storage Gateway service. Afterward, restore it to an EBS volume that you can then attach to the Amazon EC2 instance where the application server is hosted.

The option that says: Restore the static content from a Storage Gateway to an Amazon S3 bucket and link it to the Amazon EC2 instance where the app server is running is incorrect because linking the S3 bucket to the EC2 instance is not a suitable option to restore data from AWS Storage Gateway. You should generate a snapshot first and generate an EBS Volume that you can attach to the instance.

The option that says: Restore the static content by attaching the Storage Gateway to the Amazon EC2 instance that hosts the application server is incorrect because you cannot directly attach the AWS Storage Gateway to a running EC2 instance that runs your application server. Although you can deploy and activate a volume or tape gateway on EC2, this instance has a different AMI than your application server, which runs on a different EC2 instance. You have to generate an EBS Volume first, based on the generated snapshot from AWS Storage Gateway.

The option that says: For the static content, create an Amazon EFS file system from the Storage Gateway service and mount it to the AmazonEC2 instance where the application server is hosted is incorrect because using EFS in this scenario is not appropriate. You should use EBS Volumes to restore your data from Storage Gateway.

 

References:

https://docs.aws.amazon.com/storagegateway/latest/userguide/StorageGatewayConcepts.html#storage-gateway-stored-volume-concepts

https://aws.amazon.com/storagegateway/faqs/

 

Check out this AWS Storage Gateway Cheat Sheet:

https://tutorialsdojo.com/aws-storage-gateway/

 

Tutorials Dojo’s AWS Certified Solutions Architect Professional Exam Study Guide:

https://tutorialsdojo.com/aws-certified-solutions-architect-professional/


66. Question
Category: CSAP – Resilience, Migration, and Business Continuity
A company has a web service portal where users can perform read and write operations on its semi-structured data. The company wants to refactor the current application and leverage AWS-managed services for more scalability and higher availability. To ensure optimal user experience, the service is expected to respond to short but significant system load spikes. The service must be highly available and fault-tolerant in the event of a regional AWS failure. 

Which of the following options is a suitable solution to meet the company’s requirements?

Create an Amazon Aurora global database to store the semi-structured data in two Regions. Configure Auto Scaling replicas on both regions. Run the web service on an Auto Scaling group of Amazon EC2 instances in both regions using the user data script to download the application code. Place each Auto Scaling group behind its own Application Load Balancer (ALB). Create a single Amazon Route 53 Alias record pointed to each ALB using a multi-value answer routing policy with health checks enabled.
Create a primary Amazon S3 bucket to store the semi-structured data. Enable S3 Cross-Region Replication to sync objects to the backup region. Create an Amazon API Gateway and AWS Lambda-based web service on each region, and set them as the origin for the two Amazon CloudFront distributions. Add the company’s domain as an alternate name on the CloudFront distributions. Create Amazon Route 53 Alias records pointed to each distribution using a failover routing policy.
Use DocumentDB to store the semi-structured data. Create an edge-optimized Amazon API Gateway and AWS Lambda-based web service, and set it as the origin of a global Amazon CloudFront distribution. Add the company’s domain as an alternate name on the CloudFront distribution. Create an Amazon Route 53 Alias record pointed to the CloudFront distribution.
Create an Amazon DynamoDB global table to store the semi-structured data in two Regions. Use on-demand capacity mode to allow DynamoDB scaling. Run the web service on an Auto Scaling Amazon ECS Fargate cluster in each region. Place each Fargate cluster behind its own Application Load Balancer (ALB). Create Amazon Route 53 Alias records pointed to each ALB using a latency routing policy with health checks enabled.
Incorrect
Amazon DynamoDB is a fast, fully-managed NoSQL database service that makes it simple and cost effective to store and retrieve any amount of data, and serve any level of request traffic. DynamoDB helps offload the administrative burden of operating and scaling a highly-available distributed database cluster. This storage alternative meets the latency and throughput requirements of highly demanding applications by providing single-digit millisecond latency and predictable performance with seamless throughput and storage scalability.

DynamoDB stores structured data in tables, indexed by primary key, and allows low-latency read and write access to items ranging from 1 byte up to 400 KB. DynamoDB supports three data types (number, string, and binary), in both scalar and multi-valued sets. It supports document stores such as JSON, XML, or HTML in these data types. Tables do not have a fixed schema, so each data item can have a different number of attributes. The primary key can either be a single-attribute hash key or a composite hash-range key.

Global tables build on the global Amazon DynamoDB footprint to provide you with a fully managed, multi-region, and multi-active database that delivers fast, local, read and write performance for massively scaled, global applications. Global tables replicate your DynamoDB tables automatically across your choice of AWS Regions.

Amazon DynamoDB - Global tables

DynamoDB global tables are ideal for massively scaled applications with globally dispersed users. In such an environment, users expect very fast application performance. Global tables provide automatic multi-active replication to AWS Regions worldwide. They enable you to deliver low-latency data access to your users no matter where they are located.

AWS Fargate is a serverless compute engine for containers that works with both Amazon Elastic Container Service (ECS) and Amazon Elastic Kubernetes Service (EKS). Fargate removes the need to provision and manage servers, lets you specify and pay for resources per application, and improves security through application isolation by design. Fargate allocates the right amount of compute, eliminating the need to choose instances and scale cluster capacity. Fargate runs each task or pod in its own kernel providing the tasks and pods their own isolated compute environment.

Therefore, the correct answer is: Create an Amazon DynamoDB global table to store the semi-structured data in two Regions. Use on-demand capacity mode to allow DynamoDB scaling. Run the web service on an Auto Scaling Amazon ECS Fargate cluster in each region. Place each Fargate cluster behind its own Application Load Balancer (ALB). Create Amazon Route 53 Alias records pointed to each ALB using a latency routing policy with health checks enabled. DynamoDB global table offers a multi-active database on multiple regions. AWS Fargate clusters scale up or down significantly faster than EC2 instances because they are only containers and can be provisioned quickly. Latency routing policy with health checks enabled ensures that users are sent to the fastest healthy region based on their location.

The option that says: Use DocumentDB to store the semi-structured data. Create an edge-optimized Amazon API Gateway and AWS Lambda-based web service, and set it as the origin of a global Amazon CloudFront distribution. Add the company’s domain as an alternate name on the CloudFront distribution. Create an Amazon Route 53 Alias record pointed to the CloudFront distribution is incorrect because, while DocumentDB has a global clusters feature, only the primary cluster can perform write operations. In contrast, DynamoDB Global Tables provide multi-region, multi-active write capabilities with automatic failover, making it more suitable for this use case.

The option that says: Create a primary Amazon S3 bucket to store the semi-structured data. Enable S3 Cross-Region Replication to sync objects to the backup region. Create an Amazon API Gateway and AWS Lambda-based web service on each region, and set them as the origin for the two Amazon CloudFront distributions. Add the company’s domain as an alternate name on the CloudFront distributions. Create Amazon Route 53 Alias records pointed to each distribution using a failover routing policy is incorrect. Although you can primarily store structured and unstructured data, there is a delay of up to 15 minutes in Cross-Region Replication. In the event of a failover, some data might not have been replicated yet on the secondary region.

The option that says: Create an Amazon Aurora global database to store the semi-structured data in two Regions. Configure Auto Scaling replicas on both regions. Run the web service on an Auto Scaling group of Amazon EC2 instances in both regions using the user data script to download the application code. Place each Auto Scaling group behind its own Application Load Balancer (ALB). Create a single Amazon Route 53 Alias record pointed to each ALB using a multi-value answer routing policy with health checks enabled is incorrect. Scaling EC2 instances can take a few minutes because the EBS volumes need to be provisioned, and the OS needs to load along with the user script. This scaling time might not be quick enough for the expected short but significant spikes in the system load.

 

References:

https://docs.aws.amazon.com/whitepapers/latest/big-data-analytics-options/amazon-dynamodb.html

https://aws.amazon.com/dynamodb/global-tables/

https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/GlobalTables.html

https://aws.amazon.com/fargate/

 

Check out these Amazon DynamoDB and AWS Fargate Cheat Sheets:

https://tutorialsdojo.com/amazon-dynamodb/

https://tutorialsdojo.com/aws-fargate/


67. Question
Category: CSAP – Architecture Design and Implementation Built for the Cloud
A company has a multi-tier web application hosted in AWS. To enable real-time bidirectional communication for its live financial dashboard, the company utilizes WebSocket APIs. It leverages Amazon CloudFront to reliably scale and quickly serve requests from users around the world. After several months in operation, the company received user complaints of slow response time from the web application. The monitoring team reported that the CloudFront cache hit ratio metric has been steadily dropping for the past months. This metric indicates that there are inconsistent query strings on user requests and queries that contain uppercase or mixed-case letters. These requests cause CloudFront to send unnecessary origin queries.

Which of the following actions will increase the cache hit ratio of the CloudFront distribution?

Reconfigure the CloudFront distribution to ensure that the “case insensitive” option is enabled for processing query string parameters.
Reconfigure the CloudFront distribution to remove the caching behavior based on query string parameters. This will cache the requests regardless of the order or case of the query parameters.
Write a Lamda@Edge function that will normalize the query parameters by sorting them in alphabetical order and converting them into lower case. Deploy this function with the CloudFront distribution and set “viewer request” as the trigger to invoke the function.
Launch a reverse proxy inside the application VPC to intercept the requests going to the origin instances. Process the query parameters to sort them by name and convert them to lowercase letters before forwarding them to the instances.
Incorrect
For each query string parameter that your web application forwards to CloudFront, CloudFront forwards requests to your origin for every parameter value and caches a separate version of the object for every parameter value. This is true even if your origin always returns the same object regardless of the parameter value. For multiple parameters, the number of requests and the number of objects multiply. For example, if requests for an object include two parameters that each have three different values, CloudFront caches six versions of that object. AWS recommends that you configure CloudFront to cache based only on the query string parameters for which your origin returns different versions, and that you carefully consider the merits of caching based on each parameter.

If you configure CloudFront to cache based on query string parameters, you can improve caching if you do the following:

– Configure CloudFront to forward only the query string parameters for which your origin will return unique objects.

– Use the same case (uppercase or lowercase) for all instances of the same parameter. For example, if one request contains parameter1=A and another contains parameter1=a, CloudFront forwards separate requests to your origin when a request contains parameter1=A and when a request contains parameter1=a. CloudFront then separately caches the corresponding objects returned by your origin, even if the objects are identical. If you use just A or a, CloudFront forwards fewer requests to your origin.

– List parameters in the same order. As with differences in case, if one request for an object contains the query string parameter1=a&parameter2=b and another request for the same object contains parameter2=b&parameter1=a, CloudFront forwards both requests to your origin and separately caches the corresponding objects even if they’re identical. If you always use the same order for parameters, CloudFront forwards fewer requests to your origin.

Lambda@Edge is an extension of AWS Lambda, a compute service that lets you execute functions that customize the content that CloudFront delivers. You can author Node.js or Python functions in one Region, US-East-1 (N. Virginia), and then execute them in AWS locations globally that are closer to the viewer, without provisioning or managing servers. Lambda@Edge scales automatically, from a few requests per day to thousands per second. Processing requests at AWS locations closer to the viewer instead of on origin servers significantly reduces latency and improves the user experience.

Amazon CloudFront and LambdaEdge event triggers architecture diagram

With Lambda@Edge, you can improve your cache hit ratio by making the following changes to query strings before CloudFront forwards requests to your origin:

– Alphabetize key-value pairs by the name of the parameter.

– Change the case of key-value pairs to lowercase.

Hence, the correct answer is: Write a Lamda@Edge function that will normalize the query parameters by sorting them in alphabetical order and converting them into lower case. Deploy this function with the CloudFront distribution and set “viewer request” as the trigger to invoke the function. With the “viewer request” set as the trigger, the Lambda@Edge function will normalize the query string before CloudFront processes it. CloudFront will then see the matching cache item for the normalized request, thus increasing the cache hit ratio.

The option that says: Reconfigure the CloudFront distribution to remove the caching behavior based on query string parameters. This will cache the requests regardless of the order or case of the query parameters is incorrect. This will ignore any query parameters and will cache all requests which will cause CloudFront to return incorrect cached items to users.

The option that says: Launch a reverse proxy inside the application VPC to intercept the requests going to the origin instances. Process the query parameters to sort them by name and convert them to lowercase letters before forwarding them to the instances is incorrect. This will not increase the cache hit ratio because CloudFront already forwarded the request to the origin as the proxy processes it, which defeats the purpose of having a CloudFront cache.

The option that says: Reconfigure the CloudFront distribution to ensure that the “case insensitive” option is enabled for processing query string parameters is incorrect. CloudFront is case-sensitive when caching objects. There is no “case-insensitive” option in CloudFront. You will have to normalize your query parameters if you want all requests to be in lowercase.

 

References:

https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/lambda-examples.html#lambda-examples-normalize-query-string-parameters

https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/QueryStringParameters.html

 

Check out these Amazon CloudFront and AWS Lambda Cheat Sheets:

https://tutorialsdojo.com/amazon-cloudfront/

https://tutorialsdojo.com/aws-lambda/


68. Question
Category: CSAP – Resilience, Migration, and Business Continuity
A leading aerospace engineering company is experiencing high growth and demand on their highly available and fault-tolerant cloud services platform that is hosted in AWS. The technical lead of your team has asked you to virtually extend two existing on-premises data centers into AWS cloud to support an online flight-tracking service that is used by a lot of airline companies. The online service heavily depends on existing, on-premises resources located in multiple data centers and static content that is served from an S3 bucket. To meet the requirement, you launched a dual-tunnel VPN connection between your CGW and VGW.

In this scenario, which component of your cloud architecture represents a potential single point of failure, which you should consider changing to make the solution more highly available?

Create another Customer Gateway in a different data center and set up another dual-tunnel VPN connection.
Create a second Virtual Gateway in a different AZ and a Customer Gateway in a different data center. Create another dual-tunnel connection to ensure high-availability and fault-tolerance.
Create another Virtual Gateway in a different AZ and create another dual-tunnel VPN connection.
Set up a NAT Gateway in a different data center and set up another dual-tunnel VPN connection.
Incorrect
In this question, you will easily get confused if you do not know the basics of VPC and other AWS fundamentals. You can eliminate the obviously wrong answers and then just choose between the remaining options.

Remember that only one virtual private gateway (VGW) can be attached to a VPC at a time.

A Site-to-Site VPN connection offers two VPN tunnels between a virtual private gateway or a transit gateway on the AWS side, and a customer gateway (which represents a VPN device) on the remote (on-premises) side. A virtual private gateway is the VPN concentrator on the Amazon side of the Site-to-Site VPN connection. You create a virtual private gateway and attach it to the VPC from which you want to create the Site-to-Site VPN connection.



The correct answer is: Create another Customer Gateway in a different data center and setting up another dual-tunnel VPN connection. This will ensure high availability for your online flight-tracking service.

The option that says: Create another Virtual Gateway in a different AZ and create another dual-tunnel VPN connection is incorrect. There can only be one VGW attached to a VPC at a given time.

The option that says: Create a second Virtual Gateway in a different AZ and a Customer Gateway in a different data center. Create another dual-tunnel connection to ensure high-availability and fault-tolerance is incorrect. There can only be one VGW attached to a VPC at a given time.

The option that says: Setting up a NAT Gateway in a different data center and setting up another dual-tunnel VPN connection is incorrect. You don’t need to use a NAT gateway in this situation. NAT is basically used to enable EC2 instances launched in the private subnet to access the Internet while blocking incoming public requests to the VPC.

 

References:

https://docs.aws.amazon.com/AmazonVPC/latest/UserGuide/VPC_Appendix_Limits.html

https://docs.aws.amazon.com/AmazonVPC/latest/NetworkAdminGuide/Introduction.html

https://docs.aws.amazon.com/vpn/latest/s2svpn/how_it_works.html

 

Check out this Amazon VPC Cheat Sheet:

https://tutorialsdojo.com/amazon-vpc/


69. Question
Category: CSAP – Operational Excellence and Automation
A company is running its enterprise resource planning application in AWS that handles supply chain, order management, and delivery tracking. The architecture has a set of RESTful web services that enable third-party companies to search for data that will be consumed by the respective applications. The public web services consist of several AWS Lambda functions. Amazon DynamoDB is used for its database tier and is integrated with an Amazon OpenSearch domain, which stores the indexes and supports the search feature.

A solutions architect has been instructed to ensure fault tolerance during deployments so that failed deployments do not cause downtime and subsequent deployments are prevented. The service must strictly maintain full capacity during API deployment without any reduced compute capacity to avoid degradation of the service.

Among the options below, which can the Architect use to meet the requirements in the MOST efficient way?


Do an in-place deployment on all upcoming changes using AWS CodeDeploy. Using AWS SAM, launch the DynamoDB tables, Lambda functions, and OpenSearch domain in your AWS VPC. Host the web application in AWS Elastic Beanstalk and set the deployment policy to Rolling.
Do AWS CodePipeline cross-account deployments with PARALLEL execution mode to deploy application updates independently across multiple AWS accounts. Use AWS CloudFormation to provision the Lambda functions, DynamoDB tables, and OpenSearch domain in the VPC.

Do a blue/green deployment on all upcoming changes using AWS CodeDeploy. Using AWS SAM, launch the DynamoDB tables, Lambda functions, and OpenSearch domain in your AWS VPC. Host the web application in AWS Elastic Beanstalk and set the deployment policy to All at Once.

Do a blue/green deployment on all upcoming changes using AWS CodeDeploy. Using AWS CloudFormation, launch the DynamoDB tables, Lambda functions, and OpenSearch domain in your AWS VPC. Host the web application in AWS Elastic Beanstalk and set the deployment policy to Immutable.
Incorrect
AWS Elastic Beanstalk provides several options for how deployments are processed, including deployment policies (All at once, Rolling, Rolling with additional batch, and Immutable) and options that let you configure the batch size and health check behavior during deployments. By default, your environment uses all-at-once deployments. If you created the environment with the EB CLI and it’s an automatically scaling environment (you didn’t specify the --single option), it uses rolling deployments.

With rolling deployments, Elastic Beanstalk splits the environment’s EC2 instances into batches and deploys the new version of the application to one batch at a time, leaving the rest of the instances in the environment running the old version of the application. During a rolling deployment, some instances serve requests with the old version of the application, while instances in completed batches serve other requests with the new version.

AWS Elastic Beanstalk immutable configuration

To maintain full capacity during deployments, you can configure your environment to launch a new batch of instances before taking any instances out of service. This option is known as a rolling deployment with an additional batch. When the deployment completes, Elastic Beanstalk terminates the additional batch of instances.”

Immutable deployments perform an immutable update to launch a full set of new instances running the new version of the application in a separate Auto Scaling group alongside the instances running the old version. Immutable deployments can prevent issues caused by partially completed rolling deployments. If the new instances don’t pass health checks, Elastic Beanstalk terminates them, leaving the original instances untouched.

Hence, the correct answer is:Do a blue/green deployment on all upcoming changes using AWS CodeDeploy. Using AWS CloudFormation, launch the DynamoDB tables, Lambda functions, and OpenSearch domain in your AWS VPC. Host the web application in AWS Elastic Beanstalk and set the deployment policy to Immutable.

The option that says: Do a blue/green deployment on all upcoming changes using AWS CodeDeploy. Using AWS SAM, launch the DynamoDB tables, Lambda functions, and OpenSearch domain in your AWS VPC. Host the web application in AWS Elastic Beanstalk and set the deployment policy to All at Once is incorrect. This policy deploys the new version to all instances simultaneously which means that the instances in your environment are out of service for a short time while the deployment occurs.

The option that says: Do an in-place deployment on all upcoming changes using AWS CodeDeploy. Using AWS SAM, launch the DynamoDB tables, Lambda functions, and OpenSearch domain in your AWS VPC. Host the web application in AWS Elastic Beanstalk and set the deployment policy to Rolling is incorrect. This policy will deploy the new version in batches where each batch is taken out of service during the deployment phase, reducing your environment’s capacity by the number of instances in a batch.

The option that says: Do AWS CodePipeline cross-account deployments with PARALLEL execution mode to deploy application updates independently across multiple AWS accounts. Use AWS CloudFormation to provision the Lambda functions, DynamoDB tables, and OpenSearch domain in the VPC is incorrect. PARALLEL execution mode does not support stage rollback or failure conditions with rollback results. Additionally, cross-account deployments primarily facilitate deployments across AWS accounts without guaranteeing zero downtime or full compute capacity during application updates.

 

References:

https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/using-features.rolling-version-deploy.html

https://docs.aws.amazon.com/codedeploy/latest/userguide/welcome.html#welcome-deployment-overview

https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/environmentmgmt-updates-immutable.html

 

Check out this AWS Elastic Beanstalk Cheat Sheet:

https://tutorialsdojo.com/aws-elastic-beanstalk/


70. Question
Category: CSAP – Security, Compliance, and Governance
A company stores confidential files on an Amazon S3 bucket. There was a recent production incident in the company in which the files that are stored in an S3 bucket were accidentally made public. This has caused data leakage that affected the company revenue. The management has instructed the solutions architect to come up with a solution to safeguard the S3 bucket. The solution should only allow private files to be uploaded to the S3 bucket and no file should have a public read or public write access.

Which of the following options should the solutions architect implement to meet the above requirements with MINIMAL effort?


Use the s3-bucket-public-read-prohibited and s3-bucket-public-write-prohibited managed rules in AWS Config to restrict all users from uploading publicly accessible and writable files to the S3 bucket.
Set up AWS Organizations and create a new Service Control Policy (SCP) that will deny public objects from being uploaded to the Amazon S3 bucket. Attach the SCP to the AWS account.

Set up a policy that restricts all s3:PutObject actions of the user to have a private canned ACL only which prohibits any public access to the uploaded objects.
Enable Amazon S3 Block Public Access in the S3 bucket.
Incorrect
Amazon S3 provides Block Public Access settings for buckets and accounts to help you manage public access to Amazon S3 resources. By default, new buckets and objects don’t allow public access, but users can modify bucket policies or object permissions to allow public access. Amazon S3 Block Public Access provides settings that override these policies and permissions so that you can limit public access to these resources.

With Amazon S3 Block Public Access, account administrators and bucket owners can easily set up centralized controls to limit public access to their Amazon S3 resources that are enforced regardless of how the resources are created.



Therefore, the correct answer is: Enable Amazon S3 Block Public Access in the S3 bucket. It provides a way to meet the requirements with minimal effort.

When Amazon S3 receives a request to access a bucket or an object, it determines whether the bucket or the bucket owner’s account has a Block Public Access setting. If there is an existing Block Public Access setting that prohibits the requested access, then Amazon S3 rejects the request. Amazon S3 Block Public Access provides four settings. These settings are independent and can be used in any combination, and each setting can be applied to a bucket or to an entire AWS account.

If a bucket has Block Public Access settings that are different from its owner’s account, Amazon S3 applies the most restrictive combination of the bucket-level and account-level settings. Thus, when Amazon S3 evaluates whether an operation is prohibited by a Block Public Access setting, it rejects any request that would violate either a bucket-level or an account-level setting.

The option that says: Set up a policy that restricts all s3:PutObject actions of the user to have a private canned ACL only which prohibits any public access to the uploaded objects is incorrect. Although this solution is possible, it entails a lot of effort to set up an IAM policy that restricts the user from uploading public objects. Using the Amazon Block Public Access is a more suitable solution for this scenario.

The option that says: Use the s3-bucket-public-read-prohibited and s3-bucket-public-write-prohibited managed rules in AWS Config to restrict all users from uploading publicly accessible and writable files to the S3 bucket is incorrect. This solution with AWS Config will only notify you and your team of public objects in the S3 bucket. It would not be able to restrict any user from uploading public objects.

The option that says: Set up AWS Organizations and create a new Service Control Policy (SCP) that will deny public objects from being uploaded to the Amazon S3 bucket, then attaching the SCP to the AWS account is incorrect. Although you can satisfy the requirement using a service control policy (SCP), it still entails a lot of effort to implement. Remember that the scenario asks you to meet the requirements with minimal effort. Enabling the Amazon S3 Block Public Access in the S3 bucket is still the easiest one to implement. An SCP is primarily used to determine what services and actions can be delegated by administrators to the users and roles in the accounts that the SCP is applied to.

 

References:

https://docs.aws.amazon.com/AmazonS3/latest/dev/access-control-block-public-access.html

https://docs.aws.amazon.com/AmazonS3/latest/dev/example-bucket-policies.html

 

Check out this Amazon S3 Cheat Sheet:

https://tutorialsdojo.com/amazon-s3/


71. Question
Category: CSAP – Operational Excellence and Automation
A company recently modernized its legacy application to support cloud-native deployments. The application uses Amazon CloudWatch Application Signals to monitor its performance and operational health. To securely isolate user identities across various enterprise clients, the development team utilizes Amazon Cognito tenant context during the authentication flow. The company needs to update its CI/CD pipelines to support the modernized application.

The updated pipeline must meet the following requirements:

Support deployments of new application versions several times every hour.

Quickly roll back to the previous application version if issues are encountered.

Which of the following options is the recommended solution to meet the company requirements?

Package the newer application version on AMIs including the needed configurations. Reconfigure the CI/CD pipeline to deploy this AMI by replacing the current Amazon EC2 instances.
Deploy the newer application version using Amazon Elastic Container Service with the required application configurations. Reconfigure Amazon Route 53 with a weighted routing policy to gradually shift traffic to the newer application version.
Package the newer application version on AMIs including the needed configurations. Update the Launch Template of the Auto Scaling group and trigger a scale-out to use this new AMI. Ensure that the configured termination policy is to delete the old instances using the previous AMI.
Reconfigure the pipeline to create a Staging environment on AWS Elastic Beanstalk. Deploy the newer version on the Staging environment. Swap the Staging and Production environment URLs to shift traffic to the newer version.
Incorrect
AWS Elastic Beanstalk provides several options for how deployments are processed, including deployment policies (All at once, Rolling, Rolling with additional batch, Immutable, and Traffic splitting) and options that let you configure the batch size and health check behavior during deployments. By default, your environment uses all-at-once deployments. If you created the environment with the EB CLI and it’s a scalable environment, it uses rolling deployments.

You can use the AWS Elastic Beanstalk console to upload an updated source bundle and deploy it to your Elastic Beanstalk environment or redeploy a previously uploaded version. The following list provides summary information about the different deployment policies and adds related considerations.

All at once – The quickest deployment method. Suitable if you can accept a short loss of service and if quick deployments are important to you. With this method, Elastic Beanstalk deploys the new application version to each instance.

Rolling – Avoids downtime and minimizes reduced availability at a cost of a longer deployment time. Suitable if you can’t accept any period of completely lost service. With this method, your application is deployed to your environment one batch of instances at a time.

Rolling with additional batch – Avoids any reduced availability at a cost of an even longer deployment time compared to the Rolling method. Suitable if you must maintain the same bandwidth throughout the deployment. With this method, Elastic Beanstalk launches an extra batch of instances, then performs a rolling deployment.

Immutable – A slower deployment method that ensures your new application version is always deployed to new instances instead of updating existing instances. It also has the additional advantage of a quick and safe rollback in case the deployment fails.

Traffic splitting – A canary testing deployment method. Suitable if you want to test the health of your new application version using a portion of incoming traffic while keeping the rest of the traffic served by the old application version.

For deployments that depend on resource configuration changes or a new version that can’t run alongside the old version, you can launch a new environment with the new version and perform a CNAME swap for a blue/green deployment.

AWS Elastic Beanstalk swap environment domain

Because AWS Elastic Beanstalk performs an in-place update when you update your application versions, your application can become unavailable to users for a short period of time. You can avoid this downtime by performing a blue/green deployment, where you deploy the new version to a separate environment and then swap CNAMEs of the two environments to redirect traffic to the new version instantly. With this method, you can have two independent environments and you can quickly switch between the version by swapping the URLs.

Therefore, the correct answer is: Reconfigure the pipeline to create a Staging environment on AWS Elastic Beanstalk. Deploy the newer version on the Staging environment. Swap the Staging and Production environment URLs to shift traffic to the newer version. This is a blue/green deployment on Elastic Beanstalk. You can deploy a newer version without affecting the current version and quickly roll back by just swapping the URLs again.

The option that says: Package the newer application version on AMIs including the needed configurations. Reconfigure the CI/CD pipeline to deploy this AMI by replacing the current Amazon EC2 instances is incorrect. This is a possible deployment procedure, however, the rollback procedure will take too long because it will need to replace the current EC2 instances again.

The option that says: Deploy the newer application version using AWS App Runner with the required application configurations. Reconfigure Amazon Route 53 with a weighted routing policy to gradually shift traffic to the newer application version is incorrect because Route 53 weighted routing primarily controls how DNS queries are distributed among endpoints, rather than providing application-version management and rollback. Although traffic weights can be adjusted to redirect requests, the proposed solution does not specify maintaining a separate, functional deployment of the previous version, which is necessary for quickly restoring service without redeployment.

The options that says: Package the newer application version on AMIs including the needed configurations. Update the Launch Template of the Auto Scaling group and trigger a scale-out to use this new AMI. Ensure that the configured termination policy is to delete the old instances using the previous AMI is incorrect. This is also a possible deployment, however, it is not recommended for this scenario. With this solution, you will have to re-deploy the older AMI in case of a rollback which takes more time compared to just swapping the environment URLs.

 

References:

https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/using-features.CNAMESwap.html

https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/using-features.rolling-version-deploy.html

https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/using-features.deploy-existing-version.html

 

Check out this AWS Elastic Beanstalk Cheat Sheet:

https://tutorialsdojo.com/aws-elastic-beanstalk/


72. Question
Category: CSAP – Security, Compliance, and Governance
A company runs a suite of web applications in AWS. The application is hosted in an Auto Scaling group of On-Demand Amazon EC2 instances behind an Application Load Balancer that handles traffic from multiple web domains. The solutions architect is responsible for securing the system by allowing multiple domains to serve SSL traffic without the need to re-authenticate and re-provision a new certificate whenever a new domain name is added. This change of architecture from HTTP to HTTPS will help improve the SEO and Google search ranking of the web application.

Which of the following options are valid solutions to meet the above requirements? (Select TWO.)

Add a Subject Alternative Name (SAN) for each additional domain to your certificate.
Upload all SSL certificates of the domains in the ALB using the console and bind multiple certificates to the same secure listener on your load balancer. ALB will automatically choose the optimal TLS certificate for each client using Server Name Indication (SNI).
Create a new CloudFront web distribution and configure it to serve HTTPS requests using dedicated IP addresses in order to associate your alternate domain names with a dedicated IP address in each CloudFront edge location.
Use a wildcard certificate to handle multiple sub-domains and different domains.
Use a Gateway Load Balancer instead of an Application Load Balancer. Upload all SSL certificates of the domains and use Server Name Indication (SNI).
Incorrect
SNI Custom SSL relies on the SNI extension of the Transport Layer Security protocol, which allows multiple domains to serve SSL traffic over the same IP address by including the hostname to which the viewers are trying to connect.

You can host multiple TLS-secured applications, each with its own TLS certificate, behind a single load balancer. In order to use SNI, all you need to do is bind multiple certificates to the same secure listener on your load balancer. ALB will automatically choose the optimal TLS certificate for each client. These features are provided at no additional charge.



You can use your own SSL certificates with Amazon CloudFront at no additional charge with Server Name Indication (SNI) Custom SSL. Most modern browsers support SNI and provide an efficient way to deliver content over HTTPS using your own domain and SSL certificate. Amazon CloudFront delivers your content from each edge location and offers the same security as the Dedicated IP Custom SSL feature.

The option that says: Upload all SSL certificates of the domains in the ALB using the console and bind multiple certificates to the same secure listener on your load balancer. ALB will automatically choose the optimal TLS certificate for each client using Server Name Indication (SNI) is correct. You can upload all SSL certificates of the domains in the ALB using the console and bind multiple certificates to the same secure listener on your load balancer. ALB will automatically choose the optimal TLS certificate for each client using Server Name Indication (SNI).

The option that says: Create a new CloudFront web distribution and configure it to serve HTTPS requests using dedicated IP addresses in order to associate your alternate domain names with a dedicated IP address in each CloudFront edge location is correct. You can configure Amazon CloudFront to require viewers to interact with your content over an HTTPS connection using the HTTP to HTTPS Redirect feature. If you configure CloudFront to serve HTTPS requests using SNI, CloudFront associates your alternate domain name with an IP address for each edge location. The IP address to your domain name is determined during the SSL/TLS handshake negotiation and isn’t dedicated to your distribution.

The option that says: Use a wildcard certificate to handle multiple sub-domains and different domains is incorrect. A wildcard certificate can only handle multiple sub-domains but not different domain names.

The option that says: Add a Subject Alternative Name (SAN) for each additional domain to your certificate is incorrect. Although using Subject Alternative Name (SAN) is correct, you will still have to reauthenticate and reprovision your certificate every time you add a new domain. One of the requirements in the scenario is that you should not have to reauthenticate and reprovision your certificate; hence, this solution is incorrect.

The option that says: Use a Gateway Load Balancer instead of an Application Load Balancer. Upload all SSL certificates of the domains and use Server Name Indication (SNI) is incorrect because a Gateway Load Balancer does not support SNI.

 

References:

https://aws.amazon.com/blogs/aws/new-application-load-balancer-sni/

https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/cnames-https-dedicated-ip-or-sni.html#cnames-https-dedicated-ip

https://docs.aws.amazon.com/elasticloadbalancing/latest/application/create-https-listener.html

 

Check out this Amazon CloudFront Cheat Sheet:

https://tutorialsdojo.com/amazon-cloudfront/

 

SNI Custom SSL vs Dedicated IP Custom SSL:

https://tutorialsdojo.com/sni-custom-ssl-vs-dedicated-ip-custom-ssl/

 

Comparison of AWS Services Cheat Sheets:

https://tutorialsdojo.com/comparison-of-aws-services/


73. Question
Category: CSAP – Architecture Design and Implementation Built for the Cloud
A company runs its legacy web application in its on-premises data center. The solutions architect has been tasked to move the legacy web application in a virtual machine running inside the data center to the Amazon VPC. However, this application requires a private and dedicated connection to a number of servers hosted on the on-premises network in order for it to work.

Which combination of options provides the most suitable way to configure the web application running inside the VPC to reach back and access its internal dependencies on the company’s on-premises network? (Select TWO.)

An Internet Gateway to allow a VPN connection.
A network device in your data center that supports Border Gateway Protocol (BGP) and BGP MD5 authentication.
An AWS Direct Connect link between the VPC and the network housing the internal services.
Set up a Transit VPC between your on-premises data center and your VPC.
An Elastic IP address on the VPC instance.
Incorrect
AWS Direct Connect links your internal network to an AWS Direct Connect location over a standard Ethernet fiber-optic cable. One end of the cable is connected to your router, the other to an AWS Direct Connect router.



With this connection, you can create virtual interfaces directly to public AWS services (for example, to Amazon S3) or to Amazon VPC, bypassing Internet service providers in your network path. An AWS Direct Connect location provides access to AWS in the Region with which it is associated. You can use a single connection in a public Region or AWS GovCloud (US) to access public AWS services in all other public Regions.

The option that says: A network device in your data center that supports Border Gateway Protocol (BGP) and BGP MD5 authentication is correct as a network device that supports Border Gateway Protocol (BGP) and BGP MD5 authentication is needed to establish a Direct Connect link from your data center to your VPC.

The option that says: An AWS Direct Connect link between the VPC and the network housing the internal services is correct because Direct Connect sets up a dedicated connection between on-premises data center and Amazon VPC, and provides you with the ability to connect your on-premises servers with the instances in your VPC.

The option that says: An Internet Gateway to allow a VPN connection is incorrect as you normally create a VPN connection based on a customer gateway and a virtual private gateway (VPG) in AWS.

The option that says: An Elastic IP address on the VPC instance is incorrect because EIPs are not needed as the instances in the VPC can communicate with on-premises servers via their private IP address.

The option that says: Setting up a Transit VPC between your on-premises data center and your VPC is incorrect. Although a Transit VPC can establish a connection to your VPC and on-premises data center, this option is not suitable for this scenario. Remember that a Transit VPC just simplifies network management and minimizes the number of connections required to connect multiple VPCs and remote networks.

 

References:

https://docs.aws.amazon.com/directconnect/latest/UserGuide/Welcome.html

https://docs.aws.amazon.com/directconnect/latest/UserGuide/getting_started.html#ConnectionRequest

 

Check out this AWS Direct Connect Cheat Sheet:

https://tutorialsdojo.com/aws-direct-connect/


74. Question
Category: CSAP – Architecture Design and Implementation Built for the Cloud
A medical firm uses an image analysis application that extracts data from multiple images. The input stream analyzes a batch of images and for each file, it writes the result data to an output stream of files. The number of input files per day grows and peaks for a few hours in a day. The application is hosted on an Amazon EC2 instance with a large EBS volume that hosts the input data, but the results still take almost 20 hours per day to be processed.

Which of the following solutions can be implemented to reduce the processing time and improve the availability of the application?

Store I/O files in an EBS Provisioned IOPS volume, and use SNS to facilitate a group of hosts working in parallel. Include the hosts in an auto scaling group that scales accordingly to the number of SNS notifications.
Store I/O files in an EBS Provisioned IOPS volume, and use SNS to facilitate a group of hosts working in parallel. Include the hosts in an auto scaling group that scales accordingly to the length of your SQS queue.
Store I/O files in S3 instead and use SQS to facilitate a group of hosts working in parallel. Include the hosts in an auto scaling group that scales accordingly to the number of SNS notifications.
Store I/O files in S3 instead and use SQS to facilitate a group of hosts working in parallel. Include the hosts in an auto scaling group that scales accordingly to the length of your SQS queue.
Incorrect
Amazon Simple Queue Service (SQS) is a fully managed message queuing service that makes it easy to decouple and scale microservices, distributed systems, and serverless applications. Building applications from individual components that each perform a discrete function improves scalability and reliability, and is best practice design for modern applications. SQS makes it simple and cost-effective to decouple and coordinate the components of a cloud application. Using SQS, you can send, store, and receive messages between software components at any volume, without losing messages or requiring other services to be always available.



Therefore, the correct answer is: Store I/O files in S3 instead and use SQS to facilitate a group of hosts working in parallel. Include the hosts in an auto scaling group that scales accordingly to the length of your SQS queue. It provides high availability and can store the massive amount of data. Auto-scaling of EC2 instances reduces the overall processing time and SQS helps in distributing the commands/tasks to the group of EC2 instances.

The option that says: Store I/O files in an EBS Provisioned IOPS volume, and use SNS to facilitate a group of hosts working in parallel. Include the hosts in an auto scaling group that scales accordingly to the number of SNS notifications is incorrect because EBS is for storage and SNS is only for notification, not for scaling.

The option that says: Store I/O files in an EBS Provisioned IOPS volume, and use SNS to facilitate a group of hosts working in parallel. Include the hosts in an auto scaling group that scales accordingly to the length of your SQS queue is incorrect because EBS is only for block storage and not for scaling.

The option that says: Store I/O files in S3 instead and use SQS to facilitate a group of hosts working in parallel. Include the hosts in an auto scaling group that scales accordingly to the number of SNS notifications is incorrect because SNS is only for notification and not for scaling.

References:

https://docs.aws.amazon.com/autoscaling/ec2/userguide/as-using-sqs-queue.html

https://aws.amazon.com/blogs/aws/auto-scaling-with-sqs/

 

Check out these AWS Auto Scaling and Amazon SQS Cheat Sheets:

https://tutorialsdojo.com/aws-auto-scaling/

https://tutorialsdojo.com/amazon-sqs/


75. Question
Category: CSAP – Security, Compliance, and Governance
A multinational corporation has recently acquired a smaller company. The solutions architect was instructed to consolidate the multiple AWS accounts of both entities using AWS Organizations. The solutions architect has set up the required service control policies (SCPs) to simplify the process of controlling access permissions for each individual account and Organizational Units (OUs). However, one account is having trouble creating a new S3 bucket, and it is required to investigate the cause of this issue. The account has the following SCP attached:

{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "cloudtrail:*",
      "Resource": "*"
    },
   {
      "Effect": "Allow",
      "Action": "iam:*",
      "Resource": "*"
    }
  ]
}
Each IAM user of the account has the following IAM policy attached:

{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": "s3:*",
            "Resource": [
                "arn:aws:s3:::*"            
             ]
        },
        {
            "Effect": "Deny",
            "NotAction": "s3:*",
            "NotResource": [
                "arn:aws:s3:::*"
            ]
        }
    ]
}
Based on the provided SCP and IAM policy, which of the following options could be the possible root cause of this problem?

The IAM policy is the root cause because you have denied user permissions to execute any S3-related actions.
The SCP is the root cause because it does not support whitelisting actions of the AWS resources.
The SCP is the root cause since it does not explicitly allow the required action that would enable the account to create an S3 bucket.
Both the IAM policy and the SCP are the problem. The SCP should explicitly allow S3 bucket creation in its policy and the IAM policy should exactly match the permissions of the SCP.
Incorrect
A service control policy (SCP) is a policy that specifies the services and actions that users and roles can use in the specified AWS accounts. SCPs are similar to IAM permission policies except that they don’t grant any permissions. Instead, SCPs specify the maximum permissions for an organization, organizational unit (OU), or account. When you attach an SCP to your organization root or an OU, the SCP limits permissions for entities in member accounts. Even if a user is granted full administrator permissions with an IAM permission policy, any access that is not explicitly allowed or that is explicitly denied by the SCPs affecting that account is blocked.

For example, if you assign an SCP that allows only database service access to your “database” account, then any user, group, or role in that account is denied access to any other service’s operations. SCPs are available only when you enable all features in your organization.



By default, an SCP named FullAWSAccess is attached to every root, OU, and account. This default SCP allows all actions and all services. So in a new organization, until you start creating or manipulating the SCPs, all of your existing IAM permissions continue to operate as they did. As soon as you apply a new or modified SCP to a root or OU that contains an account, the permissions that your users have in that account become filtered by the SCP. Permissions that used to work might now be denied if they’re not allowed by the SCP at every level of the hierarchy down to the specified account.

Therefore, the correct answer is: The SCP is the root cause since it does not explicitly allow the required action that would enable the account to create an S3 bucket. The default service policy was changed which means that you would need to explicitly allow your account access to S3 to be able to create buckets. By removing the default FullAWSAccess SCP, all actions for all services are now implicitly denied. To use SCPs as a whitelist, you must replace the AWS-managed FullAWSAccess SCP with an SCP that explicitly permits only those services and actions that you want to allow. Your custom SCP then overrides the implicit Deny with an explicit Allow for only those actions that you want to permit.

The option that says: The SCP is the root cause because it does not support whitelisting actions of the AWS resources is incorrect. The SCP format is correct, and it definitely does support the whitelisting feature.

The option that says: The IAM policy is the root cause because you have denied user permissions to execute any S3-related actions is incorrect. The IAM policy allows the user to perform all actions under Amazon S3. The included Deny policy only affects actions on AWS resources that are not of S3, and therefore, should not hinder you from creating S3 buckets. Take note that the NotAction/NotResource is an advanced policy element that explicitly matches everything except the list of action/resources that you specified.

The option that says: Both the IAM policy and the SCP are the problem. The SCP should explicitly allow S3 bucket creation in its policy and the IAM policy should exactly match the permissions of the SCP is incorrect. The IAM policy does not necessarily need to match the service control policy. Although it is true that you would have to explicitly allow S3 bucket creation on the SCP, an SCP does not grant any permissions. Users and roles must still be granted permissions with appropriate IAM permission policies. A user without any IAM permission policies has no access at all, even if the applicable SCPs allow all services and all actions.

 

References:

https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_about-scps.html

https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_examples_s3_deny-except-bucket.html

 

Service Control Policies (SCP) vs IAM Policies:

https://tutorialsdojo.com/service-control-policies-scp-vs-iam-policies/