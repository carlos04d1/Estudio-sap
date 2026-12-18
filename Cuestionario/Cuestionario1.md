1. Question
Category: CSAP – Operational Excellence and Automation
A global financial services company is preparing to deploy a Node.js application backed by an Amazon RDS for MariaDB database. The application will run on both on-premises servers and Amazon EC2 Reserved Instances. To meet the company’s security requirements, database credentials must be encrypted at rest using AWS KMS and protected in transit. The application servers must securely retrieve the credentials without storing in application packages or source code.

The company requires an automated deployment solution that supports both environments and uses temporary IAM credentials for on-premises authentication. The solutions architect must implement centralized deployment management while enforcing least-privilege access to the database credentials.

Which solution will meet these requirements MOST securely?


Store the database credentials as SecureString parameters in AWS Systems Manager Parameter Store using KMS encryption. Install the SSM Agent on all servers and configure IAM roles for credential access. Use AWS Elastic Beanstalk to deploy and manage the application across the EC2 instances and on-premises servers.
Store the database credentials in AWS Secrets Manager using KMS encryption and enable automatic rotation. Configure IAM roles to retrieve the credentials securely. Use AWS Elastic Beanstalk to deploy the application to EC2 instances and extend the same deployment environment to the on-premises servers.

Store the database credentials as SecureString parameters in AWS Systems Manager Parameter Store using KMS encryption. Install the AWS CodeDeploy agent on all servers and attach an IAM instance profile to the EC2 instances. Apply the same instance profile to the on-premises servers and use CodeDeploy to automate deployments.

Store the database credentials as SecureString parameters in AWS Systems Manager Parameter Store using a customer-managed KMS key. Install the AWS CodeDeploy agent on all servers and assign an IAM instance profile to the EC2 instances. Register the on-premises servers with CodeDeploy using temporary IAM role credentials and configure least-privilege access to the encrypted parameters. Use CodeDeploy to automate application deployments across both environments.
Incorrect
AWS CodeDeploy is a fully managed deployment service that automates application deployments to Amazon EC2 instances, on-premises servers, and other supported compute services. It enables organizations to deploy application revisions consistently across supported environments while reducing manual deployment activities. For EC2 and on-premises deployments, CodeDeploy uses an agent installed on each target server to receive deployment instructions and execute application lifecycle hooks.AWS CodeDeploy Hybrid Application Deployment

AWS Systems Manager Parameter Store provides centralized storage for application configurations and sensitive values. Its SecureString parameter type uses AWS KMS to encrypt parameter values at rest, while HTTPS connections protected by TLS secure data during transmission. Applications can retrieve encrypted parameters by calling the GetParameter API with the WithDecryption parameter enabled, provided the requesting identity has the necessary IAM permissions and KMS decryption access.

AWS CodeDeploy also supports different authentication mechanisms for EC2 and on-premises servers. EC2 instances can use IAM instance profiles to obtain temporary credentials, while on-premises servers can be registered using IAM role session ARNs and temporary credentials issued by AWS Security Token Service (AWS STS). AWS recommends temporary credentials for production on-premises deployments because these credentials expire and can be refreshed, reducing the security risks associated with long-term IAM user access keys.

In this scenario, AWS CodeDeploy and Systems Manager Parameter Store provide a secure way to automate application deployments across both on-premises and EC2 environments. CodeDeploy manages the deployment process, while Parameter Store provides centralized access to encrypted database credentials. Using a customer-managed KMS key allows the company to apply more granular controls over which IAM principals can decrypt the stored credentials.

The EC2 instances can obtain temporary AWS credentials through IAM instance profiles, while the on-premises servers can authenticate to CodeDeploy using IAM role sessions. Both environments can retrieve the encrypted parameters through appropriately authorized IAM identities. This approach minimizes the use of long-term credentials and avoids embedding sensitive information in application deployment packages.

Hence, the correct answer is: Store the database credentials as SecureString parameters in AWS Systems Manager Parameter Store using a customer-managed KMS key. Install the AWS CodeDeploy agent on all servers and assign an IAM instance profile to the EC2 instances. Register the on-premises servers with CodeDeploy using temporary IAM role credentials and configure least-privilege access to the encrypted parameters. Use CodeDeploy to automate application deployments across both environments.

The option that says: Store the database credentials as SecureString parameters in AWS Systems Manager Parameter Store using KMS encryption. Install the SSM Agent on all servers and configure IAM roles for credential access. Use AWS Elastic Beanstalk to deploy and manage the application across the EC2 instances and on-premises servers is incorrect because Elastic Beanstalk primarily manages application deployment and infrastructure within AWS. It does not support deploying applications directly to existing on-premises servers. Although Parameter Store can protect the credentials, Elastic Beanstalk cannot satisfy the hybrid deployment requirement.

The option that says: Store the database credentials as SecureString parameters in AWS Systems Manager Parameter Store using KMS encryption. Install the AWS CodeDeploy agent on all servers and attach an IAM instance profile to the EC2 instances. Apply the same instance profile to the on-premises servers and use CodeDeploy to automate deployments is incorrect because IAM instance profiles are designed for Amazon EC2 instances and cannot be attached directly to on-premises servers. On-premises CodeDeploy instances require a supported IAM authentication mechanism, such as temporary role session credentials. Simply applying an EC2 instance profile to an on-premises server is not supported.

The option that says: Store the database credentials in AWS Secrets Manager using KMS encryption and enable automatic rotation. Configure IAM roles to retrieve the credentials securely. Use AWS Elastic Beanstalk to deploy the application to EC2 instances and extend the same deployment environment to the on-premises servers is incorrect because although AWS Secrets Manager provides secure credential storage and automatic rotation, Elastic Beanstalk does not support deploying an application directly to on-premises servers. The proposed deployment approach therefore cannot satisfy the requirement to automate deployments across both environments.

 

References:

https://docs.aws.amazon.com/systems-manager/latest/userguide/systems-manager-parameter-store.html

https://docs.aws.amazon.com/systems-manager/latest/userguide/sysman-service-role.html

https://docs.aws.amazon.com/systems-manager/latest/userguide/systems-manager-managedinstances.html

https://docs.aws.amazon.com/systems-manager/latest/userguide/setup-service-role.html

https://docs.aws.amazon.com/codedeploy/latest/userguide/welcome.html

https://docs.aws.amazon.com/codedeploy/latest/userguide/on-premises-instances-register.htm

 

Check out these AWS Systems Manager and AWS CodeDeploy Cheat Sheets:

https://tutorialsdojo.com/aws-systems-manager/

https://tutorialsdojo.com/aws-codedeploy/


2. Question
Category: CSAP – Resilience, Migration, and Business Continuity
A company is hosting its production environment on its on-premises servers. Most of the applications are packed as Docker containers that are manually run on self-managed virtual machines. The web servers are using the latest commercial Oracle Java SE suite, which costs the company thousands of dollars in licensing costs. The MySQL databases are installed on separate servers configured in a “source-replica” setup for high availability. The company wants to migrate the whole environment to AWS Cloud to take advantage of its flexibility and agility, as well as use OpenJDK to save licensing costs without major changes in its applications.

Which of the following application migration strategies meet the above requirement?

Question Type

Re-host the environment on the AWS Cloud platform by creating Amazon EC2 instances that mirror the current web servers and database servers. Host the Docker instances on EC2 and test the new OpenJDK Docker containers on these instances. Create a dump of the on-premises MySQL databases and upload it to an Amazon S3 bucket. Launch a new EC2 instance with a MySQL database and import the data from S3.
Re-factor/re-architect the environment on AWS Cloud by converting the Docker containers to run on AWS Lambda Functions. Redesign the MySQL database schema and application data-access logic to migrate to Amazon DynamoDB.
Re-platform the environment on the AWS Cloud platform by deploying the Docker containers on Amazon ECS with AWS Fargate to reduce operational overhead. Test the new OpenJDK Docker containers and upload them to Amazon Elastic Container Registry (Amazon ECR). Redesign the MySQL database schema and application data-access logic to migrate to Amazon DynamoDB.
Re-platform the environment on the AWS Cloud platform by running the Docker containers on Amazon ECS. Test the new OpenJDK Docker containers and upload them on Amazon Elastic Container Registry. Migrate the MySQL database to Amazon RDS using AWS Database Migration Service.
Incorrect
The seven most common application migration strategies, also known as the 7 Rs of migration, are:

Rehosting — Otherwise known as “lift-and-shift”. Many early cloud projects gravitate toward net new development using cloud-native capabilities, but in a large legacy migration scenario where the organization is looking to scale its migration quickly to meet a business case, applications can be rehosted.

Replatforming — Sometimes, this is called “lift-tinker-and-shift.” Here you might make a few cloud (or other) optimizations in order to achieve some tangible benefit, but you aren’t otherwise changing the core architecture of the application. You may be looking to reduce the amount of time you spend managing database instances by migrating to a database-as-a-service platform like Amazon Relational Database Service (Amazon RDS) or migrating your application to a fully managed platform like Amazon Elastic Beanstalk.

Replatform

Repurchasing — Moving to a different product. Repurchasing is a move to a SaaS platform. Moving a CRM to Salesforce.com, an HR system to Workday, a CMS to Drupal, etc.

Refactoring / Re-architecting — Re-imagining how the application is architected and developed, typically using cloud-native features. This is typically driven by a strong business need to add features, scale, or performance that would otherwise be difficult to achieve in the application’s existing environment. For example, migrating from a monolithic architecture to a service-oriented (or server-less) architecture to boost agility.

Relocating — Moving existing infrastructure or workloads to the cloud without significant changes to the application architecture. This strategy is commonly used for migrating virtualized workloads at the infrastructure level.

Retire — This strategy basically means: “Get rid of.” Once you’ve discovered everything in your environment, you might ask each functional area who owns each application and see that some of the applications are no longer used. You can save costs by retiring these applications.

Retain — Usually this means “revisit” or do nothing (for now). Maybe you aren’t ready to prioritize an application that was recently upgraded or are otherwise not inclined to migrate some applications. You can retain these applications and revisit your migration strategy.

Therefore, the correct answer is: Re-platform the environment on the AWS Cloud platform by running the Docker containers on Amazon ECS. Test the new OpenJDK Docker containers and upload them on Amazon Elastic Container Registry. Migrate the MySQL database to Amazon RDS using AWS Database Migration Service.

The option that says: Re-host the environment on the AWS Cloud platform by creating Amazon EC2 instances that mirror the current web servers and database servers. Host the Docker instances on EC2 and test the new OpenJDK Docker containers on these instances. Create a dump of the on-premises MySQL databases and upload it to an Amazon S3 bucket. Launch a new EC2 instance with a MySQL database and import the data from S3 is incorrect. Although this is possible, simply re-hosting your applications by mirroring your current on-premises setup does not take advantage of the cloud’s elasticity and agility. A better approach is to use Amazon ECS to run the Docker containers and migrate the MySQL database to Amazon RDS.

The option that says: Re-factor/re-architect the environment on AWS Cloud by converting the Docker containers to run on AWS Lambda Functions. Redesign the MySQL database schema and application data-access logic to migrate to Amazon DynamoDB is incorrect because this solution primarily requires major changes to the current application to execute successfully. In addition, there is nothing mentioned in the scenario that warrants the conversion of the MySQL database to Amazon DynamoDB.

The option that says: Re-platform the environment on the AWS Cloud platform by deploying the Docker containers on Amazon ECS with AWS Fargate to reduce operational overhead. Test the new OpenJDK Docker containers and upload them to Amazon Elastic Container Registry (Amazon ECR). Redesign the MySQL database schema and application data-access logic to migrate to Amazon DynamoDB is incorrect because, although Amazon ECS with AWS Fargate is a valid re-platforming choice for the containerized applications, redesigning the MySQL schema and modifying the application logic to use DynamoDB is a significant re-architecture effort. This violates the requirement to use OpenJDK and migrate with minimal application changes.

 

References:

https://aws.amazon.com/blogs/enterprise-strategy/6-strategies-for-migrating-applications-to-the-cloud/

https://aws.amazon.com/blogs/enterprise-strategy/214-2/

https://aws.amazon.com/blogs/enterprise-strategy/considering-a-mass-migration-to-the-cloud/

https://docs.aws.amazon.com/prescriptive-guidance/latest/large-migration-guide/migration-strategies.html

 

AWS Migration Strategies Cheat Sheet:

https://tutorialsdojo.com/aws-migration-strategies-the-7-rs/


3. Question
Category: CSAP – Cost-Optimized Architecture Design
A technology company is developing a global sports analytics platform for the upcoming Summer Olympic Games. The platform will collect athlete performance metrics, medal standings, event results, and disqualification records in a MySQL database. It will also support fan voting for outstanding athletes and coaches. Statistical reports will be generated daily and distributed to sports enthusiasts and third-party analytics providers worldwide.

The platform must provide high availability, durability, and scalable access to the reports, with traffic expected to exceed 10 million requests per competition day. The company wants to minimize database load and infrastructure costs while ensuring that the latest daily reports are accessible to users worldwide.

Which solution will meet these requirements in the MOST cost-effective manner?

Deploy Amazon RDS for MySQL in a Multi-AZ configuration. Use Amazon ElastiCache to cache frequently accessed statistical reports and rely on the default expiration settings to refresh the cached data.
Deploy Amazon RDS for MySQL in a Multi-AZ configuration. Periodically query the database and store the generated statistical reports in Amazon DynamoDB. Serve report requests from DynamoDB and delete outdated report tables daily.
Deploy Amazon RDS for MySQL in a Multi-AZ configuration with Read Replicas. Generate daily statistical reports from the Read Replicas and store the results in Amazon S3. Configure an Amazon CloudFront distribution with S3 as the origin and a cache TTL of 24 hours.
Deploy Amazon RDS for MySQL in a Multi-AZ configuration with Read Replicas. Direct reporting queries to the Read Replicas and configure a scheduled job to delete outdated report records daily.
Incorrect
Amazon CloudFront is a content delivery network (CDN) that delivers static and dynamic content through a global network of edge locations. It caches frequently requested objects closer to users, reducing latency and the number of requests forwarded to the origin. When Amazon S3 is configured as a CloudFront origin, applications can distribute stored reports globally without requiring the database to process every request.

Amazon RDS Multi-AZ DB instance deployments provide high availability through synchronous replication to a standby instance in another Availability Zone. RDS Read Replicas can independently offload reporting queries from the primary database, although replication to these replicas is asynchronous.

Amazon RDS Read Replica

In this scenario, the company can maintain competition statistics and fan voting records in the primary MySQL database while using Read Replicas to generate daily reports without overloading the primary instance. The generated reports can be stored as objects in Amazon S3 and distributed through CloudFront edge locations, reducing repeated database queries during traffic spikes. A 24-hour cache TTL is appropriate for reports that are published once daily, provided the publication and cache refresh strategy is coordinated.

Hence, the correct answer is: Deploy Amazon RDS for MySQL in a Multi-AZ configuration with Read Replicas. Generate daily statistical reports from the Read Replicas and store the results in Amazon S3. Configure an Amazon CloudFront distribution with S3 as the origin and a cache TTL of 24 hours.

 

The option that says: Deploy Amazon RDS for MySQL in a Multi-AZ configuration with Read Replicas. Direct reporting queries to the Read Replicas and configure a scheduled job to delete outdated report records daily is incorrect because Read Replicas can reduce the read workload on the primary database, but they still require database resources to process every report request. This approach primarily relies on database capacity rather than globally caching the generated reports, making it less cost-effective for millions of repeated requests.

The option that says: Deploy Amazon RDS for MySQL in a Multi-AZ configuration. Use Amazon ElastiCache to cache frequently accessed statistical reports and rely on the default expiration settings to refresh the cached data is incorrect because ElastiCache can improve application read performance, but simply relying on default expiration behavior does not guarantee that reports are refreshed daily. Cache expiration must be configured appropriately, and this approach does not provide the same global edge distribution benefits as CloudFront.

The option that says: Deploy Amazon RDS for MySQL in a Multi-AZ configuration. Periodically query the database and store the generated statistical reports in Amazon DynamoDB. Serve report requests from DynamoDB and delete outdated report tables daily is incorrect because DynamoDB can efficiently serve high-volume requests, but it still incurs read and storage charges for the reports. Storing daily reports in S3 and caching them through CloudFront is typically more suitable for globally distributing frequently requested, pre-generated content. Deleting DynamoDB tables daily would also remove all the items in those tables, making it an unnecessarily disruptive approach to report retention.

 

References:

https://aws.amazon.com/rds/details/multi-az/

https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_ReadRepl.html

https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Introduction.html

 

Check out this Amazon RDS Cheat Sheet:

https://tutorialsdojo.com/amazon-relational-database-service-amazon-rds/


4. Question
Category: CSAP – Operational Excellence and Automation
A financial services company operates a real-time payment processing platform across two AWS Regions in an active-passive configuration. The platform integrates with regional third-party REST APIs for transaction validation and fraud detection through AWS PrivateLink interface VPC endpoints. During a recent incident, one of the third-party APIs continued accepting connections but returned HTTP 500 errors, resulting in numerous failed payment transactions. The company needs a monitoring solution that periodically executes GET and POST API operations, validates the responses, and automatically redirects incoming application traffic to the secondary Region when API failures exceed a defined threshold.

Which of the following should be implemented?

Enable AWS X-Ray active tracing for the payment processing application to monitor requests to the third-party REST APIs. Configure an Amazon CloudWatch alarm based on the fault rate and associate the alarm with an Amazon Route 53 health check configured for failover routing.
Deploy an Amazon CloudWatch Synthetics canary within the VPC using the API canary blueprint. Create a CloudWatch alarm based on unsuccessful API checks and configure Amazon Route 53 failover routing with a health check based on the alarm.
Configure Amazon CloudWatch Network Monitor to monitor network connectivity between the payment processing application and the third-party services. Create a CloudWatch alarm based on packet loss and round-trip time, and configure Amazon Route 53 failover routing with a health check based on the alarm.
Deploy an Amazon CloudWatch Synthetics canary within the VPC using the heartbeat monitoring blueprint to check URL availability. Create a CloudWatch alarm based on failed availability checks and configure Amazon Route 53 failover routing with a health check based on the alarm.
Incorrect
API canaries can test the basic Read and Write functions of a REST API. REST stands for Representational State Transfer and is a set of rules that developers follow when creating an API. One of these rules states that a link to a specific URL should return a piece of data.

Canaries can work with any APIs and test all types of functionality. Each canary can make multiple API calls.

API Canary

In canaries that use runtime version syn-nodejs-2.2 or later, the API canary blueprint supports multi-step canaries that monitor your APIs as HTTP steps. You can test multiple APIs in a single canary. Each step is a separate request that can access a different URL, use different headers, and use different rules for whether headers and response bodies are captured. By not capturing headers and response body, you can prevent sensitive data from being recorded.

You can run canaries on endpoints on a VPC and public internal endpoints. To run a canary on a VPC, you must have both the DNS Resolution and DNS hostnames options enabled on the VPC. When you run a canary on a VPC endpoint, you must provide a way for it to send its metrics to CloudWatch and its artifacts to Amazon S3. If the VPC is already enabled for internet access, there’s nothing more for you to do. The canary executes in your VPC, but can access the internet to upload its metrics and artifacts.

Route 53 has health checkers in locations around the world. When you create a health check that monitors a public endpoint, health checkers start sending requests to the endpoint you specify. These requests determine whether the endpoint is healthy. You can choose which locations Route 53 uses and specify the interval between checks: every 10 seconds or every 30 seconds.

In the given scenario, the company needs a monitoring solution that periodically performs both GET and POST operations against third-party REST APIs, validates the responses, detects application-level failures such as HTTP 500 errors, and automatically triggers Route 53 failover when failures exceed a defined threshold. Amazon CloudWatch Synthetics API canaries are specifically designed to test REST API read and write operations. AWS documentation states that API canaries can test the basic read and write functions of a REST API, support multiple API calls, and validate API functionality. A CloudWatch alarm can be created based on failed canary runs, and Route 53 failover routing can use a health check based on that alarm to redirect traffic to the secondary Region.

Hence, the correct answer is: Deploy an Amazon CloudWatch Synthetics canary within the VPC using the API canary blueprint. Create a CloudWatch alarm based on unsuccessful API checks and configure Amazon Route 53 failover routing with a health check based on the alarm.

The option that says: Enable AWS X-Ray active tracing for the payment processing application to monitor requests to the third-party REST APIs. Configure an Amazon CloudWatch alarm based on the fault rate and associate the alarm with an Amazon Route 53 health check configured for failover routing is incorrect because AWS X-Ray is primarily a distributed tracing service that helps analyze and troubleshoot application requests, but it does not periodically execute synthetic GET and POST API transactions. The scenario requires proactive testing of the third-party APIs, including response validation and threshold-based failover. X-Ray monitors actual application traffic, whereas Amazon CloudWatch Synthetics can actively test APIs on a schedule.

The option that says: Deploy an Amazon CloudWatch Synthetics canary within the VPC using the heartbeat monitoring blueprint to check URL availability. Create a CloudWatch alarm based on failed availability checks and configure Amazon Route 53 failover routing with a health check based on the alarm is incorrect because the heartbeat monitoring blueprint is typically intended to verify URL accessibility and page availability. The scenario requires executing and validating REST API operations, including GET and POST requests, to detect situations where the endpoint remains reachable but returns HTTP 500 errors. The API canary blueprint is specifically designed for testing REST API functionality, whereas the heartbeat blueprint focuses primarily on URL availability monitoring.

The option that says: Configure Amazon CloudWatch Network Monitor to monitor network connectivity between the payment processing application and the third-party services. Create a CloudWatch alarm based on packet loss and round-trip time, and configure Amazon Route 53 failover routing with a health check based on the alarm is incorrect because CloudWatch Network Monitor focuses on network performance indicators such as connectivity, latency, and packet loss. In the scenario, the third-party API continued accepting network connections but returned HTTP 500 application errors. Since the network path remained functional, Network Monitor would not reliably identify the application-level failures that caused the transactions to fail. The requirement is to validate API responses, not merely monitor network connectivity.

 

References:

https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch_Synthetics_Canaries_Blueprints.html

https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch_Synthetics_Canaries_VPC.html

https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch_Synthetics_Canaries_metrics.html

https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/dns-failover-determining-health-of-endpoints.html

 

Check out this Amazon CloudWatch Cheat Sheet:

https://tutorialsdojo.com/amazon-cloudwatch/


5. Question
Category: CSAP – Architecture Design and Implementation Built for the Cloud
A company has just launched a new central employee registry application that contains all of the public employee registration information for all staff in the company. To power the advanced semantic search capabilities of the employee directory, the engineering team utilizes vector stores to index the data. The application has a microservices architecture running in Docker in a single AWS Region. The management teams from other departments who have servers located in different VPCs need to connect to the central repository application to continue the team’s work.

The Solutions Architect must ensure that the traffic to the application does not traverse the public Internet. The IT Security team must also be notified of any denied requests and be able to view the corresponding source IP. The team is currently utilizing AWS Transit Gateway Network Manager to monitor the hybrid connections to the corporate headquarters, but needs a separate strategy to connect these internal VPCs

How will the Architect implement the architecture of the new application given these circumstances?

Set up an IPSec Tunnel between the central VPC and each of the teams' VPCs. Create VPC Flow Logs on each VPC to capture rejected traffic requests, including the source IPs, that will be delivered to an Amazon CloudWatch Logs group. Create a CloudWatch Logs subscription that streams the log data to the IT Security account.
Link each of the teams' VPCs to the central VPC using VPC Peering. Create VPC Flow Logs on each VPC to capture rejected traffic requests, including the source IPs, that will be delivered to an Amazon CloudWatch Logs group. Set up a CloudWatch Logs subscription that streams the log data to the IT Security account.
Use AWS Direct Connect to create a dedicated connection between the central VPC and each of the teams' VPCs. Enable the VPC Flow Logs on each VPC to capture rejected traffic requests, including the source IPs, that will be delivered to a CloudWatch Logs group. Set up an Amazon CloudWatch Logs subscription that streams the log data to the IT Security account.
Set up a Transit VPC by using third-party marketplace VPN appliances running on an On-Demand Amazon EC2 instance that dynamically routes the VPN connections to the virtual private gateways (VGWs) attached to each VPC. Set up an AWS Config rule on each VPC to capture rejected traffic requests, including the source IPs, that will be delivered to an Amazon CloudWatch Logs group. Set up a CloudWatch Logs subscription that streams the log data to the IT Security account.
Incorrect
A VPC peering connection is a networking connection between two VPCs that enables you to route traffic between them privately. Instances in either VPC can communicate with each other as if they are within the same network. You can create a VPC peering connection between your own VPCs, with a VPC in another AWS account, or with a VPC in a different AWS Region.

VPC Peering Connection

VPC Flow Logs is a feature that enables you to capture information about the IP traffic going to and from network interfaces in your VPC. Flow log data can be published to Amazon CloudWatch Logs or Amazon S3. After you’ve created a flow log, you can retrieve and view its data in the chosen destination.

Flow logs can help you with a number of tasks, such as:

– Diagnosing overly restrictive security group rules

– Monitoring the traffic that is reaching your instance

– Determining the direction of the traffic to and from the network interfaces

Flow log data is collected outside of the path of your network traffic and, therefore, does not affect network throughput or latency. You can create or delete flow logs without any risk of impact to network performance.

Hence, the correct answer is: Link each of the teams’ VPCs to the central VPC using VPC Peering. Create VPC Flow Logs on each VPC to capture rejected traffic requests, including the source IPs, that will be delivered to an Amazon CloudWatch Logs group. Set up a CloudWatch Logs subscription that streams the log data to the IT Security account.

The option that says: Set up an IPSec Tunnel between the central VPC and each of the teams’ VPCs. Create VPC Flow Logs on each VPC to capture rejected traffic requests, including the source IPs, that will be delivered to an Amazon CloudWatch Logs group. Create a CloudWatch Logs subscription that streams the log data to the IT Security account is incorrect. It is mentioned in the scenario that the traffic to the application must not traverse the public Internet. Since an IPSec tunnel uses the Internet to transfer data from your VPC to a specified destination, this solution is simply incorrect.

The option that says: Use AWS Direct Connect to create a dedicated connection between the central VPC and each of the teams’ VPCs. Enable the VPC Flow Logs on each VPC to capture rejected traffic requests, including the source IPs, that will be delivered to a CloudWatch Logs group. Set up an Amazon CloudWatch Logs subscription that streams the log data to the IT Security account is incorrect. You cannot set up Direct Connect between different VPCs. AWS Direct Connect is primarily used to set up a dedicated connection between your on-premises data center and your Amazon VPC.

The option that says: Set up a Transit VPC by using third-party marketplace VPN appliances running on an On-Demand Amazon EC2 instance that dynamically routes the VPN connections to the virtual private gateways (VGWs) attached to each VPC. Set up an AWS Config rule on each VPC to capture rejected traffic requests, including the source IPs, that will be delivered to an Amazon CloudWatch Logs group. Set up a CloudWatch Logs subscription that streams the log data to the IT Security account is incorrect. An AWS Config rule is not capable of capturing the source IP of the incoming requests. A VPN appliance is using the public Internet to transfer data. Thus, it violates the requirement of ensuring that the data is securely within the AWS network.

 

References:

https://docs.aws.amazon.com/AmazonVPC/latest/UserGuide/vpc-peering.html

https://docs.aws.amazon.com/vpc/latest/userguide/flow-logs.html

 

Check out these Amazon VPC and VPC Peering Cheat Sheets:

https://tutorialsdojo.com/amazon-vpc/

https://tutorialsdojo.com/vpc-peering/


6. Question
Category: CSAP – Operational Excellence and Automation
A company plans to decommission its legacy web application that is hosted in AWS. It is composed of an Auto Scaling group of Amazon EC2 instances and an Application Load Balancer (ALB). The new application is built on a new framework. The solutions architect has been tasked with setting up a new serverless architecture that comprises AWS Lambda, Amazon API Gateway, and Amazon DynamoDB. In addition, it is required to build a CI/CD pipeline to automate the build process and to support gradual deployments. The team initially tried an all-at-once deployment strategy, but it could not deliver the gradual rollout the business requires.

Which is the most suitable way to build, test, and deploy the new architecture in AWS?

Use the AWS Serverless Application Repository to organize related components, share configuration such as memory and timeouts between resources, and deploy all related resources together as a single, versioned entity.
Use AWS Elastic Beanstalk to deploy the application.
Set up a CI/CD pipeline using AWS CodeBuild, AWS CodeDeploy, and AWS CodePipeline to build the CI/CD pipeline, then use AWS Systems Manager Automation to automate the build process and support gradual deployments.
Use AWS Serverless Application Model (AWS SAM) and set up AWS CodeBuild, AWS CodeDeploy, and AWS CodePipeline to build a CI/CD pipeline.
Incorrect
The AWS Serverless Application Model (AWS SAM) is an open-source framework that you can use to build serverless applications on AWS. It consists of the AWS SAM template specification that you use to define your serverless applications, and the AWS SAM command-line interface (AWS SAM CLI) that you use to build, test, and deploy your serverless applications.

AWS SAM

Because AWS SAM is an extension of AWS CloudFormation, you get the reliable deployment capabilities of AWS CloudFormation. You can define resources by using AWS CloudFormation in your AWS SAM template. Also, you can use the full suite of resources, intrinsic functions, and other template features that are available in AWS CloudFormation.

You can use AWS SAM with a suite of AWS tools for building serverless applications. To build a deployment pipeline for your serverless applications, you can use CodeBuild, CodeDeploy, and CodePipeline. To deploy your serverless application, you can use the Jenkins plugin, and you can use Stackery.io’s toolkit to build production-ready applications.

Hence, the correct answer is: Use AWS Serverless Application Model (AWS SAM) and set up AWS CodeBuild, AWS CodeDeploy, and AWS CodePipeline to build a CI/CD pipeline.

The option that says: Use AWS Elastic Beanstalk to deploy the application is incorrect because AWS Elastic Beanstalk is designed for deploying and managing applications on EC2 instances, not for serverless applications like Lambda.

The option that says: Set up a CI/CD pipeline using AWS CodeBuild, AWS CodeDeploy, and AWS CodePipeline to build the CI/CD pipeline, then use AWS Systems Manager Automation to automate the build process and support gradual deployments is incorrect. Systems Manager Automation is primarily designed to configure and manage instances with custom runbooks or pre-defined runbooks maintained by AWS, not for building and deploying serverless applications on AWS Lambda.

The option that says: Use the AWS Serverless Application Repository to organize related components, share configuration such as memory and timeouts between resources, and deploy all related resources together as a single, versioned entity is incorrect. AWS Serverless Application Repository is just a managed repository for serverless applications. This solution is incomplete, as you will need other AWS tools to build and deploy your application.

 

References:

https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/what-is-sam.html

https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/automating-updates-to-serverless-apps.html

 

Check out this AWS Serverless Application Model Cheat Sheet:

https://tutorialsdojo.com/aws-serverless-application-model-sam/


7. Question
Category: CSAP – Security, Compliance, and Governance
A company runs hundreds of Windows-based Amazon EC2 instances on AWS. The Solutions Architect has been assigned to develop a workflow to ensure that the required patches for all Windows EC2 instances are properly identified and applied automatically. To maintain system uptime, it is critical to ensure that EC2 instance reboots do not occur at the same time across all Windows instances. This is to avoid any loss of revenue that could be caused by any unavailability issues of the systems.

Which of the following will meet the above requirements?


Create two Patch Groups with unique tags that you will assign to all of your EC2 Windows Instances. Associate the predefined AWS-DefaultPatchBaseline baseline on both patch groups. Set up two non-overlapping maintenance windows and associate each with a different patch group. Using Patch Group tags, register targets with specific maintenance windows and, lastly, assign the AWS-RunPatchBaseline document as a task within each maintenance window, which has a different processing start time.

Create a Patch Group with unique tags that you will assign to all of your EC2 Windows Instances. Associate the predefined AWS-DefaultPatchBaseline baseline on your patch group. Set up a maintenance window and associate it with your patch group. Assign the AWS-RunPatchBaseline document as a task within your maintenance window.

Create two Patch Groups with unique tags that you will assign to all of your EC2 Windows Instances. Associate the predefined AWS-DefaultPatchBaseline baseline on both patch groups. Create two Amazon EventBridge rules that are configured to use a cron expression to automate the execution of patching for the two Patch Groups using the AWS Systems Manager Run command. Set up a Systems Manager State Manager document to define custom commands which will be executed during patch execution.

Create a Patch Group with unique tags that you will assign to all of your EC2 Windows Instances. Associate the predefined AWS-DefaultPatchBaseline baseline on both patch groups. Create an Amazon EventBridge rule configured to use a cron expression to automate the execution of patching in a given schedule using the AWS Systems Manager Run command. Set up a Systems Manager State Manager document to define custom commands that will be executed during patch execution.
Incorrect
AWS Systems Manager Patch Manager automates the process of patching managed instances with both security-related and other types of updates. You can use Patch Manager to apply patches for both operating systems and applications.

You can patch fleets of Amazon EC2 instances or your on-premises servers and virtual machines (VMs) by operating system type. This includes supported versions of Windows Server, Ubuntu Server, Red Hat Enterprise Linux (RHEL), SUSE Linux Enterprise Server (SLES), CentOS, Amazon Linux, and Amazon Linux 2. You can scan instances to see only a report of missing patches, or you can scan and automatically install all missing patches.

AWS Systems Manager Patch Manager

Patch Manager uses patch baselines, which include rules for auto-approving patches within days of their release, as well as a list of approved and rejected patches. You can install patches on a regular basis by scheduling patching to run as a Systems Manager maintenance window task. You can also install patches individually or to large groups of instances by using Amazon EC2 tags. You can add tags to your patch baselines themselves when you create or update them.

You can use a patch group to associate instances with a specific patch baseline. Patch groups help ensure that you are deploying the appropriate patches, based on the associated patch baseline rules, to the correct set of instances. Patch groups can also help you avoid deploying patches before they have been adequately tested. For example, you can create patch groups for different environments (such as Development, Test, and Production) and register each patch group to an appropriate patch baseline.

SSM Patch Group

When you run AWS-RunPatchBaseline, you can target managed instances using their instance ID or tags. SSM Agent and Patch Manager will then evaluate which patch baseline to use based on the patch group value that you added to the instance.

You create a patch group by using Amazon EC2 tags. Unlike other tagging scenarios across Systems Manager, a patch group must be defined with the tag key: Patch Group. Note that the key is case-sensitive. You can specify any value, for example, “web servers,” but the key must be Patch Group.

The AWS-DefaultPatchBaseline baseline is primarily used to approve all Windows Server operating system patches that are classified as “CriticalUpdates” or “SecurityUpdates” and that have an MSRC severity of “Critical” or “Important”. Patches are auto-approved seven days after release.

Hence, the correct answer is: Create two Patch Groups with unique tags that you will assign to all of your EC2 Windows Instances. Associate the predefined AWS-DefaultPatchBaseline baseline on both patch groups. Set up two non-overlapping maintenance windows and associate each with a different patch group. Using Patch Group tags, register targets with specific maintenance windows and, lastly, assign the AWS-RunPatchBaseline document as a task within each maintenance window, which has a different processing start time is the correct answer, as it properly uses two Patch Groups, non-overlapping maintenance windows, and the AWS-DefaultPatchBaseline baseline to ensure that the EC2 instance reboots do not occur at the same time.

The option that says: Create a Patch Group with unique tags that you will assign to all of your EC2 Windows Instances. Associate the predefined AWS-DefaultPatchBaseline baseline on your patch group. Set up a maintenance window and associate it with your patch group. Assign the AWS-RunPatchBaseline document as a task within your maintenance window is incorrect. Although it is correct to use a Patch Group, you must create another Patch Group to avoid any unavailability issues. Having two non-overlapping maintenance windows will ensure that there will be another set of running Windows EC2 instances while the other set is being patched.

The option that says: Create two Patch Groups with unique tags that you will assign to all of your EC2 Windows Instances. Associate the predefined AWS-DefaultPatchBaseline baseline on both patch groups. Create two Amazon EventBridge rules that are configured to use a cron expression to automate the execution of patching for the two Patch Groups using the AWS Systems Manager Run Command. Set up a Systems Manager State Manager document to define custom commands which will be executed during patch execution is incorrect. The AWS Systems Manager Run Command is primarily used to remotely manage the configuration of your managed instances, while AWS Systems Manager State Manager is a configuration management service that automates the process of keeping your Amazon EC2 and hybrid infrastructure in a state that you define. These two services, including Amazon EventBridge, are not suitable to be used in this scenario. The better solution would be to use AWS Systems Manager Maintenance Windows, which lets you define a schedule for when to perform potentially disruptive actions on your instances, such as patching an operating system, updating drivers, or installing software or patches.

The option that says: Create a Patch Group with unique tags that you will assign to all of your EC2 Windows Instances. Associate the predefined AWS-DefaultPatchBaseline baseline on both patch groups. Create an Amazon EventBridge rule configured to use a cron expression to automate the execution of patching in a given schedule using the AWS Systems Manager Run command. Set up a Systems Manager State Manager document to define custom commands that will be executed during patch execution is incorrect. As mentioned above, you typically have to use Maintenance Windows for scheduling the patches, and you also need to set up two Patch Groups in this scenario instead of one.

 

References:

https://aws.amazon.com/blogs/mt/patching-your-windows-ec2-instances-using-aws-systems-manager-patch-manager/

https://docs.aws.amazon.com/systems-manager/latest/userguide/patch-manager-ssm-documents.html

https://docs.aws.amazon.com/systems-manager/latest/userguide/sysman-patch-scheduletasks.html

 

Check out this AWS Systems Manager Cheat Sheet:

https://tutorialsdojo.com/aws-systems-manager/


8. Question
Category: CSAP – Architecture Design and Implementation Built for the Cloud
A company wants to launch its online shopping website to give customers an easy way to purchase products. The proposed setup is to host the application on an AWS Fargate cluster, utilize a Load Balancer to distribute traffic between the Fargate tasks, and use Amazon CloudFront for caching and content delivery. The company wants to ensure that the website complies with industry best practices and should be able to protect customers from common “man-in-the-middle” attacks for e-commerce websites such as DNS spoofing, HTTPS spoofing, or SSL hijacking.

Which of the following configurations will provide the MOST secure access to the website?

Register the domain name on Amazon Route 53. Use a third-party DNS provider that supports the import of the customer-managed keys for DNSSEC. Import a 2048-bit TLS/SSL certificate from a third-party certificate service to AWS Certificate Manager (ACM). Configure the Application Load Balancer with an HTTPS listener to use the imported TLS/SSL certificate. Use Server Name Identification and HTTP to HTTPS redirection on CloudFront.
Register the domain name on Amazon Route 53 and enable DNSSEC signing for the public hosted zone to help ensure that DNS responses have not been tampered with during transit. Use AWS Certificate Manager (ACM) to generate a valid TLS/SSL certificate for the domain name. Configure the Application Load Balancer with an HTTPS listener to use the ACM TLS/SSL certificate. Use Server Name Identification and HTTP to HTTPS redirection on CloudFront.
Use Amazon Route 53 for domain registration. Use a third-party DNS service that supports DNSSEC for DNS requests that use the customer-managed keys. Use AWS Certificate Manager (ACM) to generate a valid 2048-bit TLS/SSL certificate for the domain name and configure the Application Load Balancer HTTPS listener to use this TLS/SSL certificate. Use Server Name Identification and HTTP to HTTPS redirection on CloudFront.
Register the domain name on Amazon Route 53. Since Route 53 only supports DNSSEC for registration, host the company DNS root servers on Amazon EC2 instances running the BIND service. Enable DNSSEC for DNS requests to ensure the replies have not been tampered with. Generate a valid certificate for the website domain name on AWS ACM and configure the Application Load Balancers HTTPS listener to use this TLS/SSL certificate. Use Server Name Identification and HTTP to HTTPS redirection on CloudFront.
Incorrect
Amazon Route 53 allows you to enable Domain Name System Security Extensions (DNSSEC) signing for existing and new public hosted zones, and enable DNSSEC validation for Amazon Route 53 Resolver. Amazon Route 53 DNSSEC provides data origin authentication and data integrity verification for DNS and can help customers meet compliance mandates, such as FedRAMP.

When you enable DNSSEC signing on a hosted zone, Route 53 cryptographically signs DNS records in that hosted zone. Route 53 manages the zone-signing key, and you can manage the key-signing key in AWS Key Management Service (AWS KMS). Amazon’s domain name registrar, Route 53 Domains, already supports DNSSEC, and customers can register domains and host their DNS on Route 53 with DNSSEC signing enabled. When you enable DNSSEC validation on the Route 53 Resolver in your VPC, it validates DNSSEC signatures for supported public domains to verify the authenticity and integrity of DNS responses. This can help prevent DNS spoofing.

Route53_DNSSEC

AWS Certificate Manager is a service that lets you easily provision, manage, and deploy public and private Secure Sockets Layer/Transport Layer Security (SSL/TLS) certificates for use with AWS services and your internal connected resources. SSL/TLS certificates are used to secure network communications and establish the identity of websites over the Internet as well as resources on private networks. AWS Certificate Manager removes the time-consuming manual process of purchasing, uploading, and renewing SSL/TLS certificates. Using a valid SSL/TLS certificate for your Application Load Balancer helps secure HTTPS connections to the load balancer and protects data in transit.

CloudFront supports Server Name Indication (SNI) for custom SSL certificates, along with the ability to take incoming HTTP requests and redirect them to secure HTTPS requests to ensure that clients are always directed to the secure version of your website. For a custom domain, CloudFront requires a valid viewer certificate, and HTTPS must be configured separately for connections between CloudFront and the Application Load Balancer.

Therefore, the correct answer is: Register the domain name on Amazon Route 53 and enable DNSSEC signing for the public hosted zone to help ensure that DNS responses have not been tampered with during transit. Use AWS Certificate Manager (ACM) to generate a valid TLS/SSL certificate for the domain name. Configure the Application Load Balancer with an HTTPS listener to use the ACM TLS/SSL certificate. Use Server Name Identification and HTTP to HTTPS redirection on CloudFront.

The option that says: Register the domain name on Amazon Route 53. Use a third-party DNS provider that supports the import of the customer-managed keys for DNSSEC. Import a 2048-bit TLS/SSL certificate from a third-party certificate service to AWS Certificate Manager (ACM). Configure the Application Load Balancer with an HTTPS listener to use the imported TLS/SSL certificate. Use Server Name Identification and HTTP to HTTPS redirection on CloudFront is incorrect. Although this is possible, you don’t have to rely on a third-party DNS provider as Route 53 supports DNSSEC signing. Also, ACM can issue public TLS/SSL certificates for supported AWS services without an additional certificate charge, so you don’t have to buy certificates from other providers.

The option that says: Use Amazon Route 53 for domain registration. Use a third-party DNS service that supports DNSSEC for DNS requests that use the customer-managed keys. Use AWS Certificate Manager (ACM) to generate a valid 2048-bit TLS/SSL certificate for the domain name and configure the Application Load Balancer HTTPS listener to use this TLS/SSL certificate. Use Server Name Identification and HTTP to HTTPS redirection on CloudFront is incorrect. This is also possible, but you don’t have to rely on a third-party DNS provider as Amazon Route 53 already supports DNSSEC signing.

The option that says: Register the domain name on Amazon Route 53. Since Route 53 only supports DNSSEC for registration, host the company DNS root servers on Amazon EC2 instances running the BIND service. Enable DNSSEC for DNS requests to ensure the replies have not been tampered with. Generate a valid certificate for the website domain name on AWS ACM and configure the Application Load Balancers HTTPS listener to use this TLS/SSL certificate. Use Server Name Identification and HTTP to HTTPS redirection on CloudFront is incorrect as this solution is no longer recommended. This setup was previously used as a workaround when DNSSEC signing was not supported natively yet in Amazon Route 53.

 

References:

https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/domain-configure-dnssec.html

https://docs.aws.amazon.com/acm/latest/userguide/acm-services.html

https://aws.amazon.com/about-aws/whats-new/2020/12/announcing-amazon-route-53-support-dnssec/

https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/using-https-viewers-to-cloudfront.html

 

Check out these AWS Cheat Sheets:

https://tutorialsdojo.com/amazon-route-53/

https://tutorialsdojo.com/amazon-cloudfront/

https://tutorialsdojo.com/aws-certificate-manager/


9. Question
Category: CSAP – Architecture Design and Implementation Built for the Cloud
A small company has several AWS accounts that are used by multiple teams. To centralize DNS record keeping and enable cross-account access to private DNS records, the company has created a private hosted zone in Amazon Route 53 on the main Account A. The new application and database servers are hosted on a VPC in Account B. The CNAME record set db.tutorialsdojo.com has been created for the Amazon RDS endpoint on the private hosted zone in Route 53.

Upon deployment, the application on the Amazon EC2 instances failed to start. The application logs indicate that the database endpoint db.turotialsdojo.com is not resolvable. However, the solutions architect can confirm that the Route 53 entry is configured correctly.

Which of the following options is the recommended solution for this issue? (Select TWO.)

On Account B, create a new private hosted zone in Route 53. Associate this zone to the private hosted zone in Account A to allow replication between the AWS accounts.
On Account B, associate the VPC to the private hosted zone in Account A. Delete the association authorization after the association is created.

Create custom AMI for the EC2 instances that have an updated /etc/resolv.conf file containing the RDS endpoint to private IP address mapping.
Create a VPC peering between the Account A VPC and Account B VPC. Configure the EC2 instances on Account B to use the DNS resolver IPs in Account A to resolve the RDS endpoint.
On Account A, create an authorization to associate its private hosted zone to the new VPC in Account B.
Incorrect
You can use the Amazon Route 53 console to associate more VPCs with a private hosted zone if you created the hosted zone and the VPCs by using the same AWS account. Additionally, you can associate a VPC from one account with a private hosted zone in a different account.

If you want to associate VPCs that you created by using one account with a private hosted zone that you created by using a different account, you first must authorize the association. In addition, you can’t use the AWS console either to authorize the association or associate the VPCs with the hosted zone.

To associate an Amazon VPC and a private hosted zone that you created with different AWS accounts, perform the following procedure:

Using the account that created the hosted zone, authorize the association of the VPC with the private hosted zone by using one of the following methods:
-AWS CLI – using the create-vpc-association-authorization in the AWS CLI

-AWS SDK or AWS Tools for Windows PowerShell

-Amazon Route 53 API – Using the CreateVPCAssociationAuthorization API

Note the following:

– If you want to associate multiple VPCs that you created with one account with a hosted zone that you created with a different account, you must submit one authorization request for each VPC.

– When you authorize the association, you must specify the hosted zone ID, so the private hosted zone must already exist.

– You can’t use the Route 53 console either to authorize the association of a VPC with a private hosted zone or to make the association.

Using the account that created the VPC, associate the VPC with the hosted zone. As with authorizing the association, you can use the AWS SDK, Tools for Windows PowerShell, the AWS CLI, or the Route 53 API.
Optional but recommended – Delete the authorization to associate the VPC with the hosted zone. Deleting the authorization does not affect the association, it just prevents you from reassociating the VPC with the hosted zone in the future. If you want to reassociate the VPC with the hosted zone, you’ll need to repeat steps 1 and 2 of this procedure.
route53_private_zone_share

Therefore, the correct answers are:

-On Account A, create an authorization to associate its private hosted zone to the new VPC in Account B.

-On Account B, associate the VPC to the private hosted zone in Account A. Delete the association authorization after the association is created.

The option that says: Create a VPC peering between the Account A VPC and Account B VPC. Configure the EC2 instances on Account B to use the DNS resolver IPs in Account A to resolve the RDS endpoint is incorrect. VPC peering alone does not enable DNS resolution of records in a private hosted zone associated with another VPC. The recommended solution is to authorize and associate the VPC in Account B with the private hosted zone in Account A.

The option that says: Create custom AMI for the EC2 instances that have an updated /etc/resolv.conf file containing the RDS endpoint to private IP address mapping.   is incorrect. Creating a static mapping of the RDS endpoint to a private IP address is not recommended. The internal private IPs of RDS instances may change over time.

The option that says: On Account B, create a new private hosted zone in Route 53. Associate this zone to the private hosted zone in Account A to allow replication between the AWS accounts is incorrect. This is not possible as you can’t have replication between Route 53 in separate accounts.

 

References:

https://aws.amazon.com/premiumsupport/knowledge-center/private-hosted-zone-different-account/

https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/hosted-zone-private-associate-vpcs.html

https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/hosted-zone-private-associate-vpcs-different-accounts.html

 

Check out the Amazon Route 53 Cheat Sheet:

https://tutorialsdojo.com/amazon-route-53/


10. Question
Category: CSAP – Cost-Optimized Architecture Design
A multinational consumer goods corporation uses AWS Organizations to consolidate billing across multiple AWS accounts for its various business units (BUs), namely Beauty Products, Baby Products, Health Products, and Home Care Products. A Solutions Architect from the Baby Products business unit has purchased 10 Reserved Instances (RIs) for a new supply chain application that will go live in three months. However, the Baby Products business unit does not want its RI discounts to be shared with the other business units.

Which of the following options is the most suitable solution for this scenario?

Remove the AWS account of the Baby products business unit from the AWS Organization.
Set the Reserved Instance (RI) sharing to private on the AWS account of the Baby products business unit.
Since the Baby product business unit is part of an AWS Organization, the Reserved Instances will always be shared across other member accounts. There is no way to disable this setting.
Turn off Reserved Instance (RI) discount sharing in the AWS Organizations management account for all member accounts in the Baby Products business unit.
Incorrect
For billing purposes, the consolidated billing feature of AWS Organizations treats all accounts in the organization as one account. This means that accounts in the organization can receive the hourly cost benefits of Reserved Instances purchased by other accounts. By default, RI discounts are shared across eligible member accounts. However, the management account can control Reserved Instance discount sharing through the Billing preferences page in the AWS Billing and Cost Management console.

Billing Preferences

The management account of an organization can turn off Reserved Instance (RI) discount sharing for specific member accounts. This prevents RI discounts from being shared between those accounts and other member accounts. The company can disable sharing for the accounts in the Baby Products business unit without removing them from AWS Organizations. However, turning off RI discount sharing may result in a higher monthly bill.

Hence, the correct answer is: Turn off Reserved Instance (RI) discount sharing in the AWS Organizations management account for all member accounts in the Baby Products business unit.

The option that says: Set the Reserved Instance (RI) sharing to private on the AWS account of the Baby Products business unit is incorrect because there is no “private” setting for RI discount sharing in the Billing and Cost Management console. The sharing preferences are managed through the AWS Organizations management account.

The option that says: Remove the AWS account of the Baby products business unit from the AWS Organization is incorrect because removing the account from AWS Organizations is unnecessary. The management account can disable RI discount sharing for the relevant member accounts while retaining consolidated billing.

The option that says: Since the Baby Products business unit is part of an AWS organization, Reserved Instances will always be shared across other member accounts. There is no way to disable this setting is incorrect because RI discount sharing can be disabled for specific member accounts through the Billing preferences in the management account.

 

References:

https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/ri-turn-off.html

https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/ri-turn-off-process.html

https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/billing-pref.html

 

Check out this AWS Billing and Cost Management Cheat Sheet:

https://tutorialsdojo.com/aws-billing-and-cost-management/


11. Question
Category: CSAP – Security, Compliance, and Governance
A company runs a sports web portal that covers the latest cricket news in Australia. To protect the public-facing endpoints from abusive scraping bots, the engineering team applies strict rate limits using AWS WAF. The solutions architect manages the main AWS account, which has resources in multiple AWS regions. The web portal is hosted on a fleet of on-demand Amazon EC2 instances and an Amazon RDS database, which are also deployed to other AWS regions. The IT Security Compliance Officer has given the solutions architect the task of developing a reliable and durable logging solution to track changes made to all EC2, IAM, and RDS resources in all AWS regions. The solution must ensure the integrity and confidentiality of the log data. The company already uses AWS Key Management Service to encrypt data at rest across its AWS environment.

Which of the following solutions would be the best option to choose?

Create a new trail in AWS CloudTrail with the global services option selected, and create one new Amazon S3 bucket to store the logs. Create IAM roles, S3 bucket policies, and enable Multi Factor Authentication (MFA) Delete on the S3 bucket storing your logs.
Create a new trail in AWS CloudTrail and assign it a new Amazon S3 bucket to store the logs. Configure AWS SNS to send delivery notifications to your management system. Secure the S3 bucket that stores your logs using IAM roles and S3 bucket policies.
Create a new trail in AWS CloudTrail with the global services option selected, and assign it an existing Amazon S3 bucket to store the logs. Create S3 ACLs and enable Multi-Factor Authentication (MFA) delete on the S3 bucket storing your logs.
Create three new AWS CloudTrail trails, each with its own Amazon S3 bucket to store the logs: one for the AWS Management console, one for AWS SDKs, and one for command-line tools. Then create IAM roles and S3 bucket policies for the S3 buckets storing your logs.
Incorrect
For most services, events are recorded in the region where the action occurred in its respective AWS CloudTrail. For global services such as AWS Identity and Access Management (IAM), AWS STS, Amazon CloudFront, and Route 53, events are delivered to any trail that includes global services (IncludeGlobalServiceEvents flag). AWS CloudTrail service should be your top choice for the scenarios where the application is tracking the changes made by any AWS service, resource, or API.

CloudTrail logging events from various AWS services and securely storing them in an S3 bucket using IAM roles and policies
AWS Identity and Access Management (IAM) is integrated with AWS CloudTrail, a service that logs AWS events made by or on behalf of your AWS account. CloudTrail logs AWS API calls and also AWS sign-in events, and collects this event information in files that are delivered to Amazon S3 buckets.

Hence, the correct answer is: Create a new trail in AWS CloudTrail with the global services option selected, and create one new Amazon S3 bucket to store the logs. Create IAM roles, S3 bucket policies, and enable Multi Factor Authentication (MFA) Delete on the S3 bucket storing your logs. It uses AWS CloudTrail with the (includeGlobalServiceEvents flag) Global Option enabled, a single new S3 bucket, and IAM Roles so that it has confidentiality, and MFA on Delete on the S3 bucket so that it maintains data integrity.

The option that says: Create a new trail in AWS CloudTrail with the global services option selected, and assign it an existing Amazon S3 bucket to store the logs. Create S3 ACLs and enable Multi-Factor Authentication (MFA) delete on the S3 bucket storing your logs is incorrect. As an existing S3 bucket is used, it may already be accessible by the user, simply not maintaining confidentiality, and it is not using IAM roles.

The option that says: Create three new AWS CloudTrail trails, each with its own Amazon S3 bucket to store the logs: one for the AWS Management console, one for AWS SDKs, and one for command-line tools. Then create IAM roles and S3 bucket policies for the S3 buckets storing your logs is incorrect. Although it uses AWS CloudTrail, the Global Option is not enabled, and three S3 buckets are not needed.

The option that says: Create a new trail in AWS CloudTrail and assign it a new Amazon S3 bucket to store the logs. Configure AWS SNS to send delivery notifications to your management system. Secure the S3 bucket that stores your logs using IAM roles and S3 bucket policies is incorrect. Although it uses AWS CloudTrail, the Global Option is not just enabled.

References:

https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-concepts.html#cloudtrail-concepts-global-service-events

https://docs.aws.amazon.com/IAM/latest/UserGuide/cloudtrail-integration.html

 

Check out these AWS CloudTrail and IAM Cheat Sheets:

https://tutorialsdojo.com/aws-cloudtrail/

https://tutorialsdojo.com/aws-identity-and-access-management-iam/


12. Question
Category: CSAP – Architecture Design and Implementation Built for the Cloud
A company develops Docker containers to host web applications in its on-premises data center. The company utilizes Amazon ECR image scanning to automatically identify software vulnerabilities in its container registries. The company wants to migrate its workload to the cloud and use AWS Fargate. The solutions architect has created the necessary task definition and service for the Fargate cluster. For security requirements, the cluster is placed on a private subnet in the VPC that has no direct connection outside of the VPC. The following error is received when trying to launch the Fargate task:

CannotPullContainerError: API error (500): Get https://111122223333.dkr.ecr.us-east-1.amazonaws.com/v2/: net/http: request canceled while waiting for connection

Which of the following options should be able to fix this issue?

Update the Fargate task definition and set the auto-assign public IP option to DISABLED. Launch a NAT gateway on the public subnet of the VPC and update the route table of the private subnet to route requests to the Internet.
Update the Fargate task definition and set the auto-assign public IP option to ENABLED. Create a gateway VPC endpoint for ECR. Update the route table to allow Fargate to pull images on ECR via the endpoint.
Update the Fargate task definition and set the auto-assign public IP option to DISABLED. Launch a NAT gateway on the private subnet of the VPC and update the route table of the private subnet to route requests to the Internet.

This is a limitation of the “awsvpc” network mode. Update the Fargate definition to use the “bridge” network mode instead to allow connections to the Internet.
Incorrect
AWS Fargate is a serverless compute engine for containers that works with both Amazon Elastic Container Service (ECS) and Amazon Elastic Kubernetes Service (EKS). Fargate removes the need to provision and manage servers, lets you specify and pay for resources per application, and improves security through application isolation by design.

Fargate allocates the right amount of compute resources, eliminating the need to choose instances and scale cluster capacity. You only pay for the resources required to run your containers, so there is no over-provisioning and paying for additional servers. Fargate runs each task or pod in its own kernel, providing the tasks and pods with their own isolated compute environment.

Workflow diagram comparing container management with and without AWS Fargate

The CannotPullContainer error (500) is caused by the Connection timed out when connecting to Amazon ECR. This indicates that when creating a task, the container image specified could not be retrieved.

When a Fargate task is launched, its elastic network interface requires a route to the Internet to pull container images. If you receive an error similar to the following when launching a task, it is because a route to the Internet does not exist:

CannotPullContainerError: API error (500): Get https://111122223333.dkr.ecr.us-east-1.amazonaws.com/v2/: net/http: request canceled while waiting for connection"

To resolve this issue, you can:

– For tasks in public subnets, specify ENABLED for Auto-assign public IP when launching the task.

– For tasks in private subnets, specify DISABLED for Auto-assign public IP when launching the task, and configure a NAT gateway in your VPC to route requests to the Internet.

Hence, the correct answer is: Update the Fargate task definition and set the auto-assign public IP option to DISABLED. Launch a NAT gateway on the public subnet of the VPC and update the route table of the private subnet to route requests to the Internet. The NAT gateway in the public subnet should have a public IP address and a route to the Internet Gateway. The tasks in the private subnet will send Internet traffic to the NAT gateway to be able to pull the images from Amazon Elastic Container Registry.

The option that says: Update the Fargate task definition and set the auto-assign public IP option to ENABLED. Create a gateway VPC endpoint for Amazon ECR. Update the route table to allow Fargate to pull images on ECR via the endpoin is incorrect. Since the Fargate tasks are on a private subnet, you don’t need to enable the auto-assign public IP option. Additionally, you should use an interface VPC endpoint, not a gateway VPC endpoint.

The option that says: Update the Fargate task definition and set the auto-assign public IP option to DISABLED. Launch a NAT gateway on the private subnet of the VPC and update the route table of the private subnet to route requests to the Internet is incorrect. The NAT gateway should be placed in a public subnet because it needs a Public IP address and a direct route to the Internet Gateway (IGW). If it is placed on a private subnet, it will have the same routing limitation as those resources in the private subnet.

The option that says: This is a limitation of the “awsvpc” network mode. Update the Fargate definition to use the “bridge” network mode instead to allow connections to the Internet is incorrect. AWS Fargate only supports the “awsvpc” network mode. Each task is allocated its own elastic network interface (ENI) that is used for communication inside the VPC.

 

References:

https://docs.aws.amazon.com/AmazonECS/latest/developerguide/task_cannot_pull_image.html

https://aws.amazon.com/premiumsupport/knowledge-center/ecs-pull-container-api-error-ecr/

https://docs.aws.amazon.com/vpc/latest/privatelink/vpce-interface.html

 

Check out this AWS Fargate Cheat Sheet:

https://tutorialsdojo.com/aws-fargate/


13. Question
Category: CSAP – Architecture Design and Implementation Built for the Cloud
An innovative Business Process Outsourcing (BPO) startup is planning to launch a scalable and cost-effective call center system using AWS. The startup currently uses Amazon AppFlow to synchronize customer records from its CRM platform into Amazon S3 for reporting and analytics. The proposed system should be able to receive inbound calls from thousands of customers and provide automated contact flows.

Callers must be able to perform basic tasks, such as changing passwords or checking account balances, without speaking to a call center agent. The system must also provide advanced deep learning capabilities, including automatic speech recognition (ASR) and natural language understanding (NLU), to deliver natural conversational interactions. Additionally, the solution must query other business applications and return relevant information to callers. The startup already uses an AWS Step Functions state machine to orchestrate backend processes across multiple business applications.

Which of the following is the MOST suitable solution that the Solutions Architect should implement?

Set up a cloud-based contact center using the Amazon Connect service. Create a conversational chatbot using Amazon Comprehend with automatic speech recognition and natural language understanding to recognize the intent of the caller then integrate it with Amazon Connect. Connect the solution to various business applications and other internal systems using AWS Lambda functions.
Set up a cloud-based contact center using the Amazon Connect service. Create a conversational chatbot using Amazon Lex with automatic speech recognition and natural language understanding to recognize the intent of the caller then integrate it with Amazon Connect. Connect the solution to various business applications and other internal systems using AWS Lambda functions.
Set up a cloud-based contact center using the AWS Elemental MediaConnect service. Create a conversational chatbot using Amazon Polly with automatic speech recognition and natural language understanding to recognize the intent of the caller then integrate it with AWS Elemental MediaConnect. Connect the solution to various business applications and other internal systems using AWS Lambda functions.
Set up a cloud-based contact center using Amazon Connect. Configure Amazon Bedrock Knowledge Bases to retrieve customer support information and generate responses to common inquiries. Use keypad-based IVR menus to identify customer requests and invoke AWS Lambda functions to retrieve relevant information from business applications.
Incorrect
Amazon Connect provides a seamless omnichannel experience through a single unified contact center for voice and chat. Contact center agents and managers don’t have to learn multiple tools because Amazon Connect has the same contact routing, queuing, analytics, and management tools in a single UI across voice, web chat, and mobile chat.

Amazon Lex is a service for building conversational interfaces into any application using voice and text. Amazon Lex provides the advanced deep learning functionalities of automatic speech recognition (ASR) for converting speech to text and natural language understanding (NLU) to recognize the intent of the text, enabling you to build applications with highly engaging user experiences and lifelike conversational interactions. With Amazon Lex, the same deep learning technologies that power Amazon Alexa are now available to any developer, enabling you to quickly and easily build sophisticated, natural language conversational bots (“chatbots”).

Automated appointment rescheduling flow using Amazon Connect, Amazon Lex, and AWS Lambda

Contact flows define the experience your customers have when they interact with your contact center. These are similar in concept to Interactive Voice Response (IVR). Contact flows are comprised of blocks, with each block defining a step or interaction in your contact center. For example, there are blocks to play a prompt, get input from a customer, branch based on customer input, or invoke an AWS Lambda function or an Amazon Lex bot.

By using an Amazon Lex chatbot in your Amazon Connect call center, callers can perform tasks such as changing a password, requesting a balance on an account, or scheduling an appointment without needing to speak to an agent. These chatbots use automatic speech recognition and natural language understanding to recognize the intent of the caller. They are able to recognize human speech at an optimal (8 kHz) telephony audio sampling rate and understand the caller’s intent without requiring the caller to speak in specific phrases. Amazon Lex uses AWS Lambda functions to query your business applications, provide information back to callers, and make updates as requested. Amazon Lex chatbots also maintain context and manage the dialogue, dynamically adjusting responses based on the conversation.

Hence, the correct answer is: Set up a cloud-based contact center using the Amazon Connect. Create a conversational chatbot using Amazon Lex with automatic speech recognition and natural language understanding to recognize the intent of the caller then integrate it with Amazon Connect. Connect the solution to various business applications and other internal systems using AWS Lambda functions.

The option that says: Set up a cloud-based contact center using Amazon Connect. Configure Amazon Bedrock Knowledge Bases to retrieve customer support information and generate responses to common inquiries. Use keypad-based IVR menus to identify customer requests and invoke AWS Lambda functions to retrieve relevant information from business applications is incorrect because the solution relies primarily on keypad-based IVR menus rather than natural voice interactions. Although Amazon Bedrock Knowledge Bases can retrieve relevant information to support AI-generated responses, it does not independently provide automatic speech recognition (ASR) or natural language understanding (NLU) for conversational interactions.

The option that says: Set up a cloud-based contact center using the AWS Elemental MediaConnect. Create a conversational chatbot using Amazon Polly with automatic speech recognition and natural language understanding to recognize the intent of the caller then integrate it with Elemental MediaConnect. Connect the solution to various business applications and other internal systems using AWS Lambda functions is incorrect because AWS Elemental MediaConnect is just a high-quality transport service for live video. You have to use Amazon Connect instead to set up your cloud-based contact center. And although Amazon Polly is a machine learning service, it is quite limited as it just turns text into lifelike speech that allows you to create applications that talk and build entirely new categories of speech-enabled products. A more suitable service to use here is Amazon Lex.

The option that says: Set up a cloud-based contact center using the Amazon Connect. Create a conversational chatbot using Amazon Comprehend with automatic speech recognition and natural language understanding to recognize the intent of the caller then integrate it with Amazon Connect. Connect the solution to various business applications and other internal systems using AWS Lambda functions is incorrect because Amazon Comprehend is used to derive and understand valuable insights from text within documents. It doesn’t have automatic speech recognition (ASR) for converting speech to text, nor natural language understanding (NLU). You have to use Amazon Lex for this scenario

 

References:

https://aws.amazon.com/connect/

https://aws.amazon.com/lex/

https://aws.amazon.com/blogs/contact-center/easily-set-up-interactive-messages-for-your-amazon-connect-chatbot/

https://docs.aws.amazon.com/connect/latest/adminguide/connect-lambda-functions.html

 

Check out this Amazon Lex Cheat Sheet:

https://tutorialsdojo.com/amazon-lex/


14. Question
Category: CSAP – Operational Excellence and Automation
An enterprise runs its CMS application on an Auto Scaling group of Amazon EC2 instances behind an Application Load Balancer. The instances are placed on private subnets while the ALB is placed on public subnets. As part of best practices, the AWS Systems Manager Agent is installed on the instances and the AWS Systems Manager Session Manager is used to login into the instances. The EC2 instances send application logs to Amazon CloudWatch Logs.

Upon the deployment of the new application version, the new instances are being marked as unhealthy by the ALB and are being replaced by the Auto Scaling group. For troubleshooting, the solutions architect tries to log in on the unhealthy instances but the instances are getting terminated. The collected logs on CloudWatch Logs do not show definitive errors in the application.

Which of the following options is the quickest way for the solutions architect to troubleshoot the problem?

Update the application log setting to have more verbose logging to capture more application logs. Ensure that the Amazon CloudWatch agent is installed and running on the instances.
Go to the Auto Scaling Groups section in the AWS console and suspend the “Terminate” process for the ASG. Log in to one of the unhealthy instances using AWS Systems Manager Session Manager.
Create a temporary Amazon EC2 instance and deploy the new application version. Login to the EC2 instance using the SSH key. Add the instance to the Application Load Balancer to inspect application logs in real-time.
Select one of the new Amazon EC2 instances and enable EC2 instance termination protection. Gain access to the unhealthy instance using the AWS Systems Manager Session Manager.
Incorrect
An Auto Scaling group contains a collection of EC2 instances that are treated as a logical grouping for the purposes of automatic scaling and management. An Auto Scaling group also lets you use Amazon EC2 Auto Scaling features such as health check replacements and scaling policies. Both maintaining the number of instances in an Auto Scaling group and automatic scaling are the core functionality of the Amazon EC2 Auto Scaling service.

An Auto Scaling group starts by launching enough instances to meet its desired capacity. It maintains this number of instances by performing periodic health checks on the instances in the group. The Auto Scaling group continues to maintain a fixed number of instances even if an instance becomes unhealthy.

You can suspend and then resume one or more of the processes for your Auto Scaling group. You might want to do this, for example, so that you can investigate a configuration issue that is causing the process to fail or to prevent Amazon EC2 Auto Scaling from marking instances unhealthy and replacing them while you are making changes to your Auto Scaling group.



Session Manager is a fully managed AWS Systems Manager capability. With Session Manager, you can manage your Amazon Elastic Compute Cloud (Amazon EC2) instances, edge devices, and on-premises servers and virtual machines (VMs). You can use either an interactive one-click browser-based shell or the AWS Command Line Interface (AWS CLI). Session Manager provides secure and auditable node management without the need to open inbound ports, maintain bastion hosts, or manage SSH keys.

Therefore, the correct answer is: Go to the Auto Scaling Groups section in the AWS console and suspend the “Terminate” process for the ASG. Log in to one of the unhealthy instances using AWS Systems Manager Session Manager. This will stop the Auto Scaling group from terminating the EC2 instances, thus, giving you enough time to log in and troubleshoot the issue.

The option that says: Update the application log setting to have more verbose logging to capture more application logs. Ensure that the Amazon CloudWatch agent is installed and running on the instances is incorrect. This is possible however, this will not solve the problem of terminating EC2 instances. It is possible that the EC2 instances are terminated even before they start sending logs to CloudWatch logs.

The option that says: Select one of the new Amazon EC2 instances and enable EC2 instance termination protection. Gain access to the unhealthy instance using the AWS Systems Manager Session Manager is incorrect. Even if the EC2 instance protection is enabled, the ASG has the ability to terminate an EC2 instance that it has created. You should suspend the “Terminate” process of the ASG instead.

The option that says: Create a temporary Amazon EC2 instance and deploy the new application version. Login to the EC2 instance using the SSH key. Add the instance to the Application Load Balancer to inspect application logs in real-time is incorrect. This is possible, but it takes a log of steps and is not the quickest solution.

 

References:

https://docs.aws.amazon.com/autoscaling/ec2/userguide/as-suspend-resume-processes.html

https://docs.aws.amazon.com/autoscaling/ec2/userguide/auto-scaling-groups.html

https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager.html

 

Check out these AWS Systems Manager and AWS Auto Scaling Cheat Sheets:

https://tutorialsdojo.com/aws-systems-manager/

https://tutorialsdojo.com/aws-auto-scaling/


15. Question
Category: CSAP – Architecture Design and Implementation Built for the Cloud
A tech company plans to host a website using an Amazon S3 bucket. The solutions architect created a new S3 bucket called “www.tutorialsdojo.com” in the us-west-2 AWS region, enabled static website hosting, and uploaded the static web content files, including the index.html file. The custom domain www.tutorialsdojo.com was registered in Amazon Route 53 and associated with the S3 bucket. The next day, a new Route 53 Alias record set was created, which points to the S3 website endpoint: http://www.tutorialsdojo.com.s3-website-us-west-2.amazonaws.com. Upon testing, users cannot see any content on the bucket. Both the domains tutorialsdojo.com and www.tutorialsdojo.com do not work properly.

Which of the following is the MOST likely cause of this issue that the Architect should fix?

Route 53 is still propagating the domain name changes. Wait for another 12 hours and then try again.
The S3 bucket does not have public read access, which blocks website visitors from seeing the content.
The site does not work because you have not set a value for the error.html file, which is a required step.

The site will not work because the URL does not include a file name at the end. This means that you need to use this URL instead: www.tutorialsdojo.com/index.html
Incorrect
You can host a static website on Amazon Simple Storage Service (Amazon S3). On a static website, individual webpages include static content. They might also contain client-side scripts. To host a static website, you configure an Amazon S3 bucket for website hosting, and then upload your website content to the bucket. This bucket must have public read access. It is intentional that everyone in the world will have read access to this bucket.

Amazon Route 53

When you configure an Amazon S3 bucket for website hosting, you must give the bucket the same name as the record that you want to use to route traffic to the bucket. For example, if you want to route traffic for example.com to an S3 bucket that is configured for website hosting, the name of the bucket must be example.com.

If you want to route traffic to an S3 bucket that is configured for website hosting but the name of the bucket doesn’t appear in the Alias Target list in the Amazon Route 53 console, check the following:

– The name of the bucket exactly matches the name of the record, such as tutorialsdojo.com or www.tutorialsdojo.com.

– The S3 bucket is correctly configured for website hosting.

In this scenario, the static S3 website does not work because the bucket does not have a public read access.

Therefore, the correct answer is: The S3 bucket does not have public read access, which blocks website visitors from seeing the content. This is the root cause of why the static S3 website is inaccessible.

The option that says: The site does not work because you have not set a value for the error.html file, which is a required step is incorrect because the error.html is not typically required and won’t affect the availability of the static S3 website.

The option that says: The site will not work because the URL does not include a file name at the end. This means that you need to use this URL instead: www.tutorialsdojo.com/index.html is incorrect because it is not required to manually append the exact filename in S3.

The option that says: Route 53 is still propagating the domain name changes. Wait for another 12 hours and then try again is incorrect because Route 53 domain name propagation does not take that long. Remember that Amazon Route 53 is primarily designed to propagate updates you make to your DNS records to its worldwide network of authoritative DNS servers within 60 seconds under normal conditions.

 

References:

https://docs.aws.amazon.com/AmazonS3/latest/dev/WebsiteHosting.html

https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/RoutingToS3Bucket.html

https://docs.aws.amazon.com/AmazonS3/latest/userguide/website-hosting-custom-domain-walkthrough.html

 

Check out this Amazon S3 Cheat Sheet:

https://tutorialsdojo.com/amazon-s3/


16. Question
Category: CSAP – Security, Compliance, and Governance
A media company hosts its entire infrastructure on the AWS cloud. There is a requirement to copy information to or from the shared resources from another AWS account. The solutions architect has to provide the other account access to several AWS resources, such as Amazon S3, AWS KMS, and Amazon OpenSearch Service, in the form of a list of AWS account ID numbers. In addition, the user in the other account should still work in the trusted account, and there is no need to give up the user permissions in place of the role permissions. The solutions architect must also set up a solution that continuously assesses, audits, and monitors the policy configurations.

Which of the following is the MOST suitable type of policy that should be used in this scenario?

Set up cross-account access with a resource-based Policy. Use AWS Config rules to periodically audit changes to the IAM policy and monitor the compliance of the configuration.
Set up cross-account access with a user-based policy configuration. Use AWS Config rules to periodically audit changes to the IAM policy and monitor the compliance of the configuration.
Set up a service-linked role with an identity-based policy. Use AWS Systems Manager rules to periodically audit changes to the IAM policy and monitor the compliance of the configuration.
Set up a service-linked role with a service control policy. Use AWS Systems Manager rules to periodically audit changes to the IAM policy and monitor the compliance of the configuration.
Incorrect
For some AWS services, you can grant cross-account access to your resources. To do this, you attach a policy directly to the resource that you want to share, instead of using a role as a proxy. The resource that you want to share must support resource-based policies. Unlike a user-based policy, a resource-based policy specifies who (in the form of a list of AWS account ID numbers) can access that resource.

Cross-account access with a resource-based policy has some advantages over a role. With a resource that is accessed through a resource-based policy, the user still works in the trusted account and does not have to give up his or her user permissions in place of the role permissions. In other words, the user continues to have access to resources in the trusted account at the same time as he or she has access to the resource in the trusting account. This is useful for tasks such as copying information to or from the shared resource in the other account.

AWS Config rules

AWS Config is a service that enables you to assess, audit, and evaluate the configurations of your AWS resources. Config continuously monitors and records your AWS resource configurations and allows you to automate the evaluation of recorded configurations against desired configurations.

Hence, the correct answer is: Set up cross-account access with a resource-based Policy. Use AWS Config rules to periodically audit changes to the IAM policy and monitor the compliance of the configuration.

The option that says: Set up cross-account access with a user-based policy. configuration. Use AWS Config rules to periodically audit changes to the IAM policy and monitor the compliance of the configuration is incorrect because a user-based policy only maps the access to a certain IAM user and not to a certain AWS resource.

The option that says: Set up a service-linked role with an identity-based policy. Use AWS Systems Manager rules to periodically audit changes to the IAM policy and monitor the compliance of the configuration is incorrect because a service-linked role is just a unique type of IAM role that is linked directly to an AWS service. In addition, it is the AWS Config service, and not the AWS Systems Manager, that enables you to assess, audit, and evaluate the configurations of your AWS resources.

The option that says: Set up a service-linked role with a service control policy. Use AWS Systems Manager rules to periodically audit changes to the IAM policy and monitor the compliance of the configuration is incorrect because a service control policy is primarily used in AWS Organizations and not for cross-account access. Service-linked roles are predefined by the service and include all the permissions that the service requires to call other AWS services on your behalf. This is not suitable for providing access to your resources to other AWS accounts, unlike cross-account access. You should also use AWS Config, and not AWS Systems Manager, to periodically audit changes to the IAM policy.

 

References:

https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_compare-resource-policies.html

https://aws.amazon.com/config/

 

Check out this AWS Config Cheat Sheet:

https://tutorialsdojo.com/aws-config/


17. Question
Category: CSAP – Resilience, Migration, and Business Continuity
A company is planning to build its new customer relationship management (CRM) portal in AWS. The application architecture will use containerized microservices hosted on an Amazon ECS cluster. A Solutions Architect has been tasked with setting up the architecture and complying with the AWS security best practice of granting the least privilege. The architecture should also support security groups and standard network monitoring tools at the container level to comply with the company’s strict IT security policies.

Which of the following provides the MOST secure configuration for the CRM portal?


Use the awsvpc network mode in the task definition in your ECS Cluster. Attach security groups to the ECS tasks then pass IAM credentials into the container at launch time to access other AWS resources.

Use the bridge network mode in the task definition in your ECS Cluster. Attach security groups to Amazon EC2 instances then use IAM roles for EC2 instances to access other resources.

Use the awsvpc network mode in the task definition in your ECS Cluster. Attach security groups to the ECS tasks then use IAM roles for tasks to access other resources.

Use the host network mode in the task definition in the ECS cluster. Attach security groups to the underlying Amazon EC2 instances and configure IAM roles for tasks to access other AWS resources.
Incorrect
Task definitions are split into separate parts: the task family, the IAM task role, the network mode, container definitions, volumes, task placement constraints, and launch types. The family and container definitions are required in a task definition, while the task role, network mode, volumes, task placement constraints, and launch type are optional.

You can configure various Docker networking modes that will be used by containers in your ECS task. The valid values are none, bridge, awsvpc, and host. The default Docker network mode is bridge.

With IAM roles for Amazon ECS tasks, you can specify an IAM role that can be used by the containers in a task. Applications must sign their AWS API requests with AWS credentials, and this feature provides a strategy for managing credentials for your applications to use, similar to the way that Amazon EC2 instance profiles provide credentials to EC2 instances. Instead of creating and distributing your AWS credentials to the containers or using the EC2 instance’s role, you can associate an IAM role with an ECS task definition or RunTask API operation. The applications in the task’s containers can then use the AWS SDK or CLI to make API requests to authorized AWS services.

Amazon ECS task definition

If the network mode is set to none, the task’s containers do not have external connectivity, and port mappings can’t be specified in the container definition.

If the network mode is bridge, the task utilizes Docker’s built-in virtual network which runs inside each container instance.

If the network mode is host, the task bypasses Docker’s built-in virtual network and maps container ports directly to the EC2 instance’s network interface. In this mode, you can’t run multiple instantiations of the same task on a single container instance when port mappings are used.

If the network mode is awsvpc, the task is allocated an elastic network interface, and you must specify a NetworkConfiguration when you create a service or run a task with the task definition. When you use this network mode in your task definitions, every task that is launched from that task definition gets its own elastic network interface (ENI) and a primary private IP address. The task networking feature simplifies container networking and gives you more control over how containerized applications communicate with each other and other services within your VPCs.

Task networking also provides greater security for your containers by allowing you to use security groups and network monitoring tools at a more granular level within your tasks. Because each task gets its own ENI, you can also take advantage of other Amazon EC2 networking features like VPC Flow Logs so that you can monitor traffic to and from your tasks. Additionally, containers that belong to the same task can communicate over the localhost  A task can only have one ENI associated with it at a given time.

Hence, the correct answer is: Use the awsvpc network mode in the task definition in your ECS Cluster. Attach security groups to the ECS tasks then use IAM roles for tasks to access other resources.

The option that says: Use the bridge network mode in the task definition in your ECS Cluster. Attach security groups to Amazon EC2 instances then use IAM roles for EC2 instances to access other resources is incorrect because you won’t be able to attach security groups to your ECS tasks using this network mode type. This will only use Docker’s built-in virtual network, which runs inside each container instance. You have to primarily use the awsvpc network mode instead to allow you to use security groups and network monitoring tools at a more granular level within your tasks. Moreover, if you are using the awsvpc network mode, you should attach the security group to the ECS task and not to the EC2 instance.

The option that says: Use the host network mode in the task definition in the ECS cluster. Attach security groups to the underlying Amazon EC2 instances and configure IAM roles for tasks to access other AWS resources is incorrect because although IAM roles for tasks support least-privilege access, the host network mode does not provide task-level network isolation. Security groups are still applied only to the EC2 instances, not to individual containers or tasks.

The option that says: Use the awsvpc network mode in the task definition in your ECS Cluster. Attach security groups to the ECS tasks then pass IAM credentials into the container at launch time to access other AWS resources is incorrect. Although it uses the correct network mode, you have to use an IAM Role instead. It is a security risk to pass the IAM credentials into the container, as they could be potentially exposed.

 

References:

https://docs.aws.amazon.com/AmazonECS/latest/developerguide/task-networking.html

https://docs.aws.amazon.com/AmazonECS/latest/developerguide/task_definition_parameters.html#network_mode

 

Check out this Amazon ECS Cheat Sheet:

https://tutorialsdojo.com/amazon-elastic-container-service-amazon-ecs/


18. Question
Category: CSAP – Security, Compliance, and Governance
A global e-commerce company operates an online marketplace using Amazon EC2, Amazon DynamoDB, Amazon S3, and Amazon CloudFront. During checkout, customers submit sensitive credit card information through HTTPS POST requests. A recent Payment Card Industry Data Security Standard (PCI DSS) assessment identified insufficient protection of payment information within the application’s processing components. The security team requires sensitive payment fields to remain encrypted throughout the application stack and be accessible only to authorized payment-processing components.

The company also wants to improve the CloudFront cache hit ratio by serving more frequently accessed static content directly from edge locations instead of forwarding requests to the origin servers.

Which solution will meet these requirements?


Configure the CloudFront distribution to enforce secure end-to-end connections to origin servers by using HTTPS and field-level encryption. Configure your origin to add a Cache-Control max-age directive to your objects, and specify the longest practical value for max-age to increase your cache hit ratio.

Configure the CloudFront distribution to use Signed URLs. Configure your origin to add a Cache-Control max-age directive to your objects, and specify the longest practical value for max-age to increase your cache hit ratio.

Create an origin access control (OAC) and add it to the CloudFront distribution. Configure your origin to add User-Agent and Host headers to your objects to increase your cache hit ratio.

Add a custom SSL in the CloudFront distribution. Configure your origin to add User-Agent and Host headers to your objects to increase your cache hit ratio.
Incorrect
Field-level encryption adds an additional layer of security, along with HTTPS, that lets you protect specific data throughout system processing so that only certain applications can see it. Field-level encryption allows you to securely upload user-submitted sensitive information to your web servers. The sensitive information provided by your clients is encrypted at the edge closer to the user and remains encrypted throughout your entire application stack, ensuring that only applications that need the data—and have the credentials to decrypt it—are able to do so.

Amazon Cloudfront Encryption

To use field-level encryption, you configure your CloudFront distribution to specify the set of fields in POST requests that you want to be encrypted, and the public key to use to encrypt them. You can encrypt up to 10 data fields in a request.

Hence, the correct answer is: Configure the CloudFront distribution to enforce secure end-to-end connections to origin servers by using HTTPS and field-level encryption. Configure your origin to add a Cache-Control max-age directive to your objects, and specify the longest practical value for max-age to increase your cache hit ratio.

You can improve performance by increasing the proportion of your viewer requests that are served from CloudFront edge caches instead of going to your origin servers for content; that is, by improving the cache hit ratio for your distribution. To increase your cache hit ratio, you can configure your origin to add a Cache-Control max-age directive to your objects, and specify the longest practical value for max-age. The shorter the cache duration, the more frequently CloudFront forwards another request to your origin to determine whether the object has changed and, if so, to get the latest version.

The option that says: Add a custom SSL in the CloudFront distribution. Configure your origin to add User-Agent and Host headers to your objects to increase your cache hit ratio is incorrect. Although it provides secure end-to-end connections to origin servers, it is better to add field-level encryption to protect credit card information.

The option that says: Configure the CloudFront distribution to use Signed URLs. Configure your origin to add a Cache-Control max-age directive to your objects, and specify the longest practical value for max-age to increase your cache hit ratio is incorrect because a Signed URL provides a way to distribute private content but it doesn’t encrypt the sensitive credit card information.

The option that says: Create an Origin Access Control (OAC) and add it to the CloudFront distribution. Configure your origin to add User-Agent and Host headers to your objects to increase your cache hit ratio is incorrect because while OAC is a new feature that enables CloudFront customers to easily secure their S3 origins by permitting only designated CloudFront distributions to access their S3 bucket, OAC is mainly used to restrict access to objects in S3 bucket, but not provide encryption to specific fields.

 

References:

https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/field-level-encryption.html#field-level-encryption-setting-up

https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/cache-hit-ratio.html

https://aws.amazon.com/about-aws/whats-new/2022/08/amazon-cloudfront-origin-access-control/

 

Check out this Amazon CloudFront Cheat Sheet:

https://tutorialsdojo.com/amazon-cloudfront/

 

Tutorials Dojo’s AWS Certified Solutions Architect Professional Exam Study Guide:

https://tutorialsdojo.com/aws-certified-solutions-architect-professional/


19. Question
Category: CSAP – Cost-Optimized Architecture Design
A company is modernizing its on-premises system by migrating it to AWS. The system will be hosted on Amazon EC2 instances managed by Amazon Elastic Kubernetes Service (Amazon EKS) and use Amazon RDS for MySQL as the database. The system has predictable schedules of high usage, especially during sales events and holiday seasons. A recent cost‑optimization review using the AWS Well‑Architected Tool highlighted the strict need to minimize compute costs during peak-demand surges.

What pricing options should the company consider when selecting the MOST cost-optimized solution?

Purchase Standard Reserved Instances for the EC2 nodes of the EKS cluster to be used for regular traffic. Scale the node cluster with Dedicated Instances during peak demands. Handle the predicted database load with a 1-year All Upfront Reserved Instance.
Purchase Compute Savings Plans for the EC2 nodes of the EKS cluster to be used for regular traffic. Scale the node cluster with Spot instances during peak demands. Handle the predicted database load with a 1-year All Upfront Reserved Instance and vertically scale up the DB instance on scheduled high usage.
Acquire EC2 Instance Savings Plans for the EC2 nodes of the EKS cluster to be used for regular traffic. Scale the node cluster with On-Demand Instances during peak demands. Handle the predicted database load with a 1-year Partial Upfront Reserved Instance and vertically scale up the DB instance on scheduled high usage.
Acquire Compute Savings Plans for the EC2 nodes of the EKS cluster to be used for regular traffic. Scale the node cluster with On-Demand Capacity Reservations during peak demands. Handle the predicted database load with a 1-year No Upfront Reserved Instance and increase database read replicas on scheduled high usage.
Incorrect
AWS offers multiple purchasing options such as Savings Plans, Reserved Instances, and Spot Instances to allow customers to optimize their workloads in terms of cost. There are also multiple services that can be used when monitoring usage and cost to help in this analysis, such as AWS Pricing Calculator, AWS Cost Explorer, and AWS Budgets.

For EC2 usage, EC2 Instance Savings Plans offer the highest savings (up to 72%) and are applied to a specific instance within a chosen region. Compute Savings Plans offer slightly lower savings (up to 66%) but provide more flexibility as they apply to any instance family and can cover usage across different services like EC2, Fargate, and Lambda. For use cases when there is an increase in load during certain periods, Spot instances can be a cost-effective solution. These instances provide flexibility and allow using spare EC2 capacity at a significant discount.

AWS Savings Plans Breakdown

For the database instance, paying for an entire Reserved Instance term (1 year) with an upfront payment provides a large discount compared with other payment options. Since the usage is predictable, database sizing can also be planned beforehand. Vertical scaling, or scaling up, adds resources to a server. This is an effective way to handle high traffic during sales events and holiday seasons. Scaling up the database can be scheduled to handle the increased load.

Hence, the correct answer is: Purchase Compute Savings Plans for the EC2 nodes of the EKS cluster to be used for regular traffic. Scale the node cluster with Spot instances during peak demands. Handle the predicted database load with a 1-year All Upfront Reserved Instance and vertically scale up the DB instance on scheduled high usage.

The option that says: Acquire EC2 Instance Savings Plans for the EC2 nodes of the EKS cluster to be used for regular traffic. Scale the node cluster with On-Demand Instances during peak demands. Handle the predicted database load with a 1-year Partial Upfront Reserved Instance and vertically scale up the DB instance on scheduled high usage is incorrect. While EC2 Instance Savings Plans do offer a discount over On-Demand pricing, these only apply to a specific instance family and will limit the flexibility of changing instance types. This option suggests scaling with On-Demand Instances, which are more expensive than Spot instances. Moreover, using a 1-year Partial Upfront Reserved Instance for the database can offer some cost savings, but not as much savings as an All Upfront Reserved Instance.

The option that says: Acquire Compute Savings Plans for the EC2 nodes of the EKS cluster to be used for regular traffic. Scale the node cluster with On-Demand Capacity Reservations during peak demands. Handle the predicted database load with a 1-year No Upfront Reserved Instance and increase database read replicas on scheduled high usage is incorrect. Using On-Demand Capacity Reservations to handle increased load ensures the required capacity is available when needed, but this does not just provide any cost savings. Moreover, using No-Upfront Reserved Instances for the database offers a smaller discount than an Upfront payment.

The option that says: Purchase Standard Reserved Instances for the EC2 nodes of the EKS cluster to be used for regular traffic. Scale the node cluster with Dedicated Instances during peak demands. Handle the predicted database load with a 1-year All Upfront Reserved Instance is incorrect. Dedicated Instances run on hardware dedicated to a single customer and are more expensive than shared or Spot instances, often used for compliance reasons rather than cost optimization.

 

References:

https://aws.amazon.com/savingsplans/

https://aws.amazon.com/aws-cost-management/aws-cost-optimization/reserved-instances/

 

Check out this AWS Savings Plan Cheat Sheet:

https://tutorialsdojo.com/aws-savings-plan/


20. Question
Category: CSAP – Architecture Design and Implementation Built for the Cloud
A startup is building a web app that lets users post photos of good deeds in their neighborhood with a 143-character caption/article. The developers decided to write the application in ReactJS, a popular javascript framework so that it would run on the broadest range of browsers, mobile phones, and tablets. The app should provide access to Amazon DynamoDB to store the caption. The initial prototype shows that there aren’t large spikes in usage.

Which option provides the most cost-effective and scalable architecture for this application?


Register the web application with a Web Identity Provider such as Google, Facebook, Amazon, or from any other popular social sites and use the AssumeRoleWithWebIdentity API of STS to generate temporary credentials. Create an IAM role for that web provider and set up permissions for the IAM role to allow GET and PUT operations in Amazon S3 and DynamoDB. Serve your web app out of an S3 bucket enabled as a website.
Register the web application with a Web Identity Provider such as Google, Facebook, Amazon, or any other popular social site. Create an IAM role for that web provider and set up permissions for the IAM role to allow GET and PUT operations in DynamoDB. Serve your web application from an NGINX server hosted on a fleet of EC2 instances, with a load balancer and auto-scaling. Add an IAM role to the EC2 instance to allow GET and PUT operations to DynamoDB tables.
Configure the ReactJS client with temporary credentials from the Security Token Service using a Token Vending Machine (TVM) on an EC2 instance. This will provide signed credentials to an IAM user allowing GET and PUT operations in the DynamoDB table and the S3 bucket. You serve your mobile application out of an S3 bucket enabled as a website.
Configure the ReactJS client with temporary credentials from the Security Token Service using a Token Vending Machine (TVM) to provide signed credentials to an IAM user. This will allow GET and PUT operations to DynamoDB. Serve your web application from an NGINX server hosted in a fleet of EC2 instances that are load-balanced and auto-scaled. Your EC2 instances are configured with an IAM role that allows GET and PUT operations in DynamoDB.
Incorrect
ReactJS is a modern framework for creating front-ends for your web applications. From the users perspective, this website is dynamic since it asks for users to login and users can upload images to it. But since it is written on ReactJS framework, it is basically just a bunch of static files and the web browser renders the page dynamically.

We can have full-blown web pages like this and be hosted on Amazon S3 (with enabling static website hosting) with no problems. From Amazon S3’s perspective, it is hosting a static website, since all files that are on the bucket are static files only. But ReactJS allows the client’s web browser to interpret these static files and render the webpage dynamically for the user.

Amazon Cognito follows the OIDC specification to authenticate users of web and mobile apps. Users can sign in directly through the Amazon Cognito hosted UI or through a federated identity provider, such as Amazon, Facebook, Apple, or Google. The hosted UI workflows include sign-in and sign-up, password reset, and MFA. Since not all customer workflows are the same, you can customize Amazon Cognito workflows at key points with AWS Lambda functions, allowing you to run code without provisioning or managing servers. After a user authenticates, Amazon Cognito returns standard OIDC tokens. You can use the user profile information in the ID token to grant your users access to your own resources or you can use the tokens to grant access to APIs hosted by Amazon API Gateway. You can also exchange the tokens for temporary AWS credentials to access other AWS services.



If you don’t use Amazon Cognito, then you choose to write a custom code or app that interacts with a web IdP (Login with Amazon, Facebook, Google, or any other OIDC-compatible IdP) and then call the AssumeRoleWithWebIdentity API to trade the authentication token you get from those IdPs for AWS temporary security credentials. If you have already used this approach for existing apps, you can continue to use it. You can also deploy your app in the S3 bucket.

The option that says: Register the web application with a Web Identity Provider such as Google, Facebook, Amazon, or any other popular social sites and use the AssumeRoleWithWebIdentity API of STS to generate temporary credentials. Create an IAM role for that web provider and set up permissions for the IAM role to allow GET and PUT operations in Amazon S3 and DynamoDB. Serve your web app out of an S3 bucket enabled as a website is correct because it authenticates the application via a federated identity provider such as Google, Facebook, Amazon, or other social sites. It sets up proper permission for DynamoDB access and hosts the website in S3. Plus, it also uses STS and AssumeRoleWithWebIdentity API which provides a better authentication.

The option that says: Configure the ReactJS client with temporary credentials from the Security Token Service using a Token Vending Machine (TVM) on an EC2 instance. This will provide signed credentials to an IAM user allowing GET and PUT operations in the DynamoDB table and the S3 bucket. You serve your mobile application out of an S3 bucket enabled as a website is incorrect. The Token Vending Machine (STS Service) is implemented on just a single EC2 instance. This poses a single point of failure which means that the architecture is not highly available and not fault-tolerant. This is not a scalable solution either as the instance can become the performance bottleneck.

The option that says: Configure the ReactJS client with temporary credentials from the Security Token Service using a Token Vending Machine (TVM) to provide signed credentials to an IAM user. This will allow GET and PUT operations to DynamoDB. Serve your web application from an NGINX server hosted in a fleet of EC2 instances that are load-balanced and auto-scaled. Your EC2 instances are configured with an IAM role that allows GET and PUT operations in DynamoDB is incorrect. Although this solution is highly-available and scalable, deploying EC2 instances in an auto-scaled environment is not as a cost-effective solution as the S3 website.

The option that says: Register the web application with a Web Identity Provider such as Google, Facebook, Amazon, or from any other popular social site. Create an IAM role for that web provider and set up permissions for the IAM role to allow GET and PUT operations in DynamoDB. Serve your web application from an NGINX server hosted on a fleet of EC2 instances, with a load balancer and auto-scaling. Add an IAM role to the EC2 instance to allow GET and PUT operations to DynamoDB tables is incorrect because it does not mention any security token service that generates temporary credentials. Furthermore, deploying EC2 instances in an auto-scaled environment, albeit scalable, is not as cost-effective as the S3 website.

 

References:

https://docs.aws.amazon.com/AmazonS3/latest/dev/WebsiteHosting.html

https://aws.amazon.com/blogs/security/how-to-add-authentication-single-page-web-application-with-amazon-cognito-oauth2-implementation/

https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-integrate-apps.html

https://aws.amazon.com/blogs/mobile/deploy-a-react-app-to-s3-and-cloudfront-with-aws-mobile-hub/

 

Check out these Amazon S3 and Amazon Cognito Cheat Sheets:

https://tutorialsdojo.com/amazon-s3/

https://tutorialsdojo.com/amazon-cognito/


21. Question
Category: CSAP – Architecture Design and Implementation Built for the Cloud
A company runs a Flight Deals web application which is currently hosted on their on-premises data center. The website hosts high-resolution photos of top tourist destinations in the world and uses a third-party payment platform to accept payments. Recently, the company heavily invested in their global marketing campaign and there is a high probability that the incoming traffic to their Flight Deals website will increase in the coming days. Due to a tight deadline, the company does not have the time to fully migrate the website to the AWS cloud. A set of security rules that block common attack patterns, such as SQL injection and cross-site scripting should also be implemented to improve website security.

Which of the following options will maintain the website’s functionality despite the massive amount of incoming traffic?

Use CloudFront to cache and distribute the high resolution images and other static assets of the website. Deploy AWS WAF on the Amazon CloudFront distribution to protect the website from common web attacks.
Create and configure an S3 bucket as a static website hosting. Move the web domain of the website from your on-premises data center to Route 53 then route the newly created S3 bucket as the origin. Enable Amazon S3 server-side encryption with AWS Key Management Service managed keys.
Generate an AMI based on the existing Flight Deals website. Launch the AMI to a fleet of EC2 instances with Auto Scaling group enabled, for it to automatically scale up or scale down based on the incoming traffic. Place these EC2 instances behind an ALB which can balance traffic between the web servers in the on-premises data center and the web servers hosted in AWS.
Use the AWS Application Migration Service to easily migrate the website from your on-premises data center to your VPC. Create an Auto Scaling group to automatically scale the web tier based on the incoming traffic. Deploy AWS WAF on the Amazon CloudFront distribution to protect the website from common web attacks.
Incorrect
Amazon CloudFront is a web service that speeds up distribution of your static and dynamic web content, such as .html, .css, .js, and image files, to your users. CloudFront delivers your content through a worldwide network of data centers called edge locations. When a user requests content that you’re serving with CloudFront, the user is routed to the edge location that provides the lowest latency (time delay), so that content is delivered with the best possible performance.

AWS WAF is a web application firewall that helps protect your web applications or APIs against common web exploits that may affect availability, compromise security, or consume excessive resources. AWS WAF gives you control over how traffic reaches your applications by enabling you to create security rules that block common attack patterns, such as SQL injection or cross-site scripting, and rules that filter out specific traffic patterns you define. You can get started quickly using Managed Rules for AWS WAF, a pre-configured set of rules managed by AWS or AWS Marketplace Sellers. The Managed Rules for WAF address issues like the OWASP Top 10 security risks. These rules are regularly updated as new issues emerge. AWS WAF includes a full-featured API that you can use to automate the creation, deployment, and maintenance of security rules.



AWS WAF is easy to deploy and protect applications deployed on either Amazon CloudFront as part of your CDN solution, the Application Load Balancer that fronts all your origin servers, or Amazon API Gateway for your APIs. There is no additional software to deploy, DNS configuration, SSL/TLS certificate to manage, or need for a reverse proxy setup. With AWS Firewall Manager integration, you can centrally define and manage your rules, and reuse them across all the web applications that you need to protect.

Hence, the option that says: Use CloudFront to cache and distribute the high resolution images and other static assets of the website. Deploy AWS WAF on the Amazon CloudFront distribution to protect the website from common web attacks is correct because CloudFront will provide the scalability the website needs without doing major infrastructure changes. You can create a CloudFront distribution using a custom origin. Each distribution will can point to an S3 or to a custom origin. A custom origin is an HTTP server, for example, a web server. The HTTP server can be an Amazon Elastic Compute Cloud (Amazon EC2) instance or an HTTP server that you manage privately (like an on-premises web server). Take note that the website has a lot of high-resolution images which can easily be cached using CloudFront to alleviate the massive incoming traffic going to the on-premises web server and also provide a faster page load time for the web visitors.

The option that says: Use the AWS Application Migration Service to easily migrate the website from your on-premises data center to your VPC. Create an Auto Scaling group to automatically scale the web tier based on the incoming traffic. Deploy AWS WAF on the Amazon CloudFront distribution to protect the website from common web attacks is incorrect as migrating to AWS would be time-consuming compared with simply using CloudFront. Although this option can provide a more scalable solution, the scenario says that the company does not have ample time to do the migration.

The option that says: Create and configure an S3 bucket as a static website hosting. Move the web domain of the website from your on-premises data center to Route53 then route the newly created S3 bucket as the origin. Enable Amazon S3 server-side encryption with AWS Key Management Service managed keys is incorrect because the website is a dynamic website that accepts payments and bookings. Migrating your web domain to Route 53 may also take some time.

The option that says: Generate an AMI based on the existing Flight Deals website. Launch the AMI to a fleet of EC2 instances with Auto Scaling group enabled, for it to automatically scale up or scale down based on the incoming traffic. Place these EC2 instances behind an ALB which can balance traffic between the web servers in the on-premises data center and the web servers hosted in AWS is incorrect because it didn’t mention any existing AWS Direct Connect or VPN connection. Although an Application Load Balancer can load balance the traffic between the EC2 instances in AWS Cloud and web servers located in the on-premises data center, your systems should be connected via Direct Connect or VPN connection first. In addition, the application seems to be used around the world because the company launched a global marketing campaign. Hence, CloudFront is a more suitable option for this scenario.

 

References:

https://aws.amazon.com/cloudfront/

https://aws.amazon.com/waf/

https://docs.aws.amazon.com/waf/latest/developerguide/cloudfront-features.html

 

Check out this Amazon CloudFront Cheat Sheet:

https://tutorialsdojo.com/amazon-cloudfront/


22. Question
Category: CSAP – Architecture Design and Implementation Built for the Cloud
A company hosts its multi-tiered web application on a fleet of Auto Scaling Amazon EC2 instances spread across two Availability Zones. To comply with stringent data governance regulations, the company stores daily application backups in Amazon S3 utilizing Object Lock for immutable retention. The Application Load Balancer is in the public subnets, and the EC2 instances are in the private subnets. After a few weeks of operations, the users are reporting that the web application is not working properly. Upon testing, the Solutions Architect found that the website is accessible and the login is successful. However, when the “find a nearby store” function is clicked on the website, the map loads only about 50% of the time when the page is refreshed. This function involves a third-party RESTful API call to a map provider. EC2 NAT instances are used for these outbound API calls.

Which of the following options is the MOST likely reason for this failure and the recommended solution?

This error is caused by an overloaded NAT instance in one of the subnets. Scale the EC2 NAT instances to larger-sized instances to ensure that they can handle the growing traffic.
The error is caused by a failure in one of their availability zones in the VPC of the third-party provider. Contact the third-party provider support hotline and request for them to fix it.
This error is caused by a failed NAT instance in one of the public subnets. Use NAT Gateways instead of EC2 NAT instances to ensure availability and scalability.
The subnets in which the application is hosted have a misconfigured Network ACL that blocks outbound traffic to the third-party provider. Update the network ACL to allow this connection and configure IAM permissions to restrict these changes in the future.
Incorrect
You can use a NAT device to enable instances in a private subnet to connect to the Internet (for example, for software updates) or other AWS services, but prevent the Internet from initiating connections with the instances. A NAT device forwards traffic from the instances in the private subnet to the Internet or other AWS services, and then sends the response back to the instances. When traffic goes to the Internet, the source IPv4 address is replaced with the NAT device’s address, and similarly, when the response traffic goes to those instances, the NAT device translates the address back to those instances’ private IPv4 addresses.

You can either use a managed NAT device offered by AWS called a NAT gateway, or you can create your own NAT device in an EC2 instance, referred to here as a NAT instance. The bandwidth of NAT instances depends on the instance size – larger instance sizes will have higher bandwidth capacity. NAT instances are managed by the customer, so if the instance goes down, there could be a potential impact on the availability of your application. You have to manually check and fix the NAT instances.

AWS recommends NAT gateways because they provide better availability and bandwidth over NAT instances. The NAT gateway service is also a managed service that does not require your administrative efforts. NAT Gateways are highly available. In each Availability Zone, they are implemented with redundancy. It is managed by AWS, so you do not have to perform maintenance or monitoring if it is UP. NAT gateways automatically scale in bandwidth, so you don’t have to choose instance types.

Check out the full comparison in the table below:

NAT gateway vs. NAT instance

Hence, the correct answer is: This error is caused by a failed NAT instance in one of the public subnets. Use NAT Gateways instead of EC2 NAT instances to ensure availability and scalability. This is very likely, as we have two subnets in the scenario and NAT instances reside in only one AZ. With a failure rate of 50%, one of the NAT instances must have been down. AWS does not automatically recover the failed NAT instances. AWS recommends using NAT gateways because they provide better availability and bandwidth. Even if a NAT gateway is deployed in a single AZ, AWS implements redundancy to ensure that it is always available in that AZ.

The option that says: The subnets in which the application is hosted have a misconfigured Network ACL that blocks outbound traffic to the third-party provider. Update the network ACL to allow this connection and configure IAM permissions to restrict these changes in the future is incorrect. A misconfigured NACL would prevent the map function from working entirely, not intermittently. Since the map function loads 50% of the time, it indicates that the ACLs are configured correctly for internet access. Therefore, this is less likely to be the root cause.

The option that says: The error is caused by a failure in one of their availability zones in the VPC of the third-party provider. Contact the third-party provider support hotline and request for them to fix it is incorrect. If there is a failure in one availability zone of the third-party provider, the traffic should have stopped being sent to that AZ, so this failure is primarily caused by a local failure in your VPC.

The option that says: This error is caused by an overloaded NAT instance in one of the subnets. Scale the EC2 NAT instances to larger-sized instances to ensure that they can handle the growing traffic is incorrect. If the NAT instances are overloaded, you will typically notice inconsistent performance or slowdown for the third-party requests. This failure should have been gone during off-peak hours. If the failure rate is 50% of the requests, it is most likely that one of the NAT instances is down.

 

References:

https://docs.aws.amazon.com/vpc/latest/userguide/vpc-nat-comparison.html

https://docs.aws.amazon.com/vpc/latest/userguide/VPC_NAT_Instance.html

https://docs.aws.amazon.com/vpc/latest/userguide/vpc-nat-gateway.html

 

Check out this Amazon VPC Cheat Sheet:

https://tutorialsdojo.com/amazon-vpc/


23. Question
Category: CSAP – Cost-Optimized Architecture Design
A tech company will soon launch a new smartwatch that will collect statistics and usage information from its users. The solutions architect was tasked with designing a data storage and retrieval solution for the receiving application. The application is expected to ingest millions of records per minute from its worldwide user base. For the storage requirements:

Each record is less than 4KB in size.

Data must be stored durably.

Data must be stored for 120 days only, then it can be deleted.

Data must have low-latency retrieval time.

For running the application for a year, the estimated storage requirement is around 10-15 TB.

Which of the following options is the recommended storage solution while being the most cost-effective?

Configure the application to receive the records and store the records in Amazon Aurora Serverless. Write an AWS Lambda function that runs a query to delete records older than 120 days. Schedule the function to run every night.
Configure the application to receive the records and set the storage to an Amazon DynamoDB table. Configure proper scaling on the DynamoDB table and enable the DynamoDB table Time to Live (TTL) setting to delete records after 120 days.
Configure the application to ingest the records and store each record on a dedicated Amazon S3 bucket. Ensure that a unique filename is set for each object. Create an S3 bucket lifecycle policy to expire objects that are older than 120 days.
Use Amazon Managed Streaming for Apache Kafka (Amazon MSK) to ingest and store the records. Set a custom data retention period of 120 days for the Kafka topic. Send the streamed data to an Amazon S3 bucket for added durability.
Incorrect
Amazon DynamoDB Time to Live (TTL) allows you to define a per-item timestamp to determine when an item is no longer needed. Shortly after the date and time of the specified timestamp, DynamoDB deletes the item from your table without consuming any write throughput. TTL is provided at no extra cost as a means to reduce stored data volumes by retaining only the items that remain current for your workload’s needs.

TTL is useful if you store items that lose relevance after a specific time. The following are example TTL use cases:

-Remove user or sensor data after one year of inactivity in an application.

-Archive expired items to an Amazon S3 data lake via Amazon DynamoDB Streams and AWS Lambda.

-Retain sensitive data for a certain amount of time according to contractual or regulatory obligations.

When enabling TTL on a DynamoDB table, you must identify a specific attribute name that the service will look for when determining if an item is eligible for expiration. After you enable TTL on a table, a per-partition scanner background process automatically and continuously evaluates the expiry status of items in the table.

The scanner background process compares the current time, in Unix epoch time format in seconds, to the value stored in the user-defined attribute of an item. If the attribute is a Number data type, the attribute’s value is a timestamp in Unix epoch time format in seconds, and the timestamp value is older than the current time but not five years older or more (in order to avoid a possible accidental deletion due to a malformed TTL value), then the item is set to expire.

DynamoDB TTL

Therefore, the correct answer is: Configure the application to receive the records and set the storage to an Amazon DynamoDB table. Configure proper scaling on the DynamoDB table and enable the DynamoDB table Time to Live (TTL) setting to delete records after 120 days. DynamoDB has a feature to delete items after a defined timestamp. This is cost-effective because it does not consume any write throughput.

The option that says: Use Amazon Managed Streaming for Apache Kafka (Amazon MSK) to ingest and store the records. Set a custom data retention period of 120 days for the Kafka topic. Send the streamed data to an Amazon S3 bucket for added durability is incorrect because it may not be the most efficient or cost-effective solution. While Amazon MSK is typically capable of ingesting and storing large volumes of data in real-time, it’s not optimized for low-latency data retrieval, which is a key requirement in the scenario. Moreover, the additional step of sending the streamed data to an Amazon S3 bucket for added durability might be unnecessary and could incur additional costs.

The option that says: Configure the application to receive the records and store the records in Amazon Aurora Serverless. Write an AWS Lambda function that runs a query to delete records older than 120 days. Schedule the function to run every night is incorrect. Since the application will constantly receive records, you won’t get the cost-effectiveness benefit of using Amazon Aurora Serverless. The DB will constantly be running anyway.

The option that says: Configure the application to ingest the records and store each record on a dedicated Amazon S3 bucket. Ensure that a unique filename is set for each object. Create an S3 bucket lifecycle policy to expire objects that are older than 120 days is incorrect. This is possible; however, it does not primarily meet the low-latency retrieval time for the records.

 

References:

https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/howitworks-ttl.html

https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/TTL.html

https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/time-to-live-ttl-how-to.html

 

Check out these Amazon DynamoDB and Amazon Kinesis Cheat Sheets:

https://tutorialsdojo.com/amazon-dynamodb/

https://tutorialsdojo.com/amazon-kinesis/


24. Question
Category: CSAP – Architecture Design and Implementation Built for the Cloud
A multinational pharmaceutical company hosts its proprietary research management application on Amazon EC2 instances in private subnets of an Amazon VPC. Authorized employees access the application from corporate workstations through a dedicated client application. The company’s on-premises network is connected to AWS through an existing AWS Direct Connect (DX) connection, providing consistent network performance and low-latency access to its cloud resources.

Following a security audit, the compliance team requires all traffic between the corporate network and the VPC to be encrypted in transit. The company wants to retain its existing Direct Connect connection and implement IPsec encryption without routing the VPN traffic over the public Internet.

Which solution will meet these requirements with the LEAST operational overhead?

Create a private virtual interface on the existing Direct Connect connection and configure BGP routing to the VPC. Establish an AWS Site-to-Site VPN connection directly over the private virtual interface and configure the corporate network to route application traffic through the encrypted tunnels.
Create a public virtual interface on the existing Direct Connect connection. Establish an AWS Site-to-Site VPN connection to the VPC over the public Internet and configure the corporate network to route application traffic through the VPN tunnels.
Create a private virtual interface on the existing Direct Connect connection and advertise the required network prefixes using BGP. Establish an AWS Site-to-Site VPN connection to the VPC over the public Internet and configure the corporate network to route application traffic through the VPN tunnels.
Create a public virtual interface on the existing Direct Connect connection and advertise the required public IP prefixes using BGP. Establish an AWS Site-to-Site VPN connection to the VPC over Direct Connect and configure the corporate network to route application traffic through the encrypted tunnels.
Incorrect
AWS Direct Connect establishes a dedicated network connection between an on-premises environment and AWS. It provides more consistent network performance than Internet-based connectivity, but Direct Connect does not encrypt traffic in transit by default. Organizations that require encryption can combine Direct Connect with AWS Site-to-Site VPN to establish IPsec-encrypted connectivity while retaining the performance advantages of a dedicated connection.

AWS Site-to-Site VPN supports encrypted tunnels between an on-premises customer gateway and an AWS virtual private gateway or transit gateway. When connecting a corporate network to an Amazon VPC through a virtual private gateway, a Direct Connect public virtual interface can provide the transport path to the AWS-managed VPN endpoints. Although these endpoints use public IP addresses, VPN traffic can traverse the dedicated Direct Connect connection rather than the public Internet.

AWS also supports Private IP Site-to-Site VPN over Direct Connect using a transit virtual interface, a Direct Connect gateway, and AWS Transit Gateway. This newer architecture enables IPsec encryption with private tunnel endpoint addresses. However, a standard Direct Connect private virtual interface cannot directly transport AWS Site-to-Site VPN tunnels.

AWS Site-to-Site VPN over Direct Connect

In this scenario, the pharmaceutical company already has an AWS Direct Connect connection that provides consistent network performance. By creating a public virtual interface and establishing an AWS Site-to-Site VPN over Direct Connect, the company can encrypt traffic between its on-premises customer gateway and the AWS VPN endpoint without sending the VPN traffic through the public Internet.

BGP enables routing between the on-premises environment and AWS, while IPsec provides confidentiality and integrity protection for the data transmitted through the VPN tunnels. This solution satisfies the encryption requirement without requiring the company to replace its existing Direct Connect infrastructure.

Hence, the correct answer is: Create a public virtual interface on the existing Direct Connect connection and advertise the required public IP prefixes using BGP. Establish an AWS Site-to-Site VPN connection to the VPC over Direct Connect and configure the corporate network to route application traffic through the encrypted tunnels.

The option that says: Create a public virtual interface on the existing Direct Connect connection. Establish an AWS Site-to-Site VPN connection to the VPC over the public Internet and configure the corporate network to route application traffic through the VPN tunnels is incorrect because the VPN connection would use the public Internet rather than the dedicated Direct Connect path. Although Site-to-Site VPN encrypts traffic, this configuration would not preserve the network performance advantages of the existing Direct Connect connection.

The option that says: Create a private virtual interface on the existing Direct Connect connection and advertise the required network prefixes using BGP. Establish an AWS Site-to-Site VPN connection to the VPC over the public Internet and configure the corporate network to route application traffic through the VPN tunnels is incorrect because a private virtual interface provides private connectivity to VPC resources but does not encrypt network traffic automatically. Furthermore, the proposed VPN uses the public Internet, so the application traffic would not benefit from the dedicated Direct Connect transport path.

The option that says: Create a private virtual interface on the existing Direct Connect connection and configure BGP routing to the VPC. Establish an AWS Site-to-Site VPN connection directly over the private virtual interface and configure the corporate network to route application traffic through the encrypted tunnels is incorrect because AWS Site-to-Site VPN cannot be established directly over a standard Direct Connect private virtual interface. AWS supports VPN over a public virtual interface or Private IP Site-to-Site VPN over a transit virtual interface with AWS Transit Gateway. Therefore, the proposed private virtual interface configuration is unsupported.

 

References:

https://aws.amazon.com/premiumsupport/knowledge-center/public-private-interface-dx/

https://docs.aws.amazon.com/whitepapers/latest/aws-vpc-connectivity-options/aws-direct-connect-vpn.html

https://aws.amazon.com/premiumsupport/knowledge-center/create-vpn-direct-connect/

 

Check out this AWS Direct Connect Cheat Sheet:

https://tutorialsdojo.com/aws-direct-connect/


25. Question
Category: CSAP – Architecture Design and Implementation Built for the Cloud
A company is using AWS Organizations to manage their multi-account and multi-region AWS infrastructure. They are currently doing large-scale automation for their key daily processes to save costs. One of these key processes is sharing specified AWS resources, which an organizational account owns, with other AWS accounts of the company using AWS RAM. There is already an existing service which was previously managed by a separate organization account moderator, who also maintained the specific configuration details.

In this scenario, what could be a simple and effective solution that would allow the service to perform its tasks on the organization accounts on the moderator’s behalf?

Attach an IAM role on the service detailing all the allowed actions that it will be able to perform. Install an SSM agent in each of the worker VMs. Use AWS Systems Manager to build automation workflows that involve the daily key processes.
Enable cross-account access with AWS Organizations in the Resource Access Manager Console. Mirror the configuration changes that was performed by the account that previously managed this service.

Use trusted access by running the enable-sharing-with-aws-organization command in the AWS RAM CLI. Mirror the configuration changes that was performed by the account that previously managed this service.
Configure a service-linked role for AWS RAM and modify the permissions policy to specify what the role can and cannot do. Lastly, modify the trust policy of the role so that other processes can utilize AWS RAM.
Incorrect
AWS Resource Access Manager (AWS RAM) enables you to share specified AWS resources that you own with other AWS accounts. To enable trusted access with AWS Organizations:

From the AWS RAM CLI, use the enable-sharing-with-aws-organizations command.
Name of the IAM service-linked role that can be created in accounts when trusted access is enabled: AWSResourceAccessManagerServiceRolePolicy.
You can use trusted access to enable an AWS service that you specify, called the trusted service, to perform tasks in your organization and its accounts on your behalf. This involves granting permissions to the trusted service but does not otherwise affect the permissions for IAM users or roles. When you enable access, the trusted service can create an IAM role called a service-linked role in every account in your organization. That role has a permissions policy that allows the trusted service to do the tasks that are described in that service’s documentation. This enables you to specify settings and configuration details that you would like the trusted service to maintain in your organization’s accounts on your behalf.



Therefore the correct answer is: Use trusted access by running the enable-sharing-with-aws-organization command in the AWS RAM CLI. Mirror the configuration changes that was performed by the account that previously managed this service.

The option that says: Attach an IAM role on the service detailing all the allowed actions that it will be able to perform. Install an SSM agent in each of the worker VMs. Use AWS Systems Manager to build automation workflows that involve the daily key processes is incorrect because this is not the simplest way to automate the interaction of AWS RAM with AWS Organizations. AWS Systems Manager is a tool that helps with the automation of EC2 instances, on-premises servers, and other virtual machines. It might not support all the services being used by the key processes.

The option that says: Configure a service-linked role for AWS RAM and modify the permissions policy to specify what the role can and cannot do. Lastly, modify the trust policy of the role so that other processes can utilize AWS RAM is incorrect. This is not the simplest solution for integrating AWS RAM and AWS Organizations since using AWS Organization’s trusted access will create the service-linked role for you. Also, the trust policy of a service-linked role cannot be modified. Only the linked AWS service can assume a service-linked role, which is why you cannot modify the trust policy of a service-linked role.

The option that says: Enable cross-account access with AWS Organizations in the Resources Access Manager Console. Mirror the configuration changes that was performed by the account that previously managed this service is incorrect because you should enable trusted access to AWS RAM, not cross-account access.

 

References:

https://docs.aws.amazon.com/organizations/latest/userguide/orgs_integrate_services.html

https://docs.aws.amazon.com/organizations/latest/userguide/services-that-can-integrate-ram.html

https://aws.amazon.com/blogs/security/introducing-an-easier-way-to-delegate-permissions-to-aws-services-service-linked-roles/

 

Check out this AWS Resource Access Manager Cheat Sheet:

https://tutorialsdojo.com/aws-resource-access-manager/


26. Question
Category: CSAP – Resilience, Migration, and Business Continuity
A company is migrating an interactive car registration web system hosted on its on-premises network to AWS Cloud. The current architecture consists of a single NGINX web server and a MySQL database running on a Fedora server, both in its on-premises data center. For the new cloud architecture, a load balancer must be used to evenly distribute the incoming traffic to the application servers. Amazon Route 53 must be used for both domain registration and domain management.

In this scenario, what would be the most efficient way to transfer the web application to AWS?


1. Use the AWS Transform MGN to create an EC2 AMI of the NGINX web server.
2. Configure auto-scaling to launch in two Availability Zones.
3. Launch a multi-AZ MySQL Amazon RDS instance in one availability zone only.
4. Import the data into Amazon RDS from the latest MySQL backup.
5. Create an ELB to front your web servers
6. Use Route 53 and create an A record pointing to the Elastic Load Balancer.

1. Use AWS DataSync to transfer the web files from the on-premises NGINX server to an Amazon S3 bucket.
2. Run the website directly out of Amazon S3.
3. Migrate the database using the AWS Database Migration Service and AWS Schema Conversion Tool (AWS SCT).
4. Use Route 53 and create an alias record pointing to the ELB.

1. Use AWS Transform to automatically migrate the existing NGINX web server from the on-premises Fedora server to AWS.
2. Configure Auto Scaling to launch two web servers in two Availability Zones.
3. Launch a Multi-AZ MySQL Amazon Relational Database Service (RDS) instance in one Availability Zone only.
4. Import the data into Amazon RDS from the latest MySQL backup.
5. Use Route 53 to create a private hosted zone and point a non-alias A record to the ELB.

1. Launch two NGINX EC2 instances in two Availability Zones.
2. Copy the web files from the on-premises web server to each Amazon EC2 web server, using Amazon S3 as the repository.
3. Migrate the database using the AWS Database Migration Service.
4. Create an ELB to front your web servers.
5. Use Route 53 and create an alias A record pointing to the ELB.
Incorrect
This is a trick question that contains a lot of information to confuse you, especially if you don’t know the fundamental concepts of AWS. All options seem to be correct except for their last steps in setting up Route 53. The options that have a step to launch a multi-AZ MySQL Amazon RDS instance in one availability zone only are wrong since a Multi-AZ deployment configuration uses multiple Availability Zones.

To route domain traffic to an ELB load balancer, use Amazon Route 53 to create an alias record that points to your load balancer. An alias record is a Route 53 extension to DNS. It’s similar to a CNAME record, but you can create an alias record both for the root domain, such as example.com, and for subdomains, such as www.example.com. (You can create CNAME records only for subdomains). For EC2 instances, always use a Type A Record without an Alias. For ELB, Cloudfront, and S3, always use a Type A Record with an Alias, and finally, for RDS, always use the CNAME Record with no Alias.

AWS DMS

AWS Database Migration Service helps you migrate databases to AWS quickly and securely. The source database remains fully operational during the migration, minimizing downtime to applications that rely on the database. The AWS Database Migration Service can migrate your data to and from the most widely used commercial and open-source databases.

Hence, the correct answer is:

1. Launch two NGINX EC2 instances in two Availability Zones.

2. Copy the web files from the on-premises web server to each Amazon EC2 web server, using Amazon S3 as the repository.

3. Migrate the database using the AWS Database Migration Service.

4. Create an ELB to front your web servers.

5. Use Route 53 and create an alias A record pointing to the ELB.

 

The following sets of options are incorrect because they are just using an A record without an Alias:

1. Use the AWS Transform MGN to create an EC2 AMI of the NGINX web server.

2. Configure auto-scaling to launch in two Availability Zones.

3. Launch a multi-AZ MySQL Amazon RDS instance in one availability zone only.

4. Import the data into Amazon RDS from the latest MySQL backup.

5. Create an ELB to front your web servers.

6. Use Route 53 and create an A record pointing to the elastic load balancer.

—

1. Use AWS Transform to automatically migrate the existing NGINX web server from the on-premises Fedora server to AWS.

2. Configure Auto Scaling to launch two web servers in two Availability Zones.

3. Launch a Multi-AZ MySQL Amazon Relational Database Service (RDS) instance in one Availability Zone only.

4. Import the data into Amazon RDS from the latest MySQL backup.

5. Use Route 53 to create a private hosted zone and point a non-alias A record to the ELB.

Take note as well that the AWS Transform MGN is primarily used to migrate virtual machines only, which can be from VMware vSphere and Windows Hyper-V to your AWS cloud.

The following option is incorrect because the web system that is being migrated is a non-static (dynamic) website, which cannot be hosted in S3:

1. Use AWS DataSync to transfer the web files from the on-premises NGINX server to an Amazon S3 bucket.

2. Run the website directly out of Amazon S3.

3. Migrate the database using the AWS Database Migration Service and AWS Schema Conversion Tool (AWS SCT).

4. Use Route 53 and create an alias record pointing to the ELB.

 

References:

https://aws.amazon.com/cloud-migration/

https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/routing-to-elb-load-balancer.html

 

Check out these Amazon Route 53 and AWS Database Migration Service Cheat Sheets:

https://tutorialsdojo.com/amazon-route-53/

https://tutorialsdojo.com/aws-database-migration-service/


27. Question
Category: CSAP – Architecture Design and Implementation Built for the Cloud
A multinational banking corporation operates multiple Amazon VPCs across several AWS Regions in North America. All VPCs must securely connect to the company’s headquarters network in New York City. The company also uses Amazon VPC Lattice for application-level communication between selected services within its AWS environment.

To satisfy network compliance requirements, connectivity between the on-premises headquarters and the VPCs must use dedicated private connections rather than the public Internet. The architecture must support cross-Region VPC access, provide redundant connectivity to minimize network outages, and simplify centralized network administration.

Which solution will meet these requirements with the LEAST operational overhead?

Configure an AWS Direct Connect link aggregation group (LAG) to combine multiple dedicated connections at a single Direct Connect location. Create a Direct Connect gateway and associate the VPCs through virtual private gateways. Configure public virtual interfaces to establish connectivity between the headquarters and the VPCs.
Configure inter-Region VPC peering connections between the VPCs and enable private routing across the AWS global network. Use the peering connections to establish connectivity between the regional VPCs and the headquarters network without provisioning dedicated AWS Direct Connect connections.
Deploy AWS Transit Gateway in each Region and attach the corresponding VPCs to establish a hub-and-spoke network topology. Configure AWS Site-to-Site VPN connections from the headquarters to each Transit Gateway and use VPN tunnels for cross-Region connectivity.
Provision redundant AWS Direct Connect connections at separate Direct Connect locations and associate private virtual interfaces with a centralized Direct Connect gateway. Attach a virtual private gateway to each VPC across the required Regions and associate the gateways with the Direct Connect gateway.
Incorrect
AWS Direct Connect provides dedicated network connectivity between on-premises infrastructure and AWS. It allows organizations to establish private connectivity to AWS resources without routing traffic over the public Internet. Direct Connect can provide more consistent network performance than Internet-based connectivity, making it suitable for enterprise environments with strict connectivity requirements.

An AWS Direct Connect gateway allows a single Direct Connect connectivity architecture to access multiple VPCs across different AWS Regions and accounts. Each VPC can have an associated virtual private gateway, while private virtual interfaces connect the on-premises network to the Direct Connect gateway. This reduces the need to establish and independently manage separate connections for every VPC.

For high availability, AWS recommends provisioning redundant Direct Connect connections across multiple Direct Connect locations. This design helps protect against individual device failures, connectivity failures, and location-level outages. The AWS Direct Connect Resiliency Toolkit provides models for designing highly resilient connections.

AWS Direct Connect Multi-Region Architecture

In this scenario, the banking corporation needs private connectivity between its headquarters and VPCs deployed across multiple AWS Regions. By associating the VPCs’ virtual private gateways with a centralized Direct Connect gateway, the company can use private virtual interfaces to reach the VPCs across Regions without creating separate Direct Connect gateway configurations for each VPC.

Provisioning redundant Direct Connect connections at separate locations also provides additional resiliency against network failures. The company can centrally maintain the connectivity architecture while retaining private access to the regional VPCs.

Hence, the correct answer is: Provision redundant AWS Direct Connect connections at separate Direct Connect locations and associate private virtual interfaces with a centralized Direct Connect gateway. Attach a virtual private gateway to each VPC across the required Regions and associate the gateways with the Direct Connect gateway.

The option that says: Configure an AWS Direct Connect link aggregation group (LAG) to combine multiple dedicated connections at a single Direct Connect location. Create a Direct Connect gateway and associate the VPCs through virtual private gateways. Configure public virtual interfaces to establish connectivity between the headquarters and the VPCs is incorrect because public virtual interfaces are designed to access AWS public services rather than establish private connectivity to VPCs through a Direct Connect gateway. A private virtual interface is required for this configuration. Additionally, a LAG at a single Direct Connect location does not provide redundancy against a complete location failure.

The option that says: Deploy AWS Transit Gateway in each Region and attach the corresponding VPCs to establish a hub-and-spoke network topology. Configure AWS Site-to-Site VPN connections from the headquarters to each Transit Gateway and use VPN tunnels for cross-Region connectivity is incorrect because Site-to-Site VPN connections typically use encrypted tunnels over the public Internet. Although AWS Transit Gateway simplifies connectivity between multiple VPCs, this approach does not meet the requirement for dedicated private network connections between the headquarters and AWS.

The option that says: Configure inter-Region VPC peering connections between the VPCs and enable private routing across the AWS global network. Use the peering connections to establish connectivity between the regional VPCs and the headquarters network without provisioning dedicated AWS Direct Connect connections is incorrect because VPC peering primarily enables private connectivity between VPCs. It does not provide direct connectivity to an on-premises network, and VPC peering connections cannot be used for transitive routing through a peer VPC’s Direct Connect connection. Therefore, this approach does not satisfy the headquarters connectivity requirement.

 

References:

https://aws.amazon.com/blogs/aws/new-aws-direct-connect-gateway-inter-region-vpc-access/

https://docs.aws.amazon.com/directconnect/latest/UserGuide/direct-connect-gateways.html

https://aws.amazon.com/answers/networking/aws-multiple-region-multi-vpc-connectivity/

 

Check out this AWS Direct Connect Cheat Sheet:

https://tutorialsdojo.com/aws-direct-connect/


28. Question
Category: CSAP – Architecture Design and Implementation Built for the Cloud
A company wants to implement a multi-account strategy across several research facilities. Approximately 50 teams will each require a dedicated AWS account. The organization has a centralized Cloud Center of Excellence team that manages all domains and subdomains, so the company needs a streamlined DNS architecture that simplifies private DNS management across accounts. The solution must allow private DNS to be shared among virtual private clouds (VPCs) in different AWS accounts.

Which of the following solutions has the LEAST complex DNS architecture and allows all VPCs to resolve the needed domain names?


Set up AWS Direct Connect connections among the VPCs of each account using private virtual interfaces. Ensure that each VPC has the attributes enableDnsHostnames and enableDnsSupport set to “FALSE”. On Amazon Route 53, create a private hosted zone associated with the central account’s VPC. Manage all domains and subdomains on this hosted zone. Programmatically associate the VPCs from other accounts with this hosted zone.

Set up a VPC peering connection among the VPCs of each account. Ensure that each VPC has the attributes enableDnsHostnames and enableDnsSupport set to “TRUE”. On Amazon Route 53, create a private hosted zone associated with the central account’s VPC. Manage all domains and subdomains on this hosted zone. On each of the other AWS Accounts, create a Route 53 private hosted zone and configure the Name Server entry to use the DNS of the central account.
On AWS Resource Access Manager (RAM), set up a shared services VPC on your central account. Set up VPC peering from this VPC to each VPC on the other accounts. On Amazon Route 53, create a private hosted zone associated with the shared services VPC. Manage all domains and subdomains on this zone. Programmatically associate the VPCs from other accounts with this hosted zone.
On AWS Resource Access Manager (RAM), set up a shared services VPC on your central account. Create a peering from this VPC to each VPC on the other accounts. On Amazon Route 53, create a private hosted zone associated with the shared services VPC. Manage all domains and subdomains on this hosted zone. On each of the other AWS Accounts, create a Route 53 private hosted zone and configure the Name Server entry to use the DNS of the central account.
Incorrect
When you create a VPC using Amazon VPC, Route 53 Resolver automatically answers DNS queries for local VPC domain names for EC2 instances (ec2-192-0-2-44.compute-1.amazonaws.com) and records in private hosted zones (acme.example.com). For all other domain names, Resolver performs recursive lookups against public name servers.

You can also integrate DNS resolution between Resolver and DNS resolvers on your network by configuring forwarding rules. Your network can include any network that is reachable from your VPC, such as the following:

– The VPC itself

– Another peered VPC

– An on-premises network that is connected to AWS with AWS Direct Connect, a VPN, or a network address translation (NAT) gateway

Centralized DNS resolution using Route 53 Resolver across multiple AWS accounts and an on-premises data center

VPC sharing allows customers to share subnets with other AWS accounts within the same AWS Organization. This is a very powerful concept that allows for a number of benefits:

– Separation of duties: centrally controlled VPC structure, routing, IP address allocation.

– Application owners continue to own resources, accounts, and security groups.

– VPC sharing participants can reference each other’s security group IDs.

– Efficiencies: higher density in subnets, efficient use of VPNs and AWS Direct Connect.

– Hard limits can be avoided, for example, 50 VIFs per AWS Direct Connect connection through simplified network architecture.

– Costs can be optimized through reuse of NAT gateways, VPC interface endpoints, and intra-Availability Zone traffic.

Essentially, we can decouple accounts and networks. In this model, the account that owns the VPC (owner) shares one or more subnets with other accounts (participants) that belong to the same organization in AWS Organizations. After a subnet is shared, the participants can view, create, modify, and delete their application resources in the subnets shared with them. Participants cannot view, modify, or delete resources that belong to other participants or the VPC owner. You can simplify network topologies by interconnecting shared Amazon VPCs using connectivity features, such as AWS PrivateLink, AWS Transit Gateway, and Amazon VPC peering.

Therefore, the correct answer is: On AWS Resource Access Manager (RAM), set up a shared services VPC on your central account. Set up VPC peering from this VPC to each VPC on the other accounts. On Amazon Route 53, create a private hosted zone associated with the shared services VPC. Manage all domains and subdomains on this zone. Programmatically associate the VPCs from other accounts with this hosted zone.

The option that says: Set up AWS Direct Connect connections among the VPCs of each account using private virtual interfaces. Ensure that each VPC has the attributes <code>enableDnsHostnames</code> and <code>enableDnsSupport</code> set to “FALSE”. On Amazon Route 53, create a private hosted zone associated with the central account’s VPC. Manage all domains and subdomains on this hosted zone. Programmatically associate the VPCs from other accounts with this hosted zone is incorrect because using AWS Direct Connect is not a suitable service to connect the various VPCs. In addition, attributes enableDnsHostnames and enableDnsSupport are primarily set to “TRUE” by default and are needed for VPC resources to query Route 53 zone entries.

The option that says: Set up a VPC peering connection among the VPCs of each account. Ensure that each VPC has the attributes enableDnsHostnames and enableDnsSupport set to “TRUE”. On Amazon Route 53, create a private hosted zone associated with the central account’s VPC. Manage all domains and subdomains on this hosted zone. On each of the other AWS Accounts, create a Route 53 private hosted zone and configure the Name Server entry to use the DNS of the central account is incorrect. You won’t be able to resolve the hosted private zone entries even if you configure your Route 53 zone NS entry to use the central account’s DNS servers.

The option that says: On AWS Resource Access Manager (RAM), set up a shared services VPC on your central account. Create a peering from this VPC to each VPC on the other accounts. On Amazon Route 53, create a private hosted zone associated with the shared services VPC. Manage all domains and subdomains on this hosted zone. On each of the other AWS Accounts, create a Route 53 private hosted zone and configure the Name Server entry to use the DNS of the central account is incorrect. Although creating the shared services VPC is a good solution, configuring Route 53 Name Server (NS) records to point to the shared services VPC’s Route 53 is not enough. You typically need to associate the VPCs from other accounts with the hosted zone in the central account.

 

References:

https://docs.aws.amazon.com/vpc/latest/userguide/vpc-sharing.html

https://aws.amazon.com/blogs/networking-and-content-delivery/vpc-sharing-a-new-approach-to-multiple-accounts-and-vpc-management/

https://aws.amazon.com/blogs/security/simplify-dns-management-in-a-multiaccount-environment-with-route-53-resolver/

 

Check out these Amazon VPC and Route 53 Cheat Sheets:

https://tutorialsdojo.com/amazon-vpc/

https://tutorialsdojo.com/amazon-route-53/


29. Question
Category: CSAP – Security, Compliance, and Governance
A multinational financial company has a suite of web applications hosted in multiple VPCs in various AWS regions. As part of security compliance, the company’s Solutions Architect has been tasked with setting up a logging solution to track all changes made to AWS resources across all regions that host the enterprise accounting systems. The company uses AWS services such as Amazon EC2 instances, Amazon S3 buckets, Amazon CloudFront web distributions, and AWS IAM. The logging solution must ensure the security, integrity, and durability of the log data to meet compliance requirements. It should also provide an event history of the AWS account activity, including actions taken through the AWS Management Console, AWS SDKs, command-line tools, and API calls.

In this scenario, which of the following options is the best solution?


Create a new Amazon CloudWatch trail in a new S3 bucket using the AWS CLI, and pass both the --is-multi-region-trail and --include-global-service-events parameters, then encrypt log files using AWS KMS encryption. Enable Multi-Factor Authentication (MFA) Delete on the S3 bucket and ensure that only authorized users can access the logs by configuring the bucket policies.

Create a new AWS CloudTrail trail in a new S3 bucket using the AWS CLI, and also pass the --no-include-global-service-events and --is-multi-region-trail parameters, then encrypt log files using AWS KMS encryption. Enable Multi-Factor Authentication (MFA) Delete on the S3 bucket and ensure that only authorized users can access the logs by configuring the bucket policies.

Create a new Amazon CloudWatch trail in a new S3 bucket using the AWS CLI and also pass the --include-global-service-events parameter, then encrypt log files using AWS KMS encryption. Enable Multi-Factor Authentication (MFA) Delete on the S3 bucket and ensure that only authorized users can access the logs by configuring the bucket policies.

Create a new AWS CloudTrail trail in a new S3 bucket using the AWS CLI, and pass both the --is-multi-region-trail and --include-global-service-events parameters, then encrypt log files using AWS KMS encryption. Enable Multi-Factor Authentication (MFA) Delete on the S3 bucket and ensure that only authorized users can access the logs by configuring the bucket policies.
Incorrect
When you create a trail in AWS CloudTrail, you enable the continuous delivery of event logs to a specified Amazon S3 bucket. Creating a trail offers several benefits, including:

A record of events that extends past 90 days.
The option to automatically monitor and alarm on specified events by sending log events to Amazon CloudWatch Logs.
The option to query logs and analyze AWS service activity with Amazon Athena.
You can view trails only in the AWS Regions where they log events. A multi-Region trail will appear in the console across all AWS Regions that are enabled in your account. In contrast, a trail that only logs events in a single Region can be viewed and managed only within that Region. As a best practice, it is advisable to create a multi-Region trail since it captures activity across all enabled Regions. All trails created through the CloudTrail console are multi-Region by default. To create a single-Region trail, you must use the AWS CLI.

Enabling CloudTrail in all regions

Additionally, when working with S3 Versioning in Amazon S3 buckets, you can add an extra layer of security by enabling Multi-Factor Authentication (MFA) delete. With MFA delete, the bucket owner must provide two forms of authentication for any requests to delete a version or change the versioning state of the bucket.

MFA delete requires additional authentication for either of the following operations:

Changing the versioning state of your bucket
Permanently deleting an object version
MFA delete requires two forms of authentication together:

Your security credentials
The concatenation of a valid serial number, a space, and the six-digit code displayed on an approved authentication device
Hence, the correct answer is: Create a new AWS CloudTrail trail in a new S3 bucket using the AWS CLI, and pass both the --is-multi-region-trail and --include-global-service-events parameters, then encrypt log files using AWS KMS encryption. Enable Multi-Factor Authentication (MFA) Delete on the S3 bucket and ensure that only authorized users can access the logs by configuring the bucket policies. It provides security, integrity, and durability to your log data. In addition, it has the --include-global-service-events parameter enabled, which will also include activity from global services such as IAM, Route 53, AWS WAF, and CloudFront.

The option that says: Create a new Amazon CloudWatch trail in a new S3 bucket using the AWS CLI, and pass both the --is-multi-region-trail and --include-global-service-events parameters, then encrypt log files using AWS KMS encryption. Enable Multi-Factor Authentication (MFA) Delete on the S3 bucket and ensure that only authorized users can access the logs by configuring the bucket policies is incorrect because you need to primarily use CloudTrail instead of CloudWatch.

The option that says: Create a new Amazon CloudWatch trail in a new S3 bucket using the AWS CLI and also pass the --include-global-service-events parameter, then encrypt log files using AWS KMS encryption. Enable Multi-Factor Authentication (MFA) Delete on the S3 bucket and ensure that only authorized users can access the logs by configuring the bucket policies is incorrect because you need to use CloudTrail instead of CloudWatch. In addition, the --is-multi-region-trail parameter is also missing in this setup.

The option that says: Create a new AWS CloudTrail trail in a new S3 bucket using the AWS CLI, and also pass the --no-include-global-service-events and --is-multi-region-trail parameters, then encrypt log files using AWS KMS encryption. Enable Multi-Factor Authentication (MFA) Delete on the S3 bucket and ensure that only authorized users can access the logs by configuring the bucket policies is incorrect because --is-multi-region-trail is not enough, as you also need to add the --include-global-service-events parameter to track the global service events. The --no-include-global-service-events parameter typically prevents CloudTrail from publishing events from global services such as IAM to the log files.

 

References:

https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-create-and-update-a-trail.html

https://docs.aws.amazon.com/AmazonS3/latest/userguide/MultiFactorAuthenticationDelete.html

https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-create-and-update-a-trail-by-using-the-aws-cli.html

 

Check out this AWS CloudTrail Cheat Sheet:

https://tutorialsdojo.com/aws-cloudtrail/


30. Question
Category: CSAP – Cost-Optimized Architecture Design
A company is hosting a multi-tier web application in AWS. It is composed of an Application Load Balancer and Amazon EC2 instances across three Availability Zones. During peak load, its stateless web servers operate at 95% utilization. The current configuration relies on a fixed capacity model rather than a dynamic scaling policy, which limits its ability to respond quickly to sudden traffic surges and AZ failures. The system is set up to use Reserved Instances to handle the steady-state load and On-Demand Instances to handle the peak load. The manager instructed the team to review the current architecture and make the necessary changes to improve the system.

Which of the following provides the most cost-effective architecture to allow the application to recover quickly in the event that an Availability Zone is unavailable during peak load?

Use a combination of Spot and On-Demand instances on each AZ to handle both the steady state and peak load.
Launch a Spot Fleet using a diversified allocation strategy, with Auto Scaling enabled on each AZ to handle the peak load instead of On-Demand instances. Retain the current setup for handling the steady-state load.
Use a combination of Reserved and On-Demand instances on each AZ to handle both the steady state and peak load.
Launch an Auto Scaling group of Reserved instances on each AZ to handle the peak load. Retain the current setup for handling the steady-state load.
Incorrect
The scenario requires a cost-effective architecture to allow the application to recover quickly. Hence, using an Auto Scaling group is a must to handle the peak load and improve both the availability and scalability of the application.

Setting up a diversified allocation strategy for your Spot Fleet is a best practice to increase the chances that a spot request can be fulfilled by EC2 capacity in the event of an outage in one of the Availability Zones. You can include each AZ available to you in the launch specification. And instead of using the same subnet each time, use three unique subnets (each mapping to a different AZ).

Load Balancer routing traffic to a Spot Fleet and an On-Demand Auto Scaling group

Hence, the correct answer is: Launch a Spot Fleet using a diversified allocation strategy, with Auto Scaling enabled on each AZ to handle the peak load instead of On-Demand instances. Retain the current setup for handling the steady-state load. The Spot instances are the most cost-effective for handling the temporary peak loads of the application.

The option that says: Launch an Auto Scaling group of Reserved instances on each AZ to handle the peak load. Retain the current setup for handling the steady-state load is incorrect because even though it uses Auto Scaling, Reserved Instances cost more than Spot instances, so it is typically more suitable to use the latter to handle the peak load.

The following options are incorrect because they did not mention the use of Auto Scaling Groups, which is a primary requirement for this architecture:

– Use a combination of Spot and On-Demand instances on each AZ to handle both the steady state and peak load.

– Use a combination of Reserved and On-Demand instances on each AZ to handle both the steady state and peak load.

 

References:

https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/spot-fleet-examples.html#fleet-config5

https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-fleet-allocation-strategy.html

https://github.com/awsdocs/amazon-ec2-user-guide/pull/56

 

Check out this AWS Billing and Cost Management Cheat Sheet:

https://tutorialsdojo.com/aws-billing-and-cost-management/


31. Question
Category: CSAP – Architecture Design and Implementation Built for the Cloud
A multi-national tech company has multiple VPCs assigned for each of its IT departments. VPC peering has been set up whenever intercommunication is needed between the VPCs. The solutions architect has been instructed to launch a new central database server that can be accessed by the other VPCs of the company using the database.tutorialsdojo.com domain name. This server should only be resolvable and accessible within the associated VPCs since only internal applications will be using the database.

Which of the following options should the solutions architect implement to meet the above requirements?


Set up a public hosted zone with a domain name of tutorialsdojo.com and specify the VPCs that you want to associate with the hosted zone. Create an A record with a value of database.tutorialsdojo.com which maps to the IP address of the EC2 instance of your database server. Modify the enableDnsHostNames attribute of your VPC to true and the enableDnsSupport attribute to true

Set up a private hosted zone with a domain name of tutorialsdojo.com and specify the VPCs that you want to associate with the hosted zone. Create an A record with a value of database.tutorialsdojo.com which maps to the IP address of the EC2 instance of your database server. Modify the enableDnsHostNames attribute of your VPC to true and the enableDnsSupport attribute to true

Set up a private hosted zone with a domain name of tutorialsdojo.com and specify the VPCs that you want to associate with the hosted zone. Create an A record with a value of database.tutorialsdojo.com which maps to the Elastic IP address of the EC2 instance of your database server. Modify the enableDnsHostNames attribute of your VPC to true and the enableDnsSupport attribute to false

Set up a public hosted zone with a domain name of tutorialsdojo.com and specify the VPCs that you want to associate with the hosted zone. Create a CNAME record with a value of database.tutorialsdojo.com which maps to the IP address of the EC2 instance of your database server. Modify the enableDnsHostNames attribute of your VPC to false and the enableDnsSupport attribute to false
Incorrect
In AWS, a hosted zone is a container for records, and records contain information about how you want to route traffic for a specific domain, such as tutorialsdojo.com, and its subdomains (portal.tutorialsdojo.com, database.tutorialsdojo.com). A hosted zone and the corresponding domain have the same name. There are two types of hosted zones:

– Public hosted zones contain records that specify how you want to route traffic on the internet.

– Private hosted zones contain records that specify how you want to route traffic in an Amazon VPC



A private hosted zone is a container that holds information about how you want Amazon Route 53 to respond to DNS queries for a domain and its subdomains within one or more VPCs that you create with the Amazon VPC service. Your VPC has attributes that determine whether your EC2 instance receives public DNS hostnames, and whether DNS resolution through the Amazon DNS server is supported.

enableDnsHostnames - Indicates whether the instances launched in the VPC get public DNS hostnames. If this attribute is true, instances in the VPC get public DNS hostnames, but only if the enableDnsSupport attribute is also set to true.

enableDnsSupport - Indicates whether the DNS resolution is supported for the VPC. If this attribute is false, the Amazon-provided DNS server in the VPC that resolves public DNS hostnames to IP addresses is not enabled. If this attribute is true, queries to the Amazon provided DNS server at the 169.254.169.253 IP address, or the reserved IP address at the base of the VPC IPv4 network range plus two ( *.*.*.2 ) will succeed.

Hence, the option that says: Set up a private hosted zone with a domain name of tutorialsdojo.com and specify the VPCs that you want to associate with the hosted zone. Create an A record with a value of database.tutorialsdojo.com which maps to the IP address of the EC2 instance of your database server. Modify the enableDnsHostNames attribute of your VPC to true and the enableDnsSupport attribute to true is the correct answer.

The options that say:

1. Set up a public hosted zone with a domain name of tutorialsdojo.com and specify the VPCs that you want to associate with the hosted zone. Create an A record with a value of database.tutorialsdojo.com which maps to the IP address of the EC2 instance of your database server. Modify the enableDnsHostNames attribute of your VPC to true and the enableDnsSupport attribute to true 

2. Set up a public hosted zone with a domain name of tutorialsdojo.com and specify the VPCs that you want to associate with the hosted zone. Create a CNAME record with a value of database.tutorialsdojo.com which maps to the IP address of the EC2 instance of your database server. Modify the enableDnsHostNames attribute of your VPC to false and the enableDnsSupport attribute to false 

are incorrect because you have to create a private hosted zone and not a public one, since the database server will only be accessed by the associated VPCs and not publicly over the Internet. In addition, you have to create an A record for your database server and then set both the enableDnsHostNames and enableDnsSupport attributes to true.

The option that says: Set up a private hosted zone with a domain name of tutorialsdojo.com and specify the VPCs that you want to associate with the hosted zone. Create an A record with a value of database.tutorialsdojo.com which maps to the Elastic IP address of the EC2 instance of your database server. Modify the enableDnsHostNames attribute of your VPC to true and the enableDnsSupport attribute to false is incorrect. Even though it mentions the use of a private hosted zone, the configuration is incorrect since it is required to set both the enableDnsHostNames and enableDnsSupport attributes of your VPC to true. In addition, an Elastic IP address is a public IPv4 address, which is reachable from the Internet and hence, it violates the requirement that the database server should only be accessible within your associated VPCs.

 

References:

https://docs.aws.amazon.com/vpc/latest/userguide/vpc-dns.html#vpc-dns-support

https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/hosted-zones-private.html

 

Check out these Amazon VPC and Route 53 Cheat Sheets:

https://tutorialsdojo.com/amazon-vpc/

https://tutorialsdojo.com/amazon-route-53/


32. Question
Category: CSAP – Operational Excellence and Automation
A company is hosting its flagship product page on a three-tier web application in its on-premises data center. The popularity of the last product launch attracted a sudden surge of traffic to its site, which caused some downtime that resulted in a significant impact on the product’s sales volume. The management decided to move the application to AWS. The application uses a MySQL database and is written in the .NET Framework. The team used the AWS Application Discovery Service Agentless Collector to inventory the existing application and its database dependencies. The Solutions Architect must design a highly available and scalable infrastructure to handle the demand of 300,000 peak users.

Which of the following design options would satisfy the above requirements while being cost-effective?

Launch an AWS CloudFormation stack that contains an Amazon ECS cluster that spans multiple Availability Zones using Spot Instances. Create an Application Load Balancer in front of the ECS cluster. Use the stack to launch an Amazon RDS MySQL database in a Multi-AZ configuration with a “snapshot” deletion policy. Create an Amazon Route 53 zone entry for the company’s domain name with an Alias record pointed to the ALB.

Create an AWS Elastic Beanstalk application with an Auto Scaling group of Amazon EC2 instances as web servers that spans two separate regions. Put the EC2 instances behind an Application Load Balancer in each region. Launch a Multi-AZ Amazon Aurora MySQL database with a cross-region read replica to the other region. Create zone entries in Amazon Route 53 with a geoproximity routing policy to direct the traffic between the two regions.
Create an AWS Elastic Beanstalk application that contains a web server tier and an Amazon RDS MySQL Multi-AZ database tier. The web server tier should launch a fleet of Amazon EC2 Auto Scaling Groups spanning multiple Availability Zones and behind a Network Load Balancer. Create an Amazon Route 53 zone entry for the company’s domain name with an Alias record pointed to the NLB.
Launch an AWS CloudFormation stack that contains an Auto Scaling Group of Amazon EC2 instances spanning multiple Availability Zones that are behind an Application Load Balancer. Use the stack to launch an Amazon Aurora MySQL database cluster in a Multi-AZ configuration with a “retain” deletion policy. Create an Amazon Route 53 zone entry for the company’s domain name with an Alias record pointed to the ALB.
Incorrect
AWS CloudFormation gives you an easy way to model a collection of related AWS resources, provision them quickly and consistently, and manage them throughout their lifecycles by treating infrastructure as code. A CloudFormation template describes your desired resources and their dependencies so you can launch and configure them together as a stack.

In CloudFormation, the AWS::AutoScaling::AutoScalingGroup resource defines an Amazon EC2 Auto Scaling group, which is a collection of Amazon EC2 instances that are treated as a logical grouping for the purposes of automatic scaling and management.

Elastic Load Balancing is used to automatically distribute your incoming application traffic across all the EC2 instances that you are running. You can use Elastic Load Balancing to manage incoming requests by optimally routing traffic so that no one instance is overwhelmed.

AWS CloudFormation Nested Stacks

To use Elastic Load Balancing with your Auto Scaling group, you attach the load balancer to your Auto Scaling group to register the group with the load balancer. Your load balancer acts as a single point of contact for all incoming web traffic to your Auto Scaling group. An Application Load Balancer is ideal for this scenario as it routes and load-balances at the application layer (HTTP/HTTPS) and supports path-based routing.

On CloudFormation, you can set the RDS DeletionPolicy as “Retain,” which keeps the resource without deleting it or its contents when its stack is deleted. This is helpful in the event that the stack is deleted and you need to quickly provision a new stack. You can quickly use the retained RDS instance from the old stack.

Hence, the correct answer is: Launch an AWS CloudFormation stack that contains an Auto Scaling Group of Amazon EC2 instances spanning multiple Availability Zones that are behind an Application Load Balancer. Use the stack to launch an Amazon Aurora MySQL database cluster in a Multi-AZ configuration with a “retain” deletion policy. Create an Amazon Route 53 zone entry for the company’s domain name with an Alias record pointed to the ALB.

The option that says: Create an AWS Elastic Beanstalk application that contains a web server tier and an Amazon RDS MySQL Multi-AZ database tier. The web server tier should launch a fleet of Amazon EC2 Auto Scaling Groups spanning multiple Availability Zones and behind a Network Load Balancer. Create an Amazon Route 53 zone entry for the company’s domain name with an Alias record pointed to the NLBis incorrect. Network Load Balancer (NLB) is typically used for TCP traffic (Layer 4) and is not suitable for handling web applications that work on HTTP/HTTPS (Layer 7) traffic. Moreover, when you’re working with web applications, it’s typical to implement routing decisions based on HTTP attributes like query parameters, headers, or cookies, a functionality that NLBs do not support due to their Layer 4 operational limitations.

The option that says: Create an AWS Elastic Beanstalk application with an Auto Scaling group of Amazon EC2 instances as web servers that spans two separate regions. Put the EC2 instances behind an Application Load Balancer in each region. Launch a Multi-AZ Amazon Aurora MySQL database with a cross-region read replica to the other region. Create zone entries in Amazon Route 53 with a geoproximity routing policy to direct the traffic between the two regions is incorrect. Creating two Auto Scaling groups in separate regions is unnecessary and expensive. Distributing the EC2 instance in multiple Availability Zones is enough to handle the traffic. In this setup, the database in the second region is a read-replica only, so any writes to the database will have to be sent to the main region’s RDS instance.

The option that says: Launch an AWS CloudFormation stack that contains an Amazon ECS cluster that spans multiple Availability Zones using Spot Instances. Create an Application Load Balancer in front of the ECS cluster. Use the stack to launch an Amazon RDS MySQL database in a Multi-AZ configuration with a “snapshot” deletion policy. Create an Amazon Route 53 zone entry for the company’s domain name with an Alias record pointed to the ALB is incorrect. Although the Spot instance provides good cost savings for the web tier, the reliability of the site will suffer as the Spot instances are usually reclaimed by AWS based on the supply and demand of its global computing capacity. The “snapshot” deletion policy on the database tier is also not ideal, as this will require a significant time to restore if you delete the CloudFormation stack.

 

References:

https://aws.amazon.com/cloudformation/

https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-properties-as-group.html

https://docs.aws.amazon.com/autoscaling/ec2/userguide/autoscaling-load-balancer.html

https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-attribute-deletionpolicy.html

https://aws.amazon.com/blogs/aws/parallel-stack-processing-and-nested-stack-updates-for-aws-cloudformation/

 

Check out these Cheat Sheets:

https://tutorialsdojo.com/amazon-relational-database-service-amazon-rds/

https://tutorialsdojo.com/aws-elastic-load-balancing-elb/

https://tutorialsdojo.com/aws-cloudformation/


33. Question
Category: CSAP – Resilience, Migration, and Business Continuity
A retail company hosts its web application on an Auto Scaling group of Amazon EC2 instances deployed across multiple Availability Zones. The Auto Scaling group is configured to maintain a minimum EC2 cluster size and automatically replace unhealthy instances. The EC2 instances are behind an Application Load Balancer so that the load can be spread evenly on all instances. The application target group health check is configured with a fixed HTTP page that queries a dummy item on the database. The web application connects to a Multi-AZ Amazon RDS MySQL instance. A recent outage caused a major loss to the company’s revenue. Upon investigation, it was found that the web server metrics are within the normal range but the database CPU usage is very high, causing the EC2 health checks to timeout. Failing the health checks, the Auto Scaling group continuously replaced the unhealthy instances thus causing the downtime.

Which of the following options should the Solution Architect implement to prevent this from happening again and allow the application to handle more traffic in the future? (Select TWO.)

Change the target group health check to a simple HTML page instead of a page that queries the database. Create an Amazon Route 53 health check for the database dummy item web page to ensure that the application works as expected. Set up an Amazon CloudWatch alarm to send a notification to Admins when the health check fails.
Reduce the load on the database tier by creating multiple read replicas for the Amazon RDS MySQL Multi-AZ cluster. Configure the web application to use the single reader endpoint of RDS for all read operations.
Create an Amazon CloudWatch alarm to monitor the Amazon RDS MySQL instance if it has a high-load or in impaired status. Set the alarm action to recover the RDS instance. This will automatically reboot the database to reset the queries.
Reduce the load on the database tier by creating an Amazon ElastiCache cluster to cache frequently requested database queries. Configure the application to use this cache when querying the RDS MySQL instance.
Change the target group health check to use a TCP check on the EC2 instances instead of a page that queries the database. Create an Amazon Route 53 health check for the database dummy item web page to ensure that the application works as expected. Set up an Amazon CloudWatch alarm to send a notification to Admins when the health check fails.
Incorrect
Amazon Route 53 health checks monitor the health and performance of your web applications, web servers, and other resources. Each health check that you create can monitor one of the following:

The health of a specified resource, such as a web server – You can configure a health check that monitors an endpoint that you specify either by IP address or by the domain name. At regular intervals that you specify, Route 53 submits automated requests over the Internet to your application. You can configure the health check to make requests similar to those that your users make, such as requesting a web page from a specific URL.

The status of other health checks – You can create a health check that monitors whether Route 53 considers other health checks healthy or unhealthy. One situation where this might be useful is when you have multiple resources that perform the same function, such as multiple web servers, and your chief concern is whether some minimum number of your resources are healthy.

The status of an Amazon CloudWatch alarm – You can create CloudWatch alarms that monitor the status of CloudWatch metrics, such as the number of throttled read events for an Amazon DynamoDB database or the number of Elastic Load Balancing hosts that are considered healthy.

After you create a health check, you can get the status of the health check, get notifications when the status changes, and configure DNS failover. To improve resiliency and availability, Route 53 doesn’t wait for the CloudWatch alarm to go into the ALARM state. The status of a health check changes from healthy to unhealthy based on the data stream and on the criteria in the CloudWatch alarm.



Your Application Load Balancer periodically sends requests to its registered targets to test their status. These tests are called health checks. Each load balancer node routes requests only to the healthy targets in the enabled Availability Zones for the load balancer. Each load balancer node checks the health of each target, using the health check settings for the target groups with which the target is registered. After your target is registered, it must pass one health check to be considered healthy. After each health check is completed, the load balancer node closes the connection that was established for the health check. If a target group contains only unhealthy registered targets, the load balancer nodes route requests across its unhealthy targets.

Each health check will be executed at configured intervals to all the EC2 instances so if the health check query page involves a database query, there will be several simultaneous queries to the database. This can increase the load of your database tier if there are many EC2 instances and the health check interval period is very quick.

Amazon ElastiCache is a web service that makes it easy to set up, manage, and scale a distributed in-memory data store or cache environment in the cloud. It provides a high-performance, scalable, and cost-effective caching solution. At the same time, it helps remove the complexity associated with deploying and managing a distributed cache environment.

ElastiCache for Memcached has multiple features to enhance reliability for critical production deployments:

– Automatic detection and recovery from cache node failures.

– Automatic discovery of nodes within a cluster enabled for automatic discovery so that no changes need to be made to your application when you add or remove nodes.

– Flexible Availability Zone placement of nodes and clusters.

– Integration with other AWS services such as Amazon EC2, Amazon CloudWatch, AWS CloudTrail, and Amazon SNS to provide a secure, high-performance, managed in-memory caching solution.

The option that says: Change the target group health check to a simple HTML page instead of a page that queries the database. Create an Amazon Route 53 health check for the database dummy item web page to ensure that the application works as expected. Set up an Amazon CloudWatch alarm to send a notification to Admins when the health check fails is correct. Changing the target group health check to a simple HTML page will reduce the queries to the database tier. The Route 53 health check can act as the “external” check on a specific page that queries the database to ensure that the application is working as expected. The Route 53 health check has an overall lower request count compared to using the target group health check.

The option that says: Reduce the load on the database tier by creating an Amazon ElastiCache cluster to cache frequently requested database queries. Configure the application to use this cache when querying the RDS MySQL instance is correct. Since this is a retail web application, most of the queries will be read-intensive as customers are searching for products. ElastiCache is effective at caching frequent requests, which overall improves the application response time and reduces database queries.

The option that says: Reduce the load on the database tier by creating multiple read replicas for the Amazon RDS MySQL Multi-AZ cluster. Configure the web application to use the single reader endpoint of RDS for all read operations is incorrect. This may be possible because creating read replicas is recommended to increase the read performance of an RDS cluster. However, this option does not resolve the original intention to reduce the number of repetitive queries hitting the database.

The option that says: Change the target group health check to use a TCP check on the EC2 instances instead of a page that queries the database. Create an Amazon Route 53 health check for the database dummy item web page to ensure that the application works as expected. Set up an Amazon CloudWatch alarm to send a notification to Admins when the health check fails is incorrect. An Application Load Balancer does not support a TCP health check. ALB only supports HTTP and HTTPS target health checks.

The option that says: Create an Amazon CloudWatch alarm to monitor the Amazon RDS MySQL instance if it has a high-load or in impaired status. Set the alarm action to recover the RDS instance. This will automatically reboot the database to reset the queries is incorrect. Recovering the database instance results in downtime. If you have the Multi-AZ enabled, the standby database will shoulder all the load causing it to crash too. It is better to scale the database by creating read replicas or adding an ElastiCache cluster in front of it.

 

References:

https://docs.aws.amazon.com/elasticloadbalancing/latest/application/target-group-health-checks.html

https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/dns-failover.html

https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/health-checks-types.html

https://docs.aws.amazon.com/AmazonElastiCache/latest/mem-ug/WhatIs.html

 

Check out these Amazon ElastiCache and Amazon RDS Cheat Sheets:

https://tutorialsdojo.com/amazon-elasticache/

https://tutorialsdojo.com/amazon-relational-database-service-amazon-rds/


34. Question
Category: CSAP – Architecture Design and Implementation Built for the Cloud
A company uses computer simulations for modeling weather patterns in a certain country. The simulations generate terabytes of data, which is stored in a MySQL 8.0 database that runs in an Amazon EC2 instance. A Ruby on Rails application is hosted on a separate EC2 instance to process the data. The current database size is 16 TiB and is expected to grow as more complex simulations are created continuously. The facility wants to re-architect its infrastructure to be highly scalable and highly available as they need to run the application reliably 24×7.

Which of the following is the MOST cost-effective solution that can satisfy the above requirements?

Purchase Reserved Amazon EC2 instances for the application instance and database instances to save costs. Create an EC2 Auto Scaling group with Multi-AZ configuration behind a load balancer for the application tier. Implement a “source-replica” setup for your database tier. Use Logical Volume Management on the database instances to easily attach new EBS volumes and expand the file system.
Convert the application tier to Lambda@Edge functions for high availability, scalability, and cost-effectiveness. Migrate the MySQL database to an Amazon RDS MySQL instance with Multi-AZ enabled. Enable storage autoscaling on the RDS instance.
Configure your application tier to run on an Auto Scaling group of smaller sized EC2 instances behind an Application Load Balancer. Purchase reserved EC2 instances for fixed capacity and let the Auto Scaling instances run on demand. Migrate the MySQL database to an Amazon RDS MySQL instance with Multi-AZ enabled. Adjust the RDS Storage volume manually as demand increases.
Configure your application tier to run on an Auto Scaling group of smaller sized EC2 instances behind an Application Load Balancer. Purchase Reserved EC2 instances for fixed capacity and let the Auto Scaling instances run on demand. Migrate the MySQL database to Amazon Aurora. Create a read-replica on another Availability Zone of the Aurora instance for high availability.
Incorrect
You can launch and automatically scale a fleet of On-Demand Instances and Spot Instances within a single Auto Scaling group. In addition to receiving discounts for using Spot Instances, you can use Reserved Instances or a Savings Plan to receive discounted rates of the regular On-Demand Instance pricing. All of these factors combined help you to optimize your cost savings for Amazon EC2 instances, while making sure that you obtain the desired scale and performance for your application.



Amazon Aurora storage automatically scales with the data in your cluster volume. As your data grows, your cluster volume storage expands up to a maximum of 128 tebibytes (TiB). Even though an Aurora cluster volume can scale up in size to many tebibytes, you are only charged for the space that you use in the volume. The mechanism for determining billed storage space depends on the version of your Aurora cluster. Aurora stores copies of the data in a DB cluster across multiple Availability Zones in a single AWS Region. Aurora stores these copies regardless of whether the instances in the DB cluster span multiple Availability Zones. However, you still need to create a read-replica for the high availability of the Aurora DB instance. A single read-replica is enough to quickly recover the database in case the primary instance fails.

Therefore, the correct answer is: Configure your application tier to run on an Auto Scaling group of smaller sized EC2 instances behind an Application Load Balancer. Purchase Reserved EC2 instances for fixed capacity and let the Auto Scaling instances to run on demand. Migrate the MySQL database to Amazon Aurora. Create a read-replica on another Availability Zone of the Aurora instance for high-availability.

The option that says: Purchase Reserved Amazon EC2 instances for the application instance and database instances to save costs. Create an EC2 Auto Scaling group with Multi-AZ configuration behind a load balancer for the application tier. Implement a “source-replica” setup for your database tier. Use Logical Volume Management on the database instances to easily attach new EBS volumes and expand the file system is incorrect because running your own MySQL server on an EC2 instance entails significant management overhead. This is not scalable because you need to manually resize and configure the EC2 instance as you will eventually need more compute or storage capacity in the future. A better solution is to use Amazon Aurora instead.

The option that says: Convert the application tier to Lambda@Edge functions for high availability, scalability, and cost-effectiveness. Migrate the MySQL database to an Amazon RDS MySQL instance with Multi-AZ enabled. Enable storage autoscaling on the RDS instance is incorrect. Although it is true that MySQL RDS instances can support storage autoscaling for up to 64TiB, using Lambda@Edge to run the application is not warranted. Lambda@Edge is just an extension of AWS Lambda that customizes the content of what Amazon CloudFront delivers. It is not stated in the scenario that the application is used globally. This would be a viable option if you convert your application to Docker-based containers and run them on Amazon ECS.

The option that says: Configure your application tier to run on an Auto Scaling group of smaller sized EC2 instances behind an Application Load Balancer. Purchase reserved EC2 instances for fixed capacity and let the Auto Scaling instances to run on demand. Migrate the MySQL database to an Amazon RDS MySQL instance with Multi-AZ enabled. Adjust the RDS Storage volume manually as demand increases is incorrect. You don’t have to manually adjust storage volume because storage auto-scaling is supported by Amazon RDS. You just have to enable the storage auto-scaling option. Amazon Aurora as it automatically scales disk storage by default.

 

References:

https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Aurora.Overview.StorageReliability.html

https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Concepts.AuroraHighAvailability.html

https://aws.amazon.com/about-aws/whats-new/2019/05/amazon-rds-mysql-mariadb-postgresql-64tib-support/

https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_PIOPS.StorageTypes.html

 

Check out this Amazon RDS Cheat Sheet:

https://tutorialsdojo.com/amazon-relational-database-service-amazon-rds/


35. Question
Category: CSAP – Operational Excellence and Automation
A company needs a deployment solution for its application that is hosted on the AWS cloud. To securely collaborate on aggregate data analysis with its external partners without sharing raw data, the company utilizes AWS Clean Rooms. The company has the following requirements for the application: 

The instances must have 500GB worth of static dataset that is accessible for the application uponboot-upp.

The instances must be able to scale out or scale in depending on the traffic load of the application.

The Development team must have a quick and automated way to deploy the code updates several times during the day.

Security patches for the vulnerabilities on the operating system (OS) must be installed within 48 hours of release.

Which of the following solutions should the Solutions Architect implement to meet the company requirements while being cost-effective?

Create an Auto Scaling group of Amazon EC2 instances using the Amazon Linux AMI. Install the application on the EC2 instances. Replace the existing instances as soon as AWS releases a new Amazon Linux AMI version. Write a user data script that will download the 500 GB static dataset from an Amazon S3 bucket. Deploy the new version of the application to the instances using AWS CodeDeploy.
Create an Auto Scaling group of Amazon EC2 instances using the Amazon Linux AMI. Install the application on the EC2 instances. Write a user data script that will download the 500 GB static dataset from an Amazon S3 bucket. Use AWS Systems Manager to install the OS patches as soon as they are released. Deploy the new version of the application to the instances using AWS CodeDeploy.
Install OS patches and create a new AMI using AWS Systems Manager. Use this new AMI for the Auto Scaling group of Amazon EC2 instances and replace the existing instances. Deploy the new version of the application to the instances using AWS CodeDeploy. Mount an Amazon EFS volume containing the static dataset on the instances upon boot-up.
Install OS patches and create a new AMI using AWS Systems Manager. Use this new AMI for the Auto Scaling group of Amazon EC2 instances and replace the existing instances. Create a scheduled batch job that will run every night to deploy the new application version and install the OS patches. Mount an Amazon EFS volume containing the static dataset on the instances upon boot-up.
Incorrect
AWS Systems Manager Patch Manager automates the process of patching managed instances with both security-related and other types of updates. You can use Patch Manager to apply patches for both operating systems and applications. You can use Patch Manager to install Service Packs on Windows instances and perform minor version upgrades on Linux instances.

Patch Manager uses patch baselines, which include rules for auto-approving patches within days of their release, as well as a list of approved and rejected patches. You can install patches on a regular basis by scheduling patching to run as a Systems Manager maintenance window task.

AWS Systems Manager Automation simplifies common maintenance and deployment tasks of Amazon EC2 instances and other AWS resources. Automation enables you to do the following:

– Build automations to configure and manage instances and AWS resources.

– Create custom runbooks or use pre-defined runbooks maintained by AWS.

– Receive notifications about Automation tasks and runbooks by using Amazon EventBridge.

– Monitor Automation progress and details by using the AWS Systems Manager console.

AWS Systems Manager Automation provides several runbooks with pre-defined steps that you can use to perform common tasks like restarting one or more EC2 instances or creating an Amazon Machine Image (AMI). A Systems Manager Automation runbook defines the actions that Systems Manager performs on your managed instances and other AWS resources when an automation runs. A runbook contains one or more steps that run in sequential order. Each step is built around a single action. Output from one step can be used as input in a later step.

AWS Systems Manager Automation custom AMI creation workflow diagram

Amazon Elastic File System (Amazon EFS) provides a simple, scalable, fully managed elastic NFS file system for use with AWS Cloud services and on-premises resources. Amazon EFS has a simple web services interface that allows you to create and configure file systems quickly and easily. With Amazon EFS, you pay only for the storage used by your file system, and there is no minimum fee or setup cost. Amazon EFS oﬀers two storage classes, Standard and Infrequent Access. The Standard storage class is used to store frequently accessed files. The Infrequent Access (IA) storage class is a lower-cost storage class that’s designed for storing long-lived, infrequently accessed ﬁles cost-eﬀectively.

Amazon Elastic File System presents a standard file-system interface that supports full file-system access semantics. Using Network File System (NFS) version 4.1 (NFSv4.1), you can mount your Amazon EFS file system on any Amazon Elastic Compute Cloud (Amazon EC2) Linux-based instance. After your system is mounted, you can work with the files and directories just as you do with a local file system.

Hence, the correct answer is: Install OS patches and create a new AMI using AWS Systems Manager. Use this new AMI for the Auto Scaling group of Amazon EC2 instances and replace the existing instances. Deploy the new version of the application to the instances using AWS CodeDeploy. Mount an Amazon EFS volume containing the static dataset on the instances upon boot-up.

The option that says: Install OS patches and create a new AMI using AWS Systems Manager. Use this new AMI for the Auto Scaling group of Amazon EC2 instances and replace the existing instances. Create a scheduled batch job that will run every night to deploy the new application version and install the OS patches. Mount an Amazon EFS volume containing the static dataset on the instances upon boot-up is incorrect. The OS patches can be installed every night, but it is not suitable for the application deployment. A batch job is not suitable for the application deployment, as the Developers must deploy several times during the day.

The option that says: Create an Auto Scaling group of Amazon EC2 instances using the Amazon Linux AMI. Install the application on the EC2 instances. Write a user data script that will download the 500 GB static dataset from an Amazon S3 bucket. Use AWS Systems Manager to install the OS patches as soon as they are released. Deploy the new version of the application to the instances using AWS CodeDeploy is incorrect. Although Amazon S3 may seem more cost-effective than Amazon EFS in storing static content, the Amazon EC2 instances will have to download the dataset to their local EBS volumes. Attaching 500GB EBS volumes on each of the EC2 instances is more expensive compared to just using a single EFS volume mounted on all EC2 instances at boot-up.

The option that says: Create an Auto Scaling group of Amazon EC2 instances using the Amazon Linux AMI. Install the application on the EC2 instances. Replace the existing instances as soon as AWS releases a new Amazon Linux AMI version. Write a user data script that will download the 500 GB static dataset from an Amazon S3 bucket. Deploy the new version of the application to the instances using AWS CodeDeploy is incorrect. The Amazon Linux AMI is patched for security vulnerabilities and OS minor versions. However, each new version usually takes weeks or months depending on Amazon’s release cycle.

 

References:

https://docs.aws.amazon.com/systems-manager/latest/userguide/systems-manager-automation.html

https://docs.aws.amazon.com/systems-manager/latest/userguide/systems-manager-patch.html

https://docs.aws.amazon.com/systems-manager/latest/userguide/automation-documents.html

https://docs.aws.amazon.com/efs/latest/ug/whatisefs.html

 

Check out these AWS Systems Manager and Amazon EFS Cheat Sheets:

https://tutorialsdojo.com/aws-systems-manager/

https://tutorialsdojo.com/amazon-efs/


36. Question
Category: CSAP – Resilience, Migration, and Business Continuity
A company runs a three-tier web application on several virtual machines in an on-premises data center. To securely manage credentials for the microservices, the engineering team leverages Amazon EKS Pod Identity. The company plans to migrate the application to AWS to improve scalability, resiliency, and operational efficiency.

The migration process must meet the following requirements:

Import the on-premises virtual machine workloads to AWS.

Continuously synchronize changes from the on-premises servers to AWS until the production cutover is complete.

Minimize downtime during production cutover.

Migrate both the root volumes and data volumes that contain terabytes of data.

Use a solution with minimal operational overhead.

Which solution is recommended to meet these requirements?

Use AWS Transform MGN to migrate the virtual machines to AWS. Install the AWS Replication Agent on each server in the application tiers to continuously replicate the root volumes and data volumes to AWS. Launch test instances from the replicated servers, validate the application, and then perform a cutover to launch updated Amazon EC2 instances.
Write an AWS CLI script that uses VM Import/Export to migrate the virtual machines. Schedule the script to run at regular intervals to synchronize the changes from the on-premises environment to AWS. Launch Amazon EC2 instances based on the images created from VM Import/Export. After successful testing, re-run the script to perform a final replication before the cutover. Launch new instances based on the updated AMIs.
Use AWS Transform discovery and assessment capabilities to group the on-premises virtual machines as an application. Then use VM Import/Export with an AWS CLI script to import the VMs as AMIs. Schedule recurring VM imports to capture changes until cutover, and launch Amazon EC2 instances from the most recent imported AMIs.
Use AWS Transform MGN to migrate only the root volumes of the virtual machines to AWS. Import the data volumes separately by using the AWS CLI import-snapshot command. Launch Amazon EC2 instances from the migrated root volumes and attach the imported data volumes. After testing, perform a final replication before cutover and attach the updated data volumes.
Incorrect
AWS Transform MGN, formerly known as AWS Application Migration Service, is designed for lift-and-shift server migrations from physical, virtual, or cloud-based source servers to AWS. It continuously replicates source servers into the target AWS account, which helps reduce long cutover windows and supports migration with minimal downtime. This makes it suitable for moving existing virtual machines to Amazon EC2 without manually rebuilding the application stack.

Migration Workflow

For this scenario, AWS Transform MGN meets the requirement because it can replicate the on-premises virtual machines, including their root and supported data volumes, into AWS. The AWS Replication Agent is installed on each source server so changes from the on-premises environment are continuously synchronized to the AWS staging area until cutover. The company can launch test instances first, validate the three-tier application, and then launch cutover instances that reflect the most up-to-date state of the source servers.

This approach also has minimal operational overhead compared with manual VM import workflows. AWS Transform MGN manages ongoing replication, test launches, cutover launches, and migration lifecycle actions from the service console. It is primarily intended for rehosting workloads, so it is the recommended service when the goal is to migrate existing virtual machines to AWS with continuous block-level replication and a short cutover window.

Hence, the correct answer is: Use AWS Transform MGN to migrate the virtual machines to AWS. Install the AWS Replication Agent on each server in the application tiers to continuously replicate the root volumes and data volumes to AWS. Launch test instances from the replicated servers, validate the application, and then perform a cutover to launch updated Amazon EC2 instances.

The option that says: Write an AWS CLI script that uses VM Import/Export to migrate the virtual machines. Schedule the script to run at regular intervals to synchronize the changes from the on-premises environment to AWS. Launch Amazon EC2 instances based on the images created from VM Import/Export. After successful testing, re-run the script to perform a final replication before the cutover. Launch new instances based on the updated AMIs is incorrect. AWS VM Import/Export does not support syncing incremental changes from the on-premises environment to AWS. You will need to import the VM again as a whole after you make changes to the on-premises environment. This requires a lot of time and adds more operational overhead.

The option that says: Use AWS Transform MGN to migrate only the root volumes of the virtual machines to AWS. Import the data volumes separately by using the AWS CLI import-snapshot command. Launch Amazon EC2 instances from the migrated root volumes and attach the imported data volumes. After testing, perform a final replication before cutover and attach the updated data volumes is incorrect. Separating root volume migration from data volume migration adds complexity and increases the risk of inconsistent server state. AWS Transform MGN can replicate supported block devices as part of the source server replication process, so importing data volumes separately is not necessary for this requirement.

The option that says: Use AWS Transform discovery and assessment capabilities to group the on-premises virtual machines as an application. Then use VM Import/Export with an AWS CLI script to import the VMs as AMIs. Schedule recurring VM imports to capture changes until cutover, and launch Amazon EC2 instances from the most recent imported AMIs is incorrect because discovery and assessment can help with planning, but VM Import/Export does not replace a managed migration service for ongoing replication and low-downtime cutover. This option only creates a manual import cycle, which is just more operationally heavy and less suitable for synchronizing terabytes of changing data until production cutover.

 

References:

https://docs.aws.amazon.com/mgn/latest/ug/what-is-mgn.html

https://aws.amazon.com/application-migration-service/

https://docs.aws.amazon.com/mgn/latest/ug/launch-cutover.html

https://docs.aws.amazon.com/mgn/latest/ug/launching-target-servers.html

 

Check out this AWS Transform MGN Cheat Sheet:

https://tutorialsdojo.com/aws-application-migration-service/


37. Question
Category: CSAP – Resilience, Migration, and Business Continuity
A company recently adopted a hybrid cloud architecture, requiring the migration of databases from an on-premises data center to AWS. One of the applications requires a heterogeneous database migration, specifically transforming an on-premises Oracle database to PostgreSQL. To accomplish this, a schema and code transformation must be completed prior to migrating the data.

Which of the following options is the most suitable approach to migrate the database in AWS?

Migrate the database from your on-premises data center using the AWS Transform MGN. Afterward, use the AWS Database Migration Service to convert and migrate your data to Amazon RDS for PostgreSQL database.
Use the AWS Schema Conversion Tool (SCT) to convert the source schema and code to match the target database. Migrate the data using the AWS Database Migration Service (AWS DMS) from the source database to Amazon RDS for PostgreSQL.
Use AWS Glue to convert the source schema and code to match that of the target PostgreSQL database in Amazon RDS. Use AWS Step Functions to orchestrate Glue ETL jobs that migrate data from the source database to the target database.
Use the AWS Serverless Application Model (SAM) service to transform your database to PostgreSQL using AWS Lambda functions. Migrate the database to Amazon RDS using the AWS Database Migration Service (AWS DMS).
Incorrect
AWS Database Migration Service helps you migrate databases to AWS quickly and securely. The source database remains fully operational during the migration, minimizing downtime to applications that rely on the database. The AWS Database Migration Service can migrate your data to and from the most widely used commercial and open-source databases.

AWS Database Migration Service can migrate your data to and from most of the widely used commercial and open-source databases. It supports homogeneous migrations, such as Oracle to Oracle, as well as heterogeneous migrations between different database platforms, such as Oracle to Amazon Aurora. Migrations can be from on-premises databases to Amazon RDS or Amazon EC2, databases running on EC2 to RDS, or vice versa, as well as from one RDS database to another RDS database. It can also move data between SQL, NoSQL, and text-based targets.

AWS Database Migration Service

In heterogeneous database migrations, the source and target databases engines are different, like in the case of Oracle to Amazon Aurora, Oracle to PostgreSQL, or Microsoft SQL Server to MySQL migrations. In this case, the schema structure, data types, and database code of source and target databases can be quite different, requiring a schema and code transformation before the data migration starts. That makes heterogeneous migrations a two-step process.

Hence, the correct answer is: Use the AWS Schema Conversion Tool (SCT) to convert the source schema and code to match the target database. Migrate the data using the AWS Database Migration Service (AWS DMS) from the source database to Amazon RDS for PostgreSQL. AWS SCT is specifically designed to convert schemas, code objects, and database structures during heterogeneous migrations, while AWS DMS is used to migrate the actual data.

The option that says: Migrate the database from your on-premises data center using the AWS Transform MGN. Afterward, use the AWS Database Migration Service to convert and migrate your data to Amazon RDS for PostgreSQL database  is incorrect because AWS Transform MGN is primarily designed for lift-and-shift server migrations, not heterogeneous database schema conversion. AWS DMS can migrate and replicate the data, but it does not convert Oracle schemas, stored procedures, and database code into PostgreSQL-compatible objects by itself.

The option that says: Use AWS Glue to convert the source schema and code to match that of the target PostgreSQL database in Amazon RDS. Use AWS Step Functions to orchestrate Glue ETL jobs that migrate data from the source database to the target database is incorrect because AWS Glue is an ETL service typically used for data integration and transformation. It is not intended to perform database schema and code conversion for heterogeneous database migrations. AWS SCT is the dedicated service for this purpose.

The option that says: Use the AWS Serverless Application Model (SAM) service to transform your database to PostgreSQL using AWS Lambda functions. Migrate the database to Amazon RDS using the AWS Database Migration Service (AWS DMS) is incorrect. The Serverless Application Model (SAM) is an open-source framework that is primarily used to build serverless applications on AWS, and not for database migration.

 

References:

https://aws.amazon.com/dms/

https://aws.amazon.com/cloud-migration/

 

Check out these AWS Migration Cheat Sheets:

https://tutorialsdojo.com/aws-database-migration-service/

https://tutorialsdojo.com/aws-migration-strategies-the-6-rs/


38. Question
Category: CSAP – Cost-Optimized Architecture Design
A graphic design startup uses multiple Amazon S3 buckets to store high-resolution media files for its digital artworks. After securing a partnership deal with a leading media company, the two parties will share digital resources with one another as part of the contract. The media company frequently performs multiple object retrievals from the S3 buckets every day, which increases the startup’s data transfer costs.

What should be implemented to help the startup lower its operational costs?

Enable the Requester Pays feature in all of the startup's S3 buckets to make the media company pay the cost of the data transfer from the buckets.
Provide cross-account access for the media company, which has permissions to access content in the S3 bucket. Cross-account retrieval of S3 objects is charged to the account that made the request.

Advise the media company to create their own S3 bucket. Then run the aws s3 sync s3://sourcebucket s3://destinationbucket command to copy the objects from their S3 bucket to the other party’s S3 bucket. In this way, future retrievals can be made from the media company’s S3 bucket instead.
Create a new billing account for the social media company by using AWS Organizations. Apply SCPs on the organization to ensure that each account has access only to its own resources and not to each other's S3 buckets.
Incorrect
In general, bucket owners pay for all Amazon S3 storage and data transfer costs associated with their bucket. A bucket owner, however, can configure a bucket to be a Requester Pays bucket. With Requester Pays buckets, the requester, instead of the bucket owner, pays the cost of the request and the data download from the bucket. The bucket owner always pays the cost of storing data.

Editing requester pays in AWS console

You must authenticate all requests involving Requester Pays buckets. The request authentication enables Amazon S3 to identify and charge the requester for their use of the Requester Pays bucket. After you configure a bucket to be a Requester Pays bucket, requesters must include x-amz-request-payer in their requests either in the header for POST, GET, and HEAD requests or as a parameter in a REST request to show that they understand that they will be charged for the request and the data download.

Hence, the correct answer is: enable the Requester Pays feature in all of the startup’s S3 buckets to make the media company pay the cost of the data transfer from the buckets.

The option that says: Advise the media company to create their own S3 bucket. Then run the aws s3 sync s3://sourcebucket s3://destinationbucket command to copy the objects from their S3 bucket to the other party’s S3 bucket. In this way, future retrievals can be made from the media company’s S3 bucket instead is incorrect because sharing all the assets of the startup with the media typically entails a lot of costs, considering that you will be charged for the data transfer charges made during the sync process.

The option that says: Create a new billing account for the social media company by using AWS Organizations. Apply SCPs on the organization to ensure that each account has access only to its own resources and not to each other’s S3 buckets is incorrect because AWS Organizations does not primarily create a separate billing account for every account under it. Instead, what AWS Organizations has is consolidated billing. You can use the consolidated billing feature in AWS Organizations to consolidate billing and payment for multiple AWS accounts. Every organization in AWS Organizations has a master account that pays the charges of all the member accounts.

The option that says: Provide cross-account access for the media company, which has permissions to access content in the S3 bucket. Cross-account retrieval of S3 objects is charged to the account that made the request is incorrect because cross-account access does not shoulder the charges that are made during S3 object requests. Unless Requester Pays is enabled on the bucket, the bucket owner is still the one that is charged.

 

References:

https://docs.aws.amazon.com/AmazonS3/latest/dev/RequesterPaysBuckets.html

https://docs.aws.amazon.com/AmazonS3/latest/userguide/RequesterPaysBuckets.html

 

Check out this Amazon S3 Cheat Sheet:

https://tutorialsdojo.com/amazon-s3/


39. Question
Category: CSAP – Security, Compliance, and Governance
A company hosts its online delivery system on a fleet of Amazon EC2 instances deployed in multiple Availability Zones in the ap-southeast-1 region. The instances are behind an Application Load Balancer that evenly distributes the load. The system is using a MySQL RDS instance to store the deliveries and transactions of the system. To ensure business continuity, the architect is instructed to set up a disaster recovery system in which the RTO must be less than 3 hours, and the RPO is 15 minutes when a system outage occurs. A pilot light environment was considered but would exceed the cost target, so a more economical approach is required. A system should also be implemented to automatically discover, classify, and protect any personally identifiable information (PII) or data store that contains one’s intellectual property.

As the Solutions Architect, which disaster recovery strategy should be used to achieve the required RTO and RPO targets in the most cost-effective manner?

Schedule 15-minute DB backups to Amazon Glacier. Store the transaction logs to an Amazon S3 bucket every 5 minutes. Use Amazon Macie to automatically discover, classify, and protect your sensitive data.
Schedule a database backup to AWS Storage Gateway every hour and store transaction logs to a separate Amazon S3 bucket every 5 minutes. Use AWS Shield to automatically discover, classify, and protect any personally identifiable information (PII) or intellectual property on your Storage Gateway.
Schedule a database backup to an Amazon S3 bucket every hour and store transaction logs to a separate S3 bucket every 5 minutes. Use Amazon Macie to automatically discover, classify, and protect your sensitive data.
Set up asynchronous replication in the database using a Multi-AZ deployments configuration. Use AWS Shield to automatically discover, classify, and protect any personally identifiable information (PII) or intellectual property from your Amazon RDS database.
Incorrect
Recovery time objective (RTO) is the time it takes after a disruption to restore a business process to its service level, as defined by the operational level agreement (OLA). For example, if a disaster occurs at 12:00 PM (noon) and the RTO is eight hours, the DR process should restore the business process to the acceptable service level by 8:00 PM.

Recovery point objective (RPO) is the acceptable amount of data loss measured in time. For example, if a disaster occurs at 12:00 PM (noon) and the RPO is one hour, the system should recover all data that was in the system before 11:00 AM. Data loss will span only one hour, between 11:00 AM and 12:00 PM (noon).

Amazon S3 is an ideal destination for backup data that might be needed quickly to perform a restore. Transferring data to and from Amazon S3 is typically done through the network and is therefore accessible from any location.

Migrating an on-premises MySQL database to an AWS MySQL DB instance via Amazon S3 backup

Amazon Macie is a security service that uses machine learning to automatically discover, classify, and protect sensitive data in AWS. Amazon Macie recognizes sensitive data such as personally identifiable information (PII) or intellectual property, and provides you with dashboards and alerts that give visibility into how this data is being accessed or moved. The fully managed service continuously monitors data access activity for anomalies and generates detailed alerts when it detects risk of unauthorized access or inadvertent data leaks.

Hence, the correct answer is: Schedule a database backup to an Amazon S3 bucket every hour and store transaction logs to a separate S3 bucket every 5 minutes. Use Amazon Macie to automatically discover, classify, and protect your sensitive data.

Using an S3 bucket makes data retrieval of the backups quicker. Since the transaction logs are stored in S3 every 5 minutes, this will help to restore the application to a state that is within the required RPO of 15 minutes.

The option that says: Schedule 15-minute DB backups to Amazon Glacier. Store the transaction logs to an Amazon S3 bucket every 5 minutes. Use Amazon Macie to automatically discover, classify, and protect your sensitive data is incorrect because retrieving the database backups from Amazon Glacier archives will normally take around 3 – 5 hours using the Standard Retrievals, and hence, this will not meet the RTO and RPO. Although you can use expedited retrievals, which can typically retrieve your archive within 1 – 5 minutes, this will entail additional cost and hence is not a cost-effective solution.

The option that says: Set up asynchronous replication in the database using a Multi-AZ deployments configuration. Use AWS Shield to automatically discover, classify, and protect any personally identifiable information (PII) or intellectual property from your Amazon RDS database is incorrect because asynchronous replication is only applicable for Read Replicas and not for a Multi-AZ deployment configuration. Although this will improve the availability of the RDS database, it won’t provide a better RTO or RPO, especially in the event of a regional outage since you can’t export a standby instance to another region. In addition, you have to use AWS Macie to protect your sensitive data in Amazon S3 and not AWS Shield.

The option that says: Schedule a database backup to AWS Storage Gateway every hour and store transaction logs to a separate Amazon S3 bucket every 5 minutes. Use AWS Shield to automatically discover, classify, and protect any personally identifiable information (PII) or intellectual property on your Storage Gateway is incorrect. AWS Storage Gateway is primarily used as a hybrid cloud storage service that connects your existing on-premises environments with the AWS Cloud. Although this can be a valid option, the scenario did not say that their architecture is hybrid or that they are using an on-premises data center. AWS Shield is primarily used to protect your resources from DDoS attacks, and not to automatically discover, classify, and protect any personally identifiable information (PII) or intellectual property.

 

References:

https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_PIT.html

https://docs.aws.amazon.com/macie/latest/user/data-classification.html

 

Check out this Amazon Macie Cheat Sheet:

https://tutorialsdojo.com/amazon-macie/


40. Question
Category: CSAP – Operational Excellence and Automation
A logistics company plans to host its web application on AWS so customers can track shipments worldwide. The web application will have a multi-tier setup. Amazon EC2 instances for the web and application layers, an Amazon S3 bucket for hosting static content, and a NoSQL database. The company plans to provision the resources in the us-east-1 region. The company also wants to have a second site hosted in the us-west-1 region for disaster recovery. The second site must have the same copy of data as the primary site, and the failover should be as quick as possible when the primary region becomes unavailable. Failing back to the primary region should be done automatically once it becomes available again. A multi‑site configuration is required where both regions must accept write operations to the database simultaneously.

Which of the following solutions should the Solutions Architect implement to meet the company requirements?

Create the same Auto Scaling group of EC2 instances for web and application tiers in both regions using AWS CloudFormation StackSets. Enable S3 Cross-Region Replication on the S3 bucket to asynchronously replicate the contents to the secondary region. Create Amazon Route 53 DNS zone entries with a failover routing policy and set the us-west-1 region as the secondary site. For the database tier, create an Amazon DynamoDB global table spanning both regions.
Create the same resources as an Auto Scaling group of EC2 instances for web and application tiers in both regions using AWS CloudFormation StackSets. Enable S3 Cross-Region Replication on the S3 bucket to asynchronously replicate the contents to the secondary region. Create an Amazon CloudFront distribution. Set the S3 bucket as the origin for static files and multi-origins for the web and application tiers. For the database tier, create an Amazon DynamoDB table in each region and regularly back up to an S3 bucket.
Create the same Auto Scaling group resources for EC2 instances for the web and application tiers in both regions using AWS CloudFormation StackSets. Enable S3 Cross-Region Replication on the S3 bucket to asynchronously replicate the contents to the secondary region. Create Amazon Route 53 DNS zone entries with a failover routing policy and set the us-west-1 region as the secondary site. For the database tier, create an Amazon Aurora global database spanning the two regions.
Provision the same Auto Scaling group of EC2 instances for web and application tiers in both regions using AWS Service Catalog. Enable S3 Cross-Region Replication on the S3 bucket to asynchronously replicate the contents to the secondary region. Ensure that Amazon Route 53 health check is enabled in the primary region and update the public DNS zone entry with the secondary region in case of an outage. For the database tier, create an Amazon RDS for MySQL and enable cross-region replication to create a read replica in the secondary region.
Incorrect
AWS CloudFormation helps AWS customers implement an Infrastructure as Code model. Instead of setting up their environments and applications by hand, they build a template and use it to create all of the necessary resources, collectively known as a CloudFormation stack. This model removes opportunities for manual error, increases efficiency, and ensures consistent configurations over time.

With Amazon CloudFormation StackSets, you can define an AWS resource configuration in a CloudFormation template and then roll it out across multiple AWS accounts and/or Regions with a couple of clicks. You can use this to set up a baseline level of AWS functionality that addresses the cross-account and cross-region scenarios. Once you have set this up, you can easily expand coverage to additional accounts and regions.

Amazon S3 Replication enables automatic, asynchronous copying of objects across Amazon S3 buckets. Buckets that are configured for object replication can be owned by the same AWS account or by different accounts. The objects may be replicated to a single destination bucket or multiple destination buckets. Destination buckets can be in different AWS Regions or within the same Region as the source bucket. Amazon S3 Cross-Region Replication (CRR) is used to copy objects across Amazon S3 buckets in different AWS Regions. CRR is helpful if you want to meet compliance requirements such as the need to have a copy of your data in another location.

Amazon DynamoDB global tables provide you with a fully managed, multi-region and multi-active database that delivers fast, local, read and write performance for massively scaled, global applications. Global tables replicate your DynamoDB tables automatically across your choice of AWS Regions. Global tables eliminate the difficult work of replicating data between Regions and resolving update conflicts, enabling you to focus on your application’s business logic. In addition, global tables enable your applications to stay highly available even in the unlikely event of isolation or degradation of an entire Region.

Global app with synchronized database replicas in North America, Europe, and Asia

Hence, the correct answer is: Create the same Auto Scaling group of EC2 instances for web and application tiers in both regions using AWS CloudFormation StackSets. Enable S3 Cross-Region Replication on the S3 bucket to asynchronously replicate the contents to the secondary region. Create Amazon Route 53 DNS zone entries with a failover routing policy and set the us-west-1 region as the secondary site. For the database tier, create an Amazon DynamoDB global table spanning both regions.

The option that says: Create the same Auto Scaling group resources for EC2 instances for the web and application tiers in both regions using AWS CloudFormation StackSets. Enable S3 Cross-Region Replication on the S3 bucket to asynchronously replicate the contents to the secondary region. Create Amazon Route 53 DNS zone entries with a failover routing policy and set the us-west-1 region as the secondary site. For the database tier, create an Amazon Aurora global database spanning the two regions is incorrect. The application is primarily designed for a NoSQL database, so a DynamoDB global table is recommended for this, not an Amazon Aurora global database.

The option that says: Provision the same Auto Scaling group of EC2 instances for web and application tiers in both regions using AWS Service Catalog. Enable S3 Cross-Region Replication on the S3 bucket to asynchronously replicate the contents to the secondary region. Ensure that Amazon Route 53 health check is enabled in the primary region and update the public DNS zone entry with the secondary region in case of an outage. For the database tier, create an Amazon RDS for MySQL and enable cross-region replication to create a read replica in the secondary region is incorrect. You don’t have to manually update the public DNS zone entry with the secondary region; you just have to configure the failover routing policy in Route 53 to automatically fail over to the secondary site and vice versa. MySQL is not recommended as the application is designed for a NoSQL database.

The option that says: Create the same resources as an Auto Scaling group of EC2 instances for web and application tiers in both regions using AWS CloudFormation StackSets. Enable S3 Cross-Region Replication on the S3 bucket to asynchronously replicate the contents to the secondary region. Create an Amazon CloudFront distribution. Set the S3 bucket as the origin for static files and multi-origins for the web and application tiers. For the database tier, create an Amazon DynamoDB table in each region and regularly back up to an S3 bucket is incorrect. You can’t reliably sync DynamoDB tables between two regions with backups from S3. There will be a delay in the backup and restore. You should use DynamoDB global tables instead.

 

References:

https://aws.amazon.com/blogs/aws/use-cloudformation-stacksets-to-provision-resources-across-multiple-aws-accounts-and-regions/

https://docs.aws.amazon.com/AmazonS3/latest/dev/replication.html

https://aws.amazon.com/dynamodb/global-tables/

 

Check out these Amazon S3, Amazon DynamoDB, and CloudFormation StackSet Cheat Sheets:

https://tutorialsdojo.com/amazon-dynamodb/

https://tutorialsdojo.com/amazon-s3/

https://tutorialsdojo.com/aws-cloudformation-stacksets-and-nested-stacks/


41. Question
Category: CSAP – Architecture Design and Implementation Built for the Cloud
A fashion startup is building a mobile app that showcases its latest accessories and gadgets. The marketing manager hired a famous model with millions of Instagram followers to promote the new products, and hence, it is expected that the app will be a huge hit once it is launched in the market. It must be able to automatically scale to handle millions of views of its static content and allow users to store photos of themselves wearing fashionable accessories, with a maximum of 100 characters for captions.

In this scenario, which solution would meet this requirement?

1. Use Cognito to handle user authentication and management.
2. Launch a DynamoDB table to store user data.
3. Create an S3 bucket to store all of the user photos and other static files.
4. Distribute the static content using CloudFront to improve scalability.
1. Use Cognito to handle user authentication and management.
2. Use an RDS database to store user data.
3. Create an S3 bucket to store all of the user photos and other static files.
4. Distribute the static content using CloudFront to improve scalability.
1. Set up a SAML 2.0-based Federation that lets users sign in to the app using a third-party identity provider such as Amazon, Google, or Facebook.
2. Set up an RDS database and an S3 bucket to store the photos.
3. Use the AssumeRoleWithWebIdentity API call to assume the IAM role containing the proper permissions to communicate with the RDS database.
4. Distribute the static content using S3 to improve scalability.
1. Configure an on-premises Active Directory (AD) server utilizing SAML 2.0 to manage the application users inside of the on-premises AD server.
2. Develop custom code that authenticates against the LDAP server.
3. Use DynamoDB as the main database of the app and S3 as the scalable object storage.
4. Grant an IAM role assigned to the STS token to allow the end-user to access the required data in the DynamoDB table.
5. Distribute the static content using CloudFront to improve scalability.
Incorrect
Amazon Cognito scales to millions of users and supports sign-in with social identity providers, such as Facebook, Google, and Amazon, and enterprise identity providers via SAML 2.0. Amazon S3 provides a scalable object storage solution. Amazon CloudFront is a Content  Delivery Network that helps your system handle millions of user views, and finally, DynamoDB is a scalable database that can handle millions of records.

Visual workflow for the correct answer.

In this scenario, the top priority is scalability to meet the upcoming surge of users of your mobile app. All of these services can provide the scalability that your mobile app needs.

Hence, the correct answer is:

1. Use Cognito to handle user authentication and management.

2. Launch a DynamoDB table to store user data.

3. Create an S3 bucket to store all of the user photos and other static files.

4. Distribute the static content using CloudFront to improve scalability.

The following option is incorrect because a SAML 2.0-based federation doesn’t use social media logins, and it is better to use CloudFront to distribute static content compared to an S3 bucket:

1. Set up a SAML 2.0-based Federation that lets users sign in to the app using a third-party identity provider such as Amazon, Google, or Facebook.

2. Set up an RDS database and an S3 bucket to store the photos.

3. Use the AssumeRoleWithWebIdentity API call to assume the IAM role containing the proper permissions to communicate with the RDS database.

4. Distribute the static content using S3 to improve scalability.

The following option is incorrect because using an on-premises Active Directory server is not a suitable solution for this scenario:

1. Configure an on-premises Active Directory (AD) server utilizing SAML 2.0 to manage the application users inside of the on-premises AD server.

2. Develop custom code that authenticates against the LDAP server.

3. Use DynamoDB as the main database of the app and S3 as the scalable object storage.

4. Grant an IAM role assigned to the STS token to allow the end-user to access the required data in the DynamoDB table.

5. Distribute the static content using CloudFront to improve scalability.

Remember that this is a public mobile app, and hence, it is better to set up a Web Identity Federation instead

The following option is incorrect because RDS is not as scalable as DynamoDB:

1. Use Cognito to handle user authentication and management.

2. Use an RDS database to store user data.

3. Create an S3 bucket to store all of the user photos and other static files.

4. Distribute the static content using CloudFront to improve scalability.

Based on the type of data you will be storing, a relational database like RDS is not suitable for storing simple data sets such as a 100-character caption, which does not need multiple tables or relational data models.

 

References:

https://aws.amazon.com/cognito/

https://aws.amazon.com/blogs/security/protect-public-clients-for-amazon-cognito-by-using-an-amazon-cloudfront-proxy/

https://aws.amazon.com/blogs/mobile/building-fine-grained-authorization-using-amazon-cognito-user-pools-groups/

 

Check out these Amazon Cognito and Amazon S3 Cheat Sheets:

https://tutorialsdojo.com/amazon-cognito/

https://tutorialsdojo.com/amazon-s3/


42. Question
Category: CSAP – Security, Compliance, and Governance
A private bank is hosting a secure web application that allows its agents to view highly sensitive information about the clients. The amount of traffic that the web app will receive is known and not expected to fluctuate. An SSL will be used as part of the application’s data security. The chief information security officer (CISO) is concerned about the security of the SSL private key. The CISO wants to ensure that the key cannot be accidentally or intentionally moved outside the corporate environment. The solutions architect is also concerned that the application logs might contain some sensitive information. The EBS volumes used to store the data are already encrypted. In this scenario, the application logs must be stored securely and durably so that they can only be decrypted by authorized employees.

Which of the following is the most suitable and highly available architecture that can meet all of the requirements?

Distribute traffic to a set of web servers using an Elastic Load Balancer that performs TCP load balancing. Use an AWS CloudHSM to perform the SSL transactions and deliver your application logs to a private Amazon S3 bucket using server-side encryption.
Distribute traffic to a set of web servers using an Elastic Load Balancer. To secure the SSL private key, upload the key to the load balancer and configure the load balancer to offload the SSL traffic. Lastly, write your application logs to an instance store volume that has been encrypted using a randomly generated AES key.
Distribute traffic to a set of web servers using an Elastic Load Balancer that performs TCP load balancing. Use CloudHSM deployed to two Availability Zones to perform the SSL transactions and deliver your application logs to a private Amazon S3 bucket using server-side encryption.
Distribute traffic to a set of web servers using an Elastic Load Balancer. Use TCP load balancing for the load balancer and configure your web servers to retrieve the SSL private key from a private Amazon S3 bucket on boot. Use another private Amazon S3 bucket to store your web server logs using Amazon S3 server-side encryption.
Incorrect
AWS CloudHSM is a cloud-based hardware security module (HSM) that enables you to easily generate and use your own encryption keys on the AWS Cloud. With CloudHSM, you can manage your own encryption keys and automate time-consuming administrative tasks for you, such as hardware provisioning, software patching, high-availability, and backups.



The correct answer is the option that says: Distribute traffic to a set of web servers using an Elastic Load Balancer that performs TCP load balancing. Use CloudHSM deployed to two Availability Zones to perform the SSL transactions and deliver your application logs to a private Amazon S3 bucket using server-side encryption. It uses CloudHSM for performing the SSL transaction without requiring any additional way of storing or managing the SSL private key. This is the most secure way of ensuring that the key will not be moved outside of the AWS environment. Also, it uses the highly available and durable S3 service for storing the logs. Take note that this option says “server-side encryption” and not “Amazon S3-Managed Encryption Keys”, which are two different things.

The option that says: Distribute traffic to a set of web servers using an Elastic Load Balancer. Use TCP load balancing for the load balancer and configure your web servers to retrieve the SSL private key from a private Amazon S3 bucket on boot. Use another private Amazon S3 bucket to store your web server logs using Amazon S3 server-side encryption is incorrect because it does not use a secure way of managing the SSL private key for the SSL transaction.

The option that says: Distribute traffic to a set of web servers using an Elastic Load Balancer. To secure the SSL private key, upload the key to the load balancer and configure the load balancer to offload the SSL traffic. Lastly, write your application logs to an instance store volume that has been encrypted using a randomly generated AES key is incorrect. The application logs are written to an ephemeral volume, which means that the data will be lost when the EC2 instance is terminated. Hence, this solution is neither durable nor secure.

The option that says: Distribute traffic to a set of web servers using an Elastic Load Balancer that performs TCP load balancing. Use an AWS CloudHSM to perform the SSL transactions and deliver your application logs to a private Amazon S3 bucket using server-side encryption is incorrect. Although it is almost similar to the correct option, the architecture did not explicitly say that the CloudHSM is deployed to multiple Availability Zones, which means that this architecture is not highly available compared with the correct option.

We deliberately designed the question to have this sort of ambiguity to make it more challenging as we know how hard the actual AWS SA Professional exam is. So in this case, the correct option does not say if it is using SSE-S3 or SSE-C. This is one of the trick part of this question. If it is using SSE-S3, then the current correct answer would definitely be wrong because AWS will be managing the AES-256 key.

However, if it uses SSE-C, then the AES-256 key would be managed by the authorized government employees only. Therefore, it is implied that the correct option is using SSE-C, instead of SSE-S3.

Remember that in SSE-C, when you upload an object, Amazon S3 uses the encryption key you provide to apply AES-256 encryption to your data and removes the encryption key from memory. Amazon S3 does not store the encryption key you provide. Instead, they store a randomly salted HMAC value of the encryption key in order to validate future requests. The salted HMAC value cannot be used to derive the value of the encryption key or to decrypt the contents of the encrypted object. That means, if you lose the encryption key, you lose the object.

 

References:

https://aws.amazon.com/cloudhsm/

https://docs.aws.amazon.com/cloudhsm/latest/userguide/ssl-offload.html

https://docs.aws.amazon.com/AmazonS3/latest/dev/ServerSideEncryptionCustomerKeys.html

https://docs.aws.amazon.com/AmazonS3/latest/dev/UsingServerSideEncryption.html

 

Check out this Amazon S3 Cheat Sheet:

https://tutorialsdojo.com/amazon-s3/


43. Question
Category: CSAP – Resilience, Migration, and Business Continuity
A global retail corporation is modernizing its data infrastructure by migrating its on-premises Microsoft SQL Server data warehouse, which contains approximately 60 TB of historical sales and inventory data, to Amazon Redshift. The warehouse receives incremental updates on a daily basis, with comprehensive data refreshes occurring at the end of each month. The entire migration must be completed within a 30-day window before the next scheduled monthly refresh is applied to the Redshift database. To avoid disrupting day-to-day business operations, the company has limited the available bandwidth for migration activities to only 50 Mbps of Internet connectivity.

Which of the following solutions BEST satisfies all the migration requirements while remaining the most cost-effective?

Reserve a slot at an AWS Data Transfer Terminal facility using the Data Transfer Terminal console. Export all data from the on‑premises SQL Server data warehouse to local storage equipment and bring it to the facility for upload. Once the data is ingested into an Amazon S3 bucket, create an Oracle Amazon RDS instance to import the data. Create an AWS Schema Conversion Tool (SCT) project with AWS DMS task to migrate the Oracle database to Redshift. Copy the missing daily updates from Oracle in the data center to the RDS for Oracle database over the Internet. Monitor and verify if the data migration is complete before the cutover.
Create a new Oracle Database on Amazon RDS. Configure AWS Site-to-Site VPN connection from the on-premises data center to the Amazon VPC. Configure replication from the on-premises database to RDS. Once replication is complete, create an AWS Schema Conversion Tool (SCT) project with AWS DMS task to migrate the Oracle database to Redshift. Monitor and verify if the data migration is complete before the cutover.
Reserve a slot at an AWS Data Transfer Terminal facility using the Data Transfer Terminal console. Use the AWS Schema Conversion Tool (SCT) to process the on-premises data warehouse schema and prepare the data for Redshift. Upload the bulk historical data directly at the Data Transfer Terminal facility into Amazon S3. Once the data is available in S3, use AWS SCT and AWS DMS tasks to migrate the data into Redshift. Configure ongoing replication tasks with DMS to capture daily incremental updates from the data warehouse. Monitor and verify that the migration is complete before the cutover.
Since you have a 30-day window for migration, configure VPN connectivity between AWS and the company's data center by provisioning a 1 Gbps AWS Direct Connect connection. Launch an Oracle Real Application Clusters (RAC) database on an Amazon EC2 instance and set it up to fetch and synchronize the data from the on-premises Oracle database. Once replication is complete, create an AWS DMS task on an AWS SCT project to migrate the Oracle database to Redshift. Monitor and verify if the data migration is complete before the cutover.
Incorrect
You can use the AWS Schema Conversion Tool (AWS SCT) to convert your existing database schema from one database engine to another. This tool allows you to convert both relational OLTP schemas and data warehouse schemas. The converted schema is compatible with various services, including Amazon Relational Database Service (Amazon RDS) for MySQL, MariaDB, Oracle, SQL Server, and PostgreSQL, as well as Amazon Aurora DB clusters and Amazon Redshift clusters. Additionally, the converted schema can be used with a database on an Amazon EC2 instance or stored as data in an Amazon S3 bucket.

Data Transfer Terminal

Large-scale data migrations can include many terabytes of information and can be slowed by network performance and by the sheer amount of data that has to be moved. The AWS Data Transfer Terminal is a network-ready physical location where you can bring your data storage devices for fast data transfer to and from your AWS Cloud services. This facility simplifies the process of uploading remotely captured data, making it more accessible.

To use the Data Transfer Terminal, schedule a reservation at one of the physical facilities through the AWS Management Console. Arrive at your scheduled time and upload your data to your AWS Cloud services using your own devices. Once your scheduled reservation is complete and you leave, the facility is secured and prepared for the next reservation.

When you use AWS SCT and an AWS Data Transfer Terminal, you migrate your data in two stages. First, you use the AWS SCT to process the data locally and then move that data to your storage device. You then send the device to the AWS Data Transfer Terminal facility and then upload the data into an Amazon S3 bucket. Next, when the data is available on Amazon S3, you use AWS SCT to migrate the data to Amazon Redshift. Data extraction agents can work in the background while AWS SCT is closed. You manage your extraction agents by using AWS SCT. The extraction agents act as listeners. When they receive instructions from AWS SCT, they extract data from your data warehouse.

Therefore, the correct answer is: Reserve a slot at an AWS Data Transfer Terminal facility using the Data Transfer Terminal console. Use the AWS Schema Conversion Tool (SCT) to process the on-premises data warehouse schema and prepare the data for Redshift. Upload the bulk historical data directly at the Data Transfer Terminal facility into Amazon S3. Once the data is available in S3, use AWS SCT and AWS DMS tasks to migrate the data into Redshift. Configure ongoing replication tasks with DMS to capture daily incremental updates from the data warehouse. Monitor and verify that the migration is complete before the cutover. It avoids the bandwidth bottleneck by using the Data Transfer Terminal facility, directly targets Redshift without unnecessary Oracle intermediaries, and leverages SCT and DMS for schema conversion and ongoing replication. This solution is both time‑efficient and cost‑effective while meeting all migration requirements.

The option that says: Create a new Oracle Database on Amazon RDS. Configure AWS Site-to-Site VPN connection from the on-premises data center to the Amazon VPC. Configure replication from the on-premises database to RDS. Once replication is complete, create an AWS Schema Conversion Tool (SCT) project with AWS DMS task to migrate the Oracle database to Redshift. Monitor and verify if the data migration is complete before the cutover is incorrect. Replicating 60 TB worth of data over the public Internet will take several days over the 30-day migration window. It is also stated in the scenario that the company can only allocate 50 Mbps of Internet connection for the migration activity. Sending the data over the Internet could potentially affect business operations.

The option that says: Reserve a slot at an AWS Data Transfer Terminal facility using the Data Transfer Terminal console. Export all data from the on‑premises SQL Server data warehouse to local storage equipment and bring it to the facility for upload. Once the data is ingested into an Amazon S3 bucket, create an Oracle Amazon RDS instance to import the data. Create an AWS Schema Conversion Tool (SCT) project with AWS DMS task to migrate the Oracle database to Redshift. Copy the missing daily updates from Oracle in the data center to the RDS for Oracle database over the Internet. Monitor and verify if the data migration is complete before the cutover is incorrect because you typically need to configure the data extraction agent first on your on-premises server. In addition, you don’t need the data to be imported and exported via Amazon RDS. AWS DMS can directly migrate the data to Amazon Redshift.

The option that says: Since you have a 30-day window for migration, configure VPN connectivity between AWS and the company’s data center by provisioning a 1 Gbps AWS Direct Connect connection. Launch an Oracle Real Application Clusters (RAC) database on an Amazon EC2 instance and set it up to fetch and synchronize the data from the on-premises Oracle database. Once replication is complete, create an AWS DMS task on an AWS SCT project to migrate the Oracle database to Redshift. Monitor and verify if the data migration is complete before the cutover is incorrect. Although this is possible, the company wants to keep the cost low. Using a Direct Connect connection for a one-time migration is not a cost-effective solution.

 

References:

https://aws.amazon.com/getting-started/hands-on/migrate-oracle-to-amazon-redshift/

https://docs.aws.amazon.com/SchemaConversionTool/latest/userguide/agents.dw.html

https://docs.aws.amazon.com/SchemaConversionTool/latest/userguide/agents.html

 

Check out this AWS Database Migration Service Cheat Sheet:

https://tutorialsdojo.com/aws-database-migration-service/

 

Tutorials Dojo’s AWS Certified Solutions Architect Professional Exam Study Guide:

https://tutorialsdojo.com/aws-certified-solutions-architect-professional/


44. Question
Category: CSAP – Operational Excellence and Automation
A company is developing an online voting application for a photo competition. To decouple the vote-tallying microservices, the development team implemented publish-subscribe patterns using Amazon Simple Notification Service. The infrastructure is deployed in AWS CloudFormation. The application accepts high-quality images of each contestant and stores the images in Amazon S3, then records the information about the image as well as the contestant profile in Amazon RDS. After the competition, the CloudFormation stack is not used anymore, and to save costs, the stack can be terminated. The manager instructed the solutions architect to back up the RDS database and the S3 bucket so the data can still be used even after the CloudFormation template is deleted.

Which of the following options is the MOST suitable solution to fulfill this requirement?

Set the DeletionPolicy for the RDS instance to snapshot and then enable S3 bucket replication on the source bucket to a destination bucket to maintain a copy of all the S3 objects.

Set the DeletionPolicy on the RDS resource to snapshot and set the S3 bucket to retain.
Set the DeletionPolicy on the S3 bucket to snapshot.

Set the DeletionPolicy to retain on both the RDS and S3 resource types on the CloudFormation template.
Incorrect
With the DeletionPolicy attribute, you can preserve and, in some cases, back up a resource when its stack is deleted. You specify a DeletionPolicy attribute for each resource that you want to control. If a resource has no DeletionPolicy attribute, AWS CloudFormation deletes the resource by default.

This capability also applies to stack update operations that lead to resources being deleted from stacks. For example, if you remove the resource from the stack template and then update the stack with the template. This capability doesn’t apply to resources whose physical instance is replaced during stack update operations. For example, if you edit a resource’s properties such that CloudFormation replaces that resource during a stack update.

To keep a resource when its stack is deleted, specify Retain for that resource. You can use retain for any resource. For example, you can retain a nested stack, Amazon S3 bucket, or EC2 instance so that you can continue to use or modify those resources after you delete their stacks.

There are 3 types of DeletionPolicy Options:

Delete
Retain
Snapshot
For Delete, CloudFormation deletes the resource and all its contents, if applicable, during stack deletion. For Retain, CloudFormation keeps the resource without deleting the resource or its contents when its stack is deleted. For Snapshot, CloudFormation creates a snapshot of the resource before deleting it.

AWS CloudFormation template snippet defining a Retain deletion policy for DynamoDB

Hence, the correct answer is: Set the DeletionPolicy on the RDS resource to snapshot and set the S3 bucket to retain. It correctly sets the DeletionPolicy to retain on the S3 bucket and snapshot on the RDS instance.

The option that says: Set the DeletionPolicy for the RDS instance to snapshot and then enable S3 bucket replication on the source bucket to a destination bucket to maintain a copy of all the S3 objects is incorrect. Even if the images are backed up to another bucket, the original bucket would be deleted if the CloudFormation stack is deleted. Although this option is valid, it is certainly not the most suitable solution because you don’t need to back up the data to another region in the first place. You simply have to set the DeletionPolicy of the S3 bucket to retain.

The option that says: Set the DeletionPolicy to retain on both the RDS and S3 resource types on the CloudFormation template is incorrect. The DeletionPolicy attribute for RDS should be set to Snapshot and not Retain because with the snapshot option, the backup of the RDS instance would be stored in the form of snapshots. With the retain option, CloudFormation will keep the RDS instance running.

The option that says: Set the DeletionPolicy on the S3 bucket to snapshot is incorrect because the DeletionPolicy of the S3 bucket should be retained, not snapshot.

 

References:

https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-attribute-deletionpolicy.html

https://aws.amazon.com/premiumsupport/knowledge-center/delete-cf-stack-retain-resources/

 

Check out this AWS CloudFormation Cheat Sheet:

https://tutorialsdojo.com/aws-cloudformation/


45. Question
Category: CSAP – Security, Compliance, and Governance
A company uses Lightweight Directory Access Protocol (LDAP) for its employee authentication and authorization. The company plans to release a mobile app that can be installed on employee’s smartphones. The mobile application will allow users to have federated access to AWS resources. Due to strict security and compliance requirements, the mobile application must use a custom-built solution for user authentication. It must also use IAM roles for granting user permissions to AWS resources. The Solutions Architect was tasked to create a solution that meets these requirements.

Which of the following options should the Solutions Architect implement to enable authentication and authorization for the application? (Select TWO.)

Build a custom LDAP connector using Amazon API Gateway with AWS Lambda function for user authentication. Use Amazon DynamoDB to store user authorization tokens. Write another Lambda function that will validate user authorization requests based on the token stored on DynamoDB.
Build a custom SAML-compatible solution to handle authentication and authorization. Configure the solution to use LDAP for user authentication and use SAML assertion to perform authorization to the IAM identity provider.
Build a custom SAML-compatible solution for user authentication. Leverage AWS IAM Identity Center for authorizing access to AWS resources.
Build a custom OpenID Connect-compatible solution for the user authentication functionality. Use Amazon Cognito Identity Pools for authorizing access to AWS resources.
Build a custom OpenID Connect-compatible solution in combination with AWS IAM Identity Center to create authentication and authorization functionality for the application.
Incorrect
AWS supports identity federation with SAML 2.0 (Security Assertion Markup Language 2.0), an open standard that many identity providers (IdPs) use. This feature enables federated single sign-on (SSO), so users can log in to the AWS Management Console or call the AWS API operations without having to create an IAM user for everyone in your organization. By using SAML, you can simplify the process of configuring federation with AWS because you can use the IdP’s service instead of writing custom identity proxy code.

You can use a role to configure your SAML 2.0-compliant identity provider (IdP) and AWS to permit your federated users to access the AWS Management Console. The role grants the user permissions to carry out tasks in the console. The following diagram illustrates the flow for SAML-enabled single sign-on.



The diagram illustrates the following steps:

The user browses your organization’s portal and selects the option to go to the AWS Management Console. In your organization, the portal is typically a function of your IdP that handles the exchange of trust between your organization and AWS.
The portal verifies the user’s identity in your organization.
The portal generates a SAML authentication response that includes assertions that identify the user and include attributes about the user. The portal sends this response to the client’s browser.
The client browser is redirected to the AWS IAM Identity Center endpoint and posts the SAML assertion.
The endpoint requests temporary security credentials on behalf of the user and creates a console sign-in URL that uses those credentials.
AWS sends the sign-in URL back to the client as a redirect.
The client browser is redirected to the AWS Management Console. If the SAML authentication response includes attributes that map to multiple IAM roles, the user is first prompted to select the role for accessing the console.
Amazon Cognito provides authentication, authorization, and user management for your web and mobile apps. Your users can sign in directly with a username and password or through a third party such as Facebook, Amazon, Google, or Apple. The two main components of Amazon Cognito are user pools and identity pools. User pools are user directories that provide sign-up and sign-in options for your app users. Identity pools enable you to grant your users access to other AWS services. You can use identity pools and user pools separately or together.

Amazon Cognito identity pools provide temporary AWS credentials for users who are guests (unauthenticated) and for users who have been authenticated and have received a token.

OpenID Connect is an open standard for authentication that is supported by a number of login providers. Amazon Cognito supports the linking of identities with OpenID Connect providers that are configured through AWS Identity and Access Management. Once you’ve created an OpenID Connect provider in the IAM Console, you can associate it with an identity pool.

The option that says: Build a custom SAML-compatible solution to handle authentication and authorization. Configure the solution to use LDAP for user authentication and use SAML assertion to perform authorization to the IAM identity provider is correct. The requirement is to use a custom-built solution for user authentication, and this can use the company LDAP system for authentication. The SAML assertion is also needed to get authorization tokens from the IAM identity provider that will grant IAM roles to users who wish to access AWS resources.

The option that says: Build a custom OpenID Connect-compatible solution for the user authentication functionality. Use Amazon Cognito Identity Pools for authorizing access to AWS resources is correct. The custom OpenID Connect-compatible solution will allow users to log in from their mobile application much like a single sign-on functionality. Amazon Cognito Identity Pool will provide temporary tokens to federated users for accessing AWS resources.

The option that says: Build a custom SAML-compatible solution for user authentication. Leverage AWS IAM Identity Center for authorizing access to AWS resources is incorrect. The requirement is to grant federated access from the mobile application. AWS IAM Identity  Center supports single sign-on to business applications through web browsers only.

The option that says: Build a custom LDAP connector using Amazon API Gateway with AWS Lambda function for user authentication. Use Amazon DynamoDB to store user authorization tokens. Write another Lambda function that will validate user authorization requests based on the token stored on DynamoDB is incorrect. It is not recommended to store authorization tokens permanently on DynamoDB tables. These tokens should be generated upon user authentication and then temporarily saved on a DynamoDB for a fixed session length.

The option that says: Build a custom OpenID Connect-compatible solution in combination with AWS IAM Identity Center to create authentication and authorization functionality for the application is incorrect. AWS IAM Identity Center supports only SAML 2.0–based applications, so an OpenID Connect-compatible solution will not work for this scenario.

 

References:

https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_providers_enable-console-saml.html

https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-identity.html

https://docs.aws.amazon.com/cognito/latest/developerguide/open-id.html

https://aws.amazon.com/iam/identity-center/faqs/

 

Check out these Amazon Cognito Cheat Sheets:

https://tutorialsdojo.com/amazon-cognito/


46. Question
Category: CSAP – Architecture Design and Implementation Built for the Cloud
A startup develops Internet of Things (IoT) devices that provide health monitoring for dogs and cats, which are integrated into the collars. The startup has an engineering team building a smart pet collar that collects the pet’s biometric information every second and sends it to a web portal via a POST API request. The Solutions Architect has been tasked with setting up the API services and web portal to accept and process the biometric data, and to provide complete trends and health reports to pet owners around the globe. The portal should be highly durable, available, and scalable, with an additional feature for showing real-time biometric data analytics and monitoring.

Which of the following is the best architecture that the Solutions Architect should implement to meet the above requirement?


1. Launch an Amazon Elastic MapReduce instance to collect the incoming biometric data.
2. Use Amazon Kinesis to analyze the data.
3. Save the results to an Amazon DynamoDB table.

1. Use Amazon Kinesis Data Streams to collect the incoming biometric data.
2. Analyze the data using Amazon Kinesis and show the results in a real-time dashboard.
3. Set up a simple data aggregation process and pass the results to Amazon S3.
4. Store the data in Amazon Redshift, configured with automated backups, to handle complex analytics.

1. Create an Amazon S3 bucket to collect the incoming biometric data from the smart pet collar.
2. Use AWS Glue to run a scheduled data processing job that analyzes the biometric data stored in Amazon S3 every day.
3. Use Amazon Redshift as the online analytical processing (OLAP) database for the web portal.

1. Create an Amazon SQS queue to collect the incoming biometric data.
2. Analyze the data from SQS with Amazon Kinesis.
3. Store the results in an Amazon RDS for MySQL database.
Incorrect
Amazon Kinesis Data Streams enables you to build custom applications that process or analyze streaming data for specialized needs. Kinesis Data Streams can continuously capture and store terabytes of data per hour from hundreds of thousands of sources such as website clickstreams, financial transactions, social media feeds, IT logs, and location-tracking events. With the Kinesis Client Library (KCL), you can build Kinesis Applications and use streaming data to power real-time dashboards, generate alerts, implement dynamic pricing and advertising, and more. You can also emit data from Kinesis Data Streams to other AWS services such as Amazon Simple Storage Service (Amazon S3), Amazon Redshift, Amazon EMR, and AWS Lambda.

Visual workflow for the correct answer

You can use Kinesis Data Streams to collect log and event data from sources such as servers, desktops, and mobile devices. You can then build Kinesis Applications to continuously process the data, generate metrics, power live dashboards, and emit aggregated data into stores such as Amazon S3.

You can have your Kinesis Applications run real-time analytics on high-frequency event data such as sensor data collected by Kinesis Data Streams, which enables you to gain insights from your data at a frequency of minutes instead of hours or days.

Hence, the correct answer is:

1. Use Amazon Kinesis Data Streams to collect the incoming biometric data.

2. Analyze the data using Amazon Kinesis and show the results in a real-time dashboard.

3. Set up a simple data aggregation process and pass the results to Amazon S3.

4. Store the data in Amazon Redshift, configured with automated backups, to handle complex analytics.

The following option is incorrect because S3, Data Pipeline, and Redshift do not primarily provide real-time data analytics:

1. Create an Amazon S3 bucket to collect the incoming biometric data from the smart pet collar.

2. Use AWS Glue to run a scheduled data processing job that analyzes the biometric data stored in Amazon S3 every day.

3. Use Amazon Redshift as the online analytical processing (OLAP) database for the web portal.

The following option is incorrect because an SQS queue is not appropriate to use to accept all of the incoming biometric data. You should use Amazon Kinesis instead:

1. Create an Amazon SQS queue to collect the incoming biometric data.

2. Analyze the data from SQS with Amazon Kinesis. 

3. Store the results in an Amazon RDS for MySQL database.

The following option is incorrect because, just like the above, it does not use Amazon Kinesis to accept the incoming data:

1. Launch an Amazon Elastic MapReduce instance to collect the incoming biometric data.

2. Use Amazon Kinesis to analyze the data.

3. Save the results to an Amazon DynamoDB table.

 

References:

https://aws.amazon.com/kinesis/data-streams/details/

https://docs.aws.amazon.com/streams/latest/dev/introduction.html

 

Check out this Amazon Kinesis Cheat Sheet:

https://tutorialsdojo.com/amazon-kinesis/


47. Question
Category: CSAP – Security, Compliance, and Governance
A digital healthcare company is containerizing its patient management application and deploying it on Amazon ECS using AWS Fargate. The application requires database credentials to be injected as environment variables when the containers start. To meet security and compliance requirements, the credentials must not be hardcoded into container images or exposed in plaintext within ECS task definitions.

The company requires a dedicated secrets management service that supports automatic credential rotation and encryption at rest using AWS KMS. The solutions architect must implement secure runtime access to the credentials while minimizing administrative overhead.

Which solution will meet these requirements with the LEAST operational effort?


Store the database credentials in AWS Secrets Manager with KMS encryption and configure automatic rotation. Grant the ECS task execution role permission to retrieve the secret and reference its ARN in the container definition’s secrets parameter.

Store the database credentials as SecureString parameters in AWS Systems Manager Parameter Store, encrypted with KMS. Grant the ECS task execution role access to the parameters and reference their ARNs in the container definition’s secrets parameter.

Migrate the application to Amazon EKS using Fargate and store the database credentials in Kubernetes Secret objects. Reference the credentials using secretKeyRef in the deployment manifest and configure automated secret rotation.

Store the database credentials directly in an ECS task definition JSON file and encrypt the file using KMS. Upload the file to a private Amazon S3 bucket and register the task definition using the --cli-input-json parameter.
Incorrect
Amazon ECS enables you to inject sensitive data into your containers by storing your sensitive data in either AWS Secrets Manager secrets or AWS Systems Manager Parameter Store parameters and then referencing them in your container definition. This feature is supported by tasks using both the EC2 and Fargate launch types.

Within your container definition, specify secrets with the name of the environment variable to set in the container and the full ARN of either the Secrets Manager secret or Systems Manager Parameter Store parameter containing the sensitive data to present to the container. The parameter that you reference can be from a different Region than the container using it, but must be from within the same account.

AWS Secrets Manager Console

AWS Secrets Manager is a secrets management service that helps you protect access to your applications, services, and IT resources. This service enables you to easily rotate, manage, and retrieve database credentials, API keys, and other secrets throughout their lifecycle. Using Secrets Manager, you can secure and manage secrets used to access resources in the AWS Cloud, on third-party services, and on-premises.

If you want a single store for configuration and secrets, you can use Parameter Store. If you want a dedicated secrets store with lifecycle management, use Secrets Manager.

Hence, the correct answer is: Store the database credentials in AWS Secrets Manager with KMS encryption and configure automatic rotation. Grant the ECS task execution role permission to retrieve the secret and reference its ARN in the container definition’s secrets parameter.

The option that says: Store the database credentials as SecureString parameters in AWS Systems Manager Parameter Store, encrypted with KMS. Grant the ECS task execution role access to the parameters and reference their ARNs in the container definition’s secrets parameter is incorrect. Although Parameter Store supports encrypted parameters and ECS environment variable injection, it does not provide the same native automatic credential rotation capabilities as Secrets Manager. Implementing credential rotation would typically require additional automation, increasing administrative overhead.

The option that says: Store the database credentials directly in an ECS task definition JSON file and encrypt the file using KMS. Upload the file to a private Amazon S3 bucket and register the task definition using the --cli-input-json parameter is incorrect. Encrypting the source JSON file does not prevent plaintext credentials from being included in the registered task definition. Users with appropriate permissions can retrieve task definition environment variable values, and this approach does not automatically rotate credentials. The --cli-input-json parameter simply supplies input parameters to an AWS CLI command rather than establishing a secrets management mechanism.

The option that says:Migrate the application to Amazon EKS using Fargate and store the database credentials in Kubernetes Secret objects. Reference the credentials using secretKeyRef in the deployment manifest and configure automated secret rotationis incorrect. Migrating from ECS to EKS introduces unnecessary operational complexity. Kubernetes Secrets provide a mechanism for storing sensitive information, but automatic database credential rotation is not inherently provided by Kubernetes Secret objects. Additional integration and automation would be required, making this approach less suitable than the native ECS and Secrets Manager integration.

 

References:

https://docs.aws.amazon.com/AmazonECS/latest/developerguide/specifying-sensitive-data.html

https://aws.amazon.com/blogs/mt/the-right-way-to-store-secrets-using-parameter-store/

 

Check out these Amazon ECS and AWS Secrets Manager Cheat Sheets:

https://tutorialsdojo.com/amazon-elastic-container-service-amazon-ecs/

https://tutorialsdojo.com/aws-secrets-manager/


48. Question
Category: CSAP – Resilience, Migration, and Business Continuity
A multinational entertainment studio operates a hybrid cloud infrastructure with its on-premises data center connected to AWS through AWS Direct Connect. The studio maintains over 50 TB of archived movies, documentaries, and raw footage in a physical tape library managed by an existing Media Asset Management (MAM) system. The MAM system can restore archived media files to an on-premises NFS file share.

The company plans to migrate its media archive to Amazon S3 to support future AI-powered content discovery and automated metadata generation. The migration must preserve the existing MAM workflows, support incremental transfers as additional archived files become available, and minimize operational overhead without replacing the tape library immediately.

Which solution will meet these requirements with the LEAST operational overhead and minimal disruption to the existing infrastructure?

Deploy S3 File Gateway on-premises and configure an NFS file share backed by S3. Reconfigure the MAM system to export archived media directly to the gateway and use the local cache to support ongoing media access.
Provision Amazon EC2 instances in AWS and establish connectivity to the on-premises NFS file share through Direct Connect. Develop custom synchronization scripts to copy archived media into S3 and periodically compare source and destination files.
Deploy an AWS DataSync agent on-premises and configure the existing NFS file share as the source and S3 as the destination. Schedule incremental transfer tasks over Direct Connect while allowing the MAM system to continue managing the tape archive.
Deploy AWS Storage Gateway Tape Gateway on-premises and replace the existing physical tape workflows with a virtual tape library. Configure the MAM system to write archived media to virtual tapes and migrate the data into AWS-managed archival storage.
Incorrect
AWS DataSync is a fully managed data transfer service that simplifies and automates the movement of large datasets between on-premises storage systems and AWS storage services. It supports Network File System (NFS) shares, Server Message Block (SMB) file shares, and Amazon S3. DataSync can transfer data securely, verify data integrity, and synchronize files without requiring custom migration scripts or dedicated file transfer applications.

AWS DataSync also supports scheduled and incremental data transfers. After the initial transfer, subsequent task executions can identify and transfer new or modified files instead of copying the entire dataset again. Tasks can be scheduled using cron or rate expressions, allowing organizations to maintain synchronization between on-premises storage and AWS while reducing manual administration.

AWS DataSync Hybrid Storage Migration

In this scenario, the entertainment studio already has an existing MAM system capable of restoring archived footage from physical tapes to an NFS file share. By deploying an AWS DataSync agent on-premises, the company can transfer these restored files directly into Amazon S3 without replacing the physical tape library or modifying existing media management workflows.

The company can also configure scheduled incremental transfers over its existing AWS Direct Connect connectivity. As additional media files are restored or updated, DataSync can synchronize the changes with S3 while verifying transfer integrity. This provides a gradual migration approach that minimizes operational disruption and avoids the infrastructure maintenance associated with custom transfer applications.

Hence, the correct answer is: Deploy an AWS DataSync agent on-premises and configure the existing NFS file share as the source and S3 as the destination. Schedule incremental transfer tasks over Direct Connect while allowing the MAM system to continue managing the tape archive.

The option that says: Deploy S3 File Gateway on-premises and configure an NFS file share backed by S3. Reconfigure the MAM system to export archived media directly to the gateway and use the local cache to support ongoing media access is incorrect because S3 File Gateway is primarily designed to provide file-based access to objects stored in Amazon S3 through NFS or SMB protocols. Although it can support hybrid storage workflows, this solution requires redirecting the MAM system to a new file share. AWS DataSync is more suitable because it can transfer files directly from the existing NFS share without modifying the current MAM workflow.

The option that says: Deploy AWS Storage Gateway Tape Gateway on-premises and replace the existing physical tape workflows with a virtual tape library. Configure the MAM system to write archived media to virtual tapes and migrate the data into AWS-managed archival storage is incorrect because Tape Gateway is typically used to replace physical tape backup infrastructure with virtual tapes. These tapes can be archived to S3 Glacier Flexible Retrieval or S3 Glacier Deep Archive for long-term retention. However, the company requires media files to be available as individual Amazon S3 objects for future processing while preserving the existing tape infrastructure. Replacing the physical tape library would introduce unnecessary changes to the current workflow.

The option that says: Provision Amazon EC2 instances in AWS and establish connectivity to the on-premises NFS file share through Direct Connect. Develop custom synchronization scripts to copy archived media into S3 and periodically compare source and destination files is incorrect because developing custom synchronization scripts requires additional effort to manage file transfers, handle failures, verify data integrity, and schedule recurring synchronization. AWS DataSync already provides these capabilities as a managed service, eliminating the need to maintain custom EC2-based migration infrastructure.

 

References:

https://docs.aws.amazon.com/datasync/latest/userguide/what-is-datasync.html

https://docs.aws.amazon.com/datasync/latest/userguide/create-nfs-location.html

https://docs.aws.amazon.com/datasync/latest/userguide/create-s3-location.html

https://docs.aws.amazon.com/datasync/latest/userguide/task-scheduling.html

 

Check out this AWS DataSync Cheat Sheet:

https://tutorialsdojo.com/aws-datasync/


49. Question
Category: CSAP – Security, Compliance, and Governance
A clinic runs its medical record system using a fleet of Windows-based Amazon EC2 instances with several attached Amazon EBS volumes and EBS snapshot lock for backup protection. Since the system stores confidential patient health records, the latest security patches must be installed on all EC2 instances. In addition, the clinic requires a system that checks whether all EC2 instances are using an approved Amazon Machine Image (AMI). The solution should not prevent developers from launching instances using unapproved AMIs but must notify administrators whenever non-compliant EC2 instances are detected in the VPC.

Which of the following should the solutions architect implement to protect and monitor all EC2 instances as required? (Select TWO.)

Set up a patch baseline that defines which patches are approved for installation on your instances using AWS Systems Manager Patch Manager.
Set up Amazon GuardDuty that continuously monitors your instances if the latest security patches are installed and if there is an instance that is using an unapproved AMI. Use Amazon CloudWatch Alarms to notify you if there are any non-compliant instances running in your VPC.
Use AWS Shield Advanced to automatically patch all of your EC2 instances and detect uncompliant EC2 instances which do not use approved AMIs.
Create an IAM policy that will restrict the developers from launching EC2 instances with an unapproved AMI.
Use the AWS Config Managed Rule which automatically checks whether your running EC2 instances are using approved AMIs. Set up Amazon CloudWatch Alarms to notify you if there are any non-compliant instances running in your VPC.
Incorrect
AWS Systems Manager Patch Manager automates the process of patching managed instances with security-related updates. For Linux-based instances, you can also install patches for non-security updates. You can patch fleets of Amazon EC2 instances or your on-premises servers and virtual machines (VMs) by operating system type. This includes supported versions of Windows Server, Ubuntu Server, Red Hat Enterprise Linux (RHEL), SUSE Linux Enterprise Server (SLES), CentOS, Amazon Linux, and Amazon Linux 2. You can scan instances to see only a report of missing patches, or you can scan and automatically install all missing patches.

automated EC2 patch management using AWS Systems Manager

Patch Manager uses patch baselines, which include rules for auto-approving patches within days of their release, as well as a list of approved and rejected patches. You can install patches on a regular basis by scheduling patching to run as a Systems Manager Maintenance Window task. You can also install patches individually or to large groups of instances by using Amazon EC2 tags. You can add tags to your patch baselines themselves when you create or update them.

AWS Config provides AWS managed rules, which are predefined, customizable rules that AWS Config uses to evaluate whether your AWS resources comply with common best practices. For example, you could use a managed rule to quickly start assessing whether your Amazon Elastic Block Store (Amazon EBS) volumes are encrypted or whether specific tags are applied to your resources. You can set up and activate these rules without writing the code to create an AWS Lambda function, which is required if you want to create custom rules. The AWS Config console guides you through the process of configuring and activating a managed rule. You can also use the AWS Command Line Interface or AWS Config API to pass the JSON code that defines your configuration of a managed rule.

In this scenario, you can use a combination of AWS Config Managed Rules and AWS Systems Manager Patch Manager to meet the requirements.

Therefore, the correct answers are:

– Set up a patch baseline that defines which patches are approved for installation on your instances using AWS Systems Manager Patch Manager.

– Use the AWS Config Managed Rule which automatically checks whether your running EC2 instances are using approved AMIs. Set up Amazon CloudWatch Alarms to notify you if there are any non-compliant instances running in your VPC.

The option that says: Creating an IAM policy that will restrict the developers from launching EC2 instances with an unapproved AMI is incorrect. Although you can use an IAM policy to prohibit your developers from launching unapproved AMIs, this will impede their work which violates what the scenario requires. Remember, as per the scenario, the system that you will implement should not impede developers from launching instances using an unapproved AMI.

The option that says: Set up Amazon GuardDuty that continuously monitors your instances if the latest security patches are installed and if there is an instance that is using an unapproved AMI. Use Amazon CloudWatch Alarms to notify you if there are any non-compliant instances running in your VPC is incorrect. Amazon GuardDuty is primarily used as a threat detection service that continuously monitors for malicious or unauthorized behavior to help you protect your AWS accounts and workloads. It monitors for activity such as unusual API calls or potentially unauthorized deployments that indicate a possible account compromise however, it does not check if your EC2 instances are using an approved AMI or not.

The option that says: Use AWS Shield Advanced to automatically patch all of your EC2 instances and detect uncompliant EC2 instances which do not use approved AMIs is incorrect. AWS Shield Advanced is primarily designed to protect AWS resources against DDoS attacks. It cannot verify whether EC2 instances are using approved AMIs or ensure that the latest security patches are installed.

 

References:

https://docs.aws.amazon.com/systems-manager/latest/userguide/systems-manager-patch.html

https://docs.aws.amazon.com/config/latest/developerguide/evaluate-config_use-managed-rules.html

https://docs.aws.amazon.com/config/latest/developerguide/approved-amis-by-id.html

 

Check out these AWS Config and AWS Systems Manager Cheat Sheets:

https://tutorialsdojo.com/aws-config/

https://tutorialsdojo.com/aws-systems-manager/


50. Question
Category: CSAP – Architecture Design and Implementation Built for the Cloud
A tech startup is planning to launch a global mobile marketplace with backend APIs deployed across multiple AWS Regions to minimize latency for users. The application will process sales and financial transactions, with each transaction stored in the Region closest to the customer.

The marketplace is expected to serve millions of users across North America, South America, Europe, and Asia. The solutions architect must implement a highly available, scalable NoSQL database architecture that automatically replicates transaction records across all configured AWS Regions.

Which of the following is the most scalable, cost-effective, and highly available architecture that should be implemented?

Create Amazon S3 buckets in all required regions. Store the individual transactions in the S3 bucket in the local region. Replicate the transactions between regions using S3 Cross-Region Replication.
In each local region, store the individual transactions to an Amazon DynamoDB table. Set up an AWS Lambda function to read recent writes from the table, and replay the data to DynamoDB tables in all other regions.
Create a Global Amazon DynamoDB table with replica tables across several AWS regions that you prefer. In each local region, store the individual transactions to a DynamoDB replica table in the same region. Any changes made in one of the replica tables will automatically be replicated across all other tables.
Use a combination of AWS Control Tower and Amazon Connect to launch and centrally manage multiple Amazon DynamoDB tables in various AWS Regions. In each local region, store the individual transactions to a DynamoDB replica table in the same region.
Incorrect
Global Tables builds upon DynamoDB’s global footprint to provide you with a fully managed, multi-region, and multi-master database that provides fast, local, read and write performance for massively scaled, global applications. Global Tables replicates your Amazon DynamoDB tables automatically across your choice of AWS regions.

Global Tables eliminates the difficult work of replicating data between regions and resolving update conflicts, enabling you to focus on your application’s business logic. In addition, Global Tables enables your applications to stay highly available even in the unlikely event of isolation or degradation of an entire region.

Global app with synchronized database replicas in North America, Europe, and Asia

Hence, the correct answer is: Create a Global Amazon DynamoDB table with replica tables across several AWS regions that you prefer. In each local region, store the individual transactions to a DynamoDB replica table in the same region. Any changes made in one of the replica tables will automatically be replicated across all other tables.

The option that says: In each local region, store the individual transactions to an Amazon DynamoDB table. Set up an AWS Lambda function to read recent writes from the table, and replay the data to DynamoDB tables in all other regions is incorrect. Using an AWS Lambda function to replicate all data across regions is not a scalable solution. Remember that there will be millions of customers who will use the mobile app around the world, and this entails a lot of replication and compute capacity for a single Lambda function. In this scenario, the best solution is to use Global DynamoDB tables with the DynamoDB Stream option enabled to automatically handle the replication process.

The option that says: Use a combination of AWS Control Tower and Amazon Connect to launch and centrally manage multiple Amazon DynamoDB tables in various AWS Regions. In each local region, store the individual transactions to a DynamoDB replica table in the same region is incorrect. Amazon Connect is just an easy-to-use omnichannel cloud contact center that helps companies provide superior customer service at a lower cost, while AWS Control Tower just offers the easiest way to set up and govern a new, secure, multi-account AWS environment. You can’t use these two services to set up a Global DynamoDB Table.

The option that says: Create Amazon S3 buckets in all required regions. Store the individual transactions to the S3 bucket in the local region. Replicate the transactions between regions using S3 Cross-Region Replication is incorrect because Amazon S3 is not primarily designed for transactional workloads. While S3 Cross-Region Replication can replicate objects across buckets in different regions, it’s not suitable for handling real-time, transactional data.

 

References:

https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/globaltables_HowItWorks.html

https://aws.amazon.com/dynamodb/global-tables/

 

Check out this Amazon DynamoDB Cheat Sheet:

https://tutorialsdojo.com/amazon-dynamodb/


51. Question
Category: CSAP – Operational Excellence and Automation
The Department of Education decided to leverage the AWS cloud infrastructure to supplement the current on-premises network. To manage fine-grained authorization and securely control which instructors can modify course materials, the development team integrated Amazon Verified Permissions into the backend architecture.

The department is building a new learning portal that teaches kids basic computer science concepts and provides innovative gamified courses for teenagers where students can gain higher rankings, power-ups, and badges. A solutions architect is instructed to build a highly available cloud infrastructure in AWS with multiple Availability Zones. The department wants to increase the application reliability and gain actionable insights using application logs. A solutions architect needs to aggregate logs, automate log analysis for errors, and immediately notify the IT operations team when errors breach a certain threshold.

Which of the following is the MOST suitable solution that the Architect should implement?

Download and install the Amazon CloudWatch agent in the on-premises servers and send the logs to CloudWatch Logs. Create a CloudWatch metric filter to convert log data into numerical metrics to identify and measure application errors. Create a CloudWatch Alarm that monitors the metric filter and immediately notify the IT Operations team for any issues.
Download and install the Amazon Managed Service for Prometheus in the on-premises servers and send the logs to AWS Lambda to turn log data into numerical metrics that identify and measure application errors. Write the processed metrics back to the time series database in Prometheus. Create an Amazon CloudWatch Alarm that monitors the metric and immediately notifies the IT Operations team for any issues.
Download and install the Amazon CloudWatch agent in the on-premises servers and send the logs to Amazon EventBridge. Create a metric filter in CloudWatch to turn log data into numerical metrics to identify and measure application errors. Use Amazon Athena to monitor the metric filter and immediately notify the IT Operations team for any issues.
Download and install the Amazon Kinesis agent in the on-premises servers and send the logs to Amazon CloudWatch Logs. Create a metric filter in CloudWatch to turn log data into numerical metrics to identify and measure application errors. Use Amazon QuickSight to monitor the metric filter in CloudWatch and immediately notify the IT Operations team for any issues.
Incorrect
Amazon CloudWatch monitors your Amazon Web Services (AWS) resources and the applications you run on AWS in real time. You can use CloudWatch to collect and track metrics, which are variables you can measure for your resources and applications. The CloudWatch home page automatically displays metrics about every AWS service you use. You can additionally create custom dashboards to display metrics about your custom applications and display custom collections of metrics that you choose.

Amazon CloudWatch architecture diagram with metrics, alarms, and actions

After the CloudWatch Logs agent begins publishing log data to Amazon CloudWatch, you can begin searching and filtering the log data by creating one or more metric filters. Metric filters define the terms and patterns to look for in log data as it is sent to CloudWatch Logs. CloudWatch Logs uses these metric filters to turn log data into numerical CloudWatch metrics that you can graph or set an alarm on. You can use any type of CloudWatch statistic, including percentile statistics, when viewing these metrics or setting alarms.

You can create alarms that watch metrics and send notifications or automatically make changes to the resources you are monitoring when a threshold is breached. For example, you can monitor the CPU usage and disk reads and writes of your Amazon EC2 instances and then use this data to determine whether you should launch additional instances to handle the increased load. You can also use this data to stop under-used instances to save money. With CloudWatch, you gain system-wide visibility into resource utilization, application performance, and operational health.

Hence, the correct answer is: Download and install the Amazon CloudWatch agent in the on-premises servers and send the logs to CloudWatch Logs. Create a CloudWatch metric filter to convert log data into numerical metrics to identify and measure application errors. Create a CloudWatch Alarm that monitors the metric filter and immediately notify the IT Operations team for any issues.

The option that says: Download and install the Amazon Kinesis agent in the on-premises servers and send the logs to Amazon CloudWatch Logs. Create a metric filter in CloudWatch to turn log data into numerical metrics to identify and measure application errors. Use Amazon QuickSight to monitor the metric filter in CloudWatch and immediately notify the IT Operations team for any issues is incorrect. You have to use an Amazon CloudWatch agent instead of an Amazon Kinesis agent to send the logs to Amazon CloudWatch Logs. It is also better to use CloudWatch Alarms to monitor the metric filter than to use Amazon QuickSight.

The option that says: Download and install the Amazon Managed Service for Prometheus in the on-premises servers and send the logs to AWS Lambda to turn log data into numerical metrics that identify and measure application errors. Write the processed metrics back to the time series database in Prometheus. Create an Amazon CloudWatch Alarm that monitors the metric and immediately notifies the IT Operations team for any issues is incorrect. Amazon Managed Service for Prometheus is a serverless, Prometheus-compatible monitoring service for container metrics. You don’t have to create a custom Lambda function to process the logs. Amazon Managed Service for Prometheus is integrated with CloudWatch to monitor metrics and Logs.

The option that says: Download and install the Amazon CloudWatch agent in the on-premises servers and send the logs to Amazon EventBridge. Create a metric filter in CloudWatch to turn log data into numerical metrics to identify and measure application errors. Use Amazon Athena to monitor the metric filter and immediately notify the IT Operations team for any issues is incorrect. You have to send the logs to CloudWatch Logs and not CloudWatch Events. It is also better to use CloudWatch Alarm to monitor the metric filter and immediately notify the IT Operations team for any issues.

 

References:

https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/install-CloudWatch-Agent-on-premise.html

https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/AlarmThatSendsEmail.html

https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/MonitoringPolicyExamples.html

 

Check out this Amazon CloudWatch Cheat Sheet:

https://tutorialsdojo.com/amazon-cloudwatch/


52. Question
Category: CSAP – Security, Compliance, and Governance
A company has several AWS accounts that are managed using AWS Organizations. The company created only one organizational unit (OU), so all child accounts are members of the Production OU. The Solutions Architects control access to certain AWS services using SCPs that define the restricted services. The SCPs are attached at the root of the organization, which means the restrictions apply to all AWS accounts within the organization. The company recently acquired a small business firm, and its existing AWS account was invited to join the organization using the InviteAccountToOrganization operation in the Organizations API. Upon onboarding, the administrators of the small business firm cannot apply the required AWS Config rules to meet the parent company’s security policies.

Which of the following options will allow the administrators to update the Config rules on the AWS account without introducing long-term management overhead?

Remove the SCPs on the organization’s root and apply them to the Production OU instead. Create a temporary Onboarding OU that has an attached SCP allowing changes to Config. Add the new account to this temporary OU and make the required changes before moving it to the Production OU.
Update the SCPs applied in the root of the AWS organization and remove the rule that restricts changes to the Config service. Deploy a new AWS Service Catalog to the whole organization, containing the company’s Config policies.
Instead of using a “deny list” to AWS services on the organization’s root SCPs, use an “allow list” to allow only the required AWS services. Temporarily add the Config service to the “allow list” for the principals of the new account and make the required changes.
Add the new account to a temporary Onboarding organization unit (OU) that has an attached SCP allowing changes to Config. Perform the needed changes while on this temporary OU before moving the new account to the Production OU.
Incorrect
AWS Organizations helps you centrally manage and govern your environment as you grow and scale your AWS resources. Using AWS Organizations, you can programmatically create new AWS accounts and allocate resources, group accounts to organize your workflows, apply policies to accounts or groups for governance, and simplify billing by using a single payment method for all of your accounts.

With AWS Organizations, you can consolidate multiple AWS accounts into an organization that you create and centrally manage. You can create member accounts and invite existing accounts to join your organization. You can organize those accounts into groups and attach policy-based controls.

AWS Organizations

Service control policies (SCPs) are a type of organization policy that you can use to manage permissions in your organization. SCPs offer central control over the maximum available permissions for all accounts in your organization. SCPs help you to ensure your accounts stay within your organization’s access control guidelines. SCPs are available only in an organization that has all features enabled.

An SCP restricts permissions for IAM users and roles in member accounts, including the member account’s root user. Any account has only those permissions allowed by every parent above it. If a permission is blocked at any level above the account, either implicitly (by not being included in an Allow policy statement) or explicitly (by being included in a Deny policy statement), a user or role in the affected account can’t use that permission, even if the account administrator attaches the AdministratorAccess IAM policy with */* permissions to the user.

AWS strongly recommends that you don’t attach SCPs to the root of your organization without thoroughly testing the impact that the policy has on accounts. Instead, create an OU that you can move your accounts into one at a time, or at least in small numbers, to ensure that you don’t inadvertently lock users out of key services.

Hence, the correct answer is: Remove the SCPs on the organization’s root and apply them to the Production OU instead. Create a temporary Onboarding OU that has an attached SCP allowing changes to Config. Add the new account to this temporary OU and make the required changes before moving it to the Production OU. It is not recommended to attach the SCPs to the root of the organization, so it is better to move all the SCPs to the Production OU. This way, the temporary Onboarding OU can have an independent SCP to allow the required changes on AWS Config. Then, you can move the new AWS account to the Production OU.

The option that says: Update the SCPs applied in the root of the AWS organization and remove the rule that restricts changes to the Config service. Deploy a new AWS Service Catalog to the whole organization, containing the company’s Config policies is incorrect. Although AWS Service Catalog primarily allows organizations to create and manage catalogs of IT services that are approved for use on AWS, this will cause possible problems in the future for the administrators. Removing the AWS Config restriction on the root of the AWS organization’s SCP will allow all Admins on all AWS accounts to manage/change/update their own AWS Config rules.

The option that says: Add the new account to a temporary Onboarding organization unit (OU) that has an attached SCP allowing changes to Config. Perform the needed changes while on this temporary OU before moving the new account to the Production OU is incorrect. If the SCP applied to the organization’s root has a “deny” permission, all OUs under the organization will inherit that rule. You cannot override an explicit “deny” permission with an explicit “allow” applied to the temporary Onboarding OU.

The option that says: Instead of using a “deny list” to AWS services on the organization’s root SCPs, use an “allow list” to allow only the required AWS services. Temporarily add the Config service to the “allow list” for the principals of the new account and make the required changes is incorrect. This is possible; however, it will typically cause more management problems in the future, as you will have to update the “allow list” for any service that users may require in the future.

 

References:

https://docs.aws.amazon.com/controltower/latest/userguide/organizations.html

https://aws.amazon.com/organizations/

https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scps.html

 

Check out these AWS Organizations and SCP Comparison Cheat Sheets:

https://tutorialsdojo.com/aws-organizations/

https://tutorialsdojo.com/service-control-policies-scp-vs-iam-policies/


53. Question
Category: CSAP – Architecture Design and Implementation Built for the Cloud
A media company has a suite of internet-facing web applications hosted in the US West (N. California) region in AWS. To optimize its observability costs and reduce ingestion volume, the company implements strict log filtering on all application telemetry data. The architecture is composed of several On-Demand Amazon EC2 instances behind an Application Load Balancer, which is configured to use public SSL/TLS certificates. The Application Load Balancer also enables incoming HTTPS traffic through the fully qualified domain names (FQDNs) of the applications for SSL termination. A Solutions Architect has been instructed to upgrade the corporate web applications to a multi-region architecture that uses various AWS Regions such as ap-southeast-2, ca-central-1, eu-west-3, and so forth.

Which of the following approaches should the Architect implement to ensure that all HTTPS services will continue to work without interruption?

In each new AWS Region, request SSL/TLS certificates using AWS Certificate Manager for each FQDN. Associate the new certificates with the corresponding Application Load Balancer in the same AWS Region.
Use the AWS KMS in the US West (N. California) region to request for SSL/TLS certificates for each FQDN which will be used to all regions. Associate the new certificates to the new Application Load Balancer on each new AWS Region that the Architect will add.
Use the AWS Certificate Manager service in the US West (N. California) region to request for SSL/TLS certificates for each FQDN which will be used to all regions. Associate the new certificates to the new Application Load Balancer on each new AWS Region that the Architect will add.
In each new AWS Region, request for SSL/TLS certificates using AWS KMS for each FQDN. Associate the new certificates to the corresponding Application Load Balancer of the same AWS Region.
Incorrect
AWS Certificate Manager is a service that lets you easily provision, manage, and deploy public and private Secure Sockets Layer/Transport Layer Security (SSL/TLS) certificates for use with AWS services and your internal connected resources. SSL/TLS certificates are used to secure network communications and establish the identity of websites over the Internet as well as resources on private networks. AWS Certificate Manager removes the time-consuming manual process of purchasing, uploading, and renewing SSL/TLS certificates.

With AWS Certificate Manager, you can quickly request a certificate, deploy it on ACM-integrated AWS resources, such as Elastic Load Balancers, Amazon CloudFront distributions, and APIs on API Gateway, and let AWS Certificate Manager handle certificate renewals. It also enables you to create private certificates for your internal resources and manage the certificate lifecycle centrally. Public and private certificates provisioned through AWS Certificate Manager for use with ACM-integrated services are free. You pay only for the AWS resources you create to run your application. With AWS Certificate Manager Private Certificate Authority, you pay monthly for the operation of the private CA and for the private certificates you issue.

AWS Application Load Balancer add listener console highlighting default SSL certificate options

You can use the same SSL certificate from ACM in more than one AWS Region but it depends on whether you’re using Elastic Load Balancing or Amazon CloudFront. To use a certificate with Elastic Load Balancing for the same site (the same fully qualified domain name, or FQDN, or set of FQDNs) in a different Region, you must request a new certificate for each Region in which you plan to use it. To use an ACM certificate with Amazon CloudFront, you must request the certificate in the US East (N. Virginia) region. ACM certificates in this region that are associated with a CloudFront distribution are distributed to all the geographic locations configured for that distribution.

Hence, the correct answer is: In each new AWS Region, request SSL/TLS certificates using AWS Certificate Manager for each FQDN. Associate the new certificates with the corresponding Application Load Balancer in the same AWS Region.

The option that says: In each new AWS Region, request for SSL/TLS certificates using AWS KMS for each FQDN. Associate the new certificates to the corresponding Application Load Balancer of the same AWS Region is incorrect because AWS KMS is not the right service to use to generate the SSL/TLS certificates. You have to utilize ACM instead.

The option that says: Use the AWS KMS in the US West (N. California) region to request for SSL/TLS certificates for each FQDN which will be used to all regions. Associate the new certificates to the new Application Load Balancer on each new AWS Region that the Architect will add is incorrect. You have to use the AWS Certificate Manager (ACM) service to generate the certificates and not AWS KMS as this service is primarily used for data encryption. Moreover, you have to associate the certificates that were generated from the same AWS Region where the load balancer is launched.

The option that says: Use the AWS Certificate Manager service in the US West (N. California) region to request for SSL/TLS certificates for each FQDN which will be used to all regions. Associate the new certificates to the new Application Load Balancer on each new AWS Region that the Architect will add is incorrect. You can only use the same SSL certificate from ACM in more than one AWS Region if you are attaching it to your CloudFront distribution only, and not to your Application Load Balancer. To use a certificate with Elastic Load Balancing for the same site (the same fully qualified domain name, or FQDN, or set of FQDNs) in a different Region, you must request a new certificate for each Region in which you plan to use it.

 

References:

https://aws.amazon.com/certificate-manager/faqs/

https://aws.amazon.com/premiumsupport/knowledge-center/associate-acm-certificate-alb-nlb/

https://docs.aws.amazon.com/elasticloadbalancing/latest/classic/elb-add-or-delete-listeners.html#add-listener-console

 

Check out these AWS Certificate Manager and Elastic Load Balancer Cheat Sheets:

https://tutorialsdojo.com/aws-certificate-manager/

https://tutorialsdojo.com/aws-elastic-load-balancing-elb/


54. Question
Category: CSAP – Architecture Design and Implementation Built for the Cloud
An international foreign exchange company has a serverless forex trading application that was built using AWS SAM and is hosted on AWS Serverless Application Repository. They have millions of users worldwide who use their online portal 24/7 to trade currencies. However, they are receiving a lot of complaints that it takes a few minutes for their users to log in to their portal lately, including occasional HTTP 504 errors. As the Solutions Architect, you are tasked to optimize the system and to significantly reduce the time to log in to improve the customers’ satisfaction.

Which of the following should you implement in order to improve the performance of the application with minimal cost? (Select TWO.)

Set up multiple and geographically disperse VPCs to various AWS regions then create a transit VPC to connect all of your resources. Deploy the Lambda function in each region using AWS SAM, in order to handle the requests faster.

Increase the cache hit ratio of your CloudFront distribution by configuring your origin to add a Cache-Control max-age directive to your objects, and specify the longest practical value for max-age.
Set up an origin failover by creating an origin group with two origins. Specify one as the primary origin and the other as the second origin which CloudFront automatically switches to when the primary origin returns specific HTTP status code failure responses.
Use Lambda@Edge to allow your Lambda functions to customize content that CloudFront delivers and to execute the authentication process in AWS locations closer to the users.
Deploy your application to multiple AWS regions to accommodate your users around the world. Set up a Route 53 record with latency routing policy to route incoming traffic to the region that provides the best latency to the user.
Incorrect
Lambda@Edge lets you run Lambda functions to customize the content that CloudFront delivers, executing the functions in AWS locations closer to the viewer. The functions run in response to CloudFront events, without provisioning or managing servers. You can use Lambda functions to change CloudFront requests and responses at the following points:

– After CloudFront receives a request from a viewer (viewer request)

– Before CloudFront forwards the request to the origin (origin request)

– After CloudFront receives the response from the origin (origin response)

– Before CloudFront forwards the response to the viewer (viewer response)



In the given scenario, you can use Lambda@Edge to allow your Lambda functions to customize the content that CloudFront delivers and to execute the authentication process in AWS locations closer to the users. In addition, you can set up an origin failover by creating an origin group with two origins with one as the primary origin and the other as the second origin which CloudFront automatically switches to when the primary origin fails. This will alleviate the occasional HTTP 504 errors that users are experiencing.

The option that says: Deploy your application to multiple AWS regions to accommodate your users around the world. Set up a Route 53 record with latency routing policy to route incoming traffic to the region that provides the best latency to the user is incorrect. Although this may resolve the performance issue, this solution entails a significant implementation cost since you have to deploy your application to multiple AWS regions. Remember that the scenario asks for a solution that will improve the performance of the application with minimal cost.

The option that says: Increase the cache hit ratio of your CloudFront distribution by configuring your origin to add a Cache-Control max-age directive to your objects, and specify the longest practical value for max-age is incorrect because improving the cache hit ratio for the CloudFront distribution is irrelevant in this scenario. You can improve your cache performance by increasing the proportion of your viewer requests that are served from CloudFront edge caches instead of going to your origin servers for content. However, take note that the problem in the scenario is the sluggish authentication process of your global users and not just the caching of the static objects.

 

References:

https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/high_availability_origin_failover.html

https://docs.aws.amazon.com/lambda/latest/dg/lambda-edge.html

 

Check out these Amazon CloudFront and AWS Lambda Cheat Sheets:

https://tutorialsdojo.com/amazon-cloudfront/

https://tutorialsdojo.com/aws-lambda/


55. Question
Category: CSAP – Operational Excellence and Automation
An online media streaming startup has deployed hundreds of containerized microservices using Amazon Elastic Container Service (Amazon ECS) with AWS Fargate. To gain deeper observability into its distributed architecture, the startup utilizes AWS Distro for OpenTelemetry to collect application traces and metrics. As new features roll out, the number of running ECS tasks steadily increases. The company also has plans to use ECS Anywhere to run and manage container-based applications in its on-premises data center to optimize its cloud workloads.

The engineering team wants to proactively prevent service disruptions due to hitting resource limits. Specifically, the team needs to be alerted when the number of concurrently running Fargate vCPUs exceeds 75% of the service quota’s maximum limit. The team is concerned about throttling limits and quotas and needs a solution that directly calculates current Fargate vCPU usage as a percentage of the applicable limit.A solutions architect must design a solution that sends a notification when the threshold is reached.

Which of the following is the MOST operationally efficient solution that meets these requirements?

Use AWS Service Quotas to request an increase in the Fargate task limit to 200% of the current limit. Configure AWS Health Dashboard to monitor for quota-related issues and use Amazon EventBridge to trigger an AWS Lambda function that sends notifications via Amazon SNS when the usage reaches 75% of the new limit.

Use Amazon CloudWatch to monitor service quotas published in the AWS/Usage metric namespace. Set up an alarm when the math expression metricId/SERVICE_QUOTA(metricId)*100 is greater than 75. Configure Amazon SNS to send notifications to the operations team.
Use Amazon CloudWatch Container Insights to monitor ECS clusters and tasks. Create a custom CloudWatch dashboard that displays the current Fargate task count and the account limit. Set up a CloudWatch alarm based on a custom metric that calculates the percentage of tasks used.

Use Amazon CloudWatch to monitor the sample count metric for each service in the ECS cluster. Create an alarm based on the math expression sample count/SERVICE_QUOTA(service)*100 when it exceeds 75. Use Amazon SNS to notify the operations team.
Incorrect
Amazon CloudWatch is a robust monitoring and observability service from Amazon Web Services (AWS). It collects and tracks performance metrics and log files, allowing for real-time analysis of application behavior. With the ability to set alarms for specific performance thresholds, CloudWatch enables quick responses to issues, enhancing system reliability. By providing valuable data and insights, it helps you monitor application health and optimize resource utilization efficiently.

Service Quotas are limits on the number of resources or operations that can be created or performed within an AWS account. These quotas exist to prevent accidental over-provisioning and to ensure service stability, and they can often be increased upon request to accommodate growing application needs.

Amazon Simple Notification Service (Amazon SNS) is a fully managed messaging service that enables the sending of messages, alerts, and notifications from applications to subscribers or other applications. It supports multiple protocols and can be used to fan out messages to large numbers of recipients, making it ideal for building distributed systems and microservices architectures.

CloudWatch Alarms is a valuable feature of Amazon CloudWatch that allows users to respond automatically when monitored metrics cross predefined thresholds. You can set thresholds for various performance indicators, and when these are reached, exceeded, or dropped below, CloudWatch Alarms can send notifications or trigger automated actions to help maintain system performance effectively.

Setting an Alarm Condition in CloudWatch Alarm example

Amazon Web Services (AWS) offers metrics on service quota usage through CloudWatch in the AWS/Usage namespace, including data on the Fargate vCPU utilization. To effectively monitor this usage, a CloudWatch alarm can be created using the expression: metricid/SERVICE_QUOTA(metricid)*100. Here, metricid is an alias that represents the vCPU count metric in Fargate. SERVICE_QUOTA() is a built-in CloudWatch function that retrieves the service quota for a specific resource. This function can be used to monitor and alert when the usage for a particular resource approaches its service quota limit. For example, when you want to monitor Fargate vCPUs, SERVICE_QUOTA(metricid) will give you the maximum value allowed by the service, which can then be used to set up alerts or perform further calculations, like determining when you’re approaching 75% of the allowed quota.

Setting the alarm to trigger when usage exceeds 75 serves as a proactive measure, alerting the operations team via an Amazon Simple Notification Service (SNS) topic.

This solution is efficient as it utilizes AWS services to minimize complexity and avoid custom metrics. Additionally, it provides real-time monitoring, enabling timely actions to prevent service disruptions. By implementing this strategy, the engineering team can effectively manage resource limits and ensure smooth operations.

Hence, the correct answer is: Use Amazon CloudWatch to monitor service quotas published in the AWS/Usage metric namespace. Set up an alarm when the math expression metricId/SERVICE_QUOTA(metricId)*100 is greater than 75. Configure Amazon SNS to send notifications to the operations team.

The option that says: Use Amazon CloudWatch to monitor the sample count metric for each service in the ECS cluster. Create an alarm based on the math expression sample count/SERVICE_QUOTA(service)*100 when it exceeds 75. Use Amazon SNS to notify the operations team is incorrect because it primarily focuses on the sample count metric, which monitors the count of requests or invocations in the ECS cluster. The sample count does not directly represent the quota usage or the number of running ECS tasks.

The option that says: Use AWS Service Quotas to request an increase in the Fargate task limit to 200% of the current limit. Configure AWS Health Dashboard to monitor for quota-related issues and use Amazon EventBridge to trigger an AWS Lambda function that sends notifications via Amazon SNS when the usage reaches 75% of the new limit is incorrect because it focuses on increasing the quota rather than monitoring it. While increasing the quota might be helpful, it doesn’t address the requirement to monitor and notify when reaching 75% of the limit. Additionally, AWS Health is not designed for proactive monitoring of approaching quota limits; it’s typically used for reactive notifications about service health and quota-related issues.

The option that says: Use Amazon CloudWatch Container Insights to monitor ECS clusters and tasks. Create a custom CloudWatch dashboard that displays the current Fargate task count and the account limit. Set up a CloudWatch alarm based on a custom metric that calculates the percentage of tasks used is incorrect because it only focuses on creating a custom dashboard and metric, which requires additional effort and configuration to track the percentage of tasks used manually. AWS typically provides built-in metrics through the AWS/Usage namespace, making it unnecessary to create custom metrics for this use case. While this approach could work, it is less efficient and requires more maintenance than leveraging native AWS Service Quotas integration with CloudWatch.

 

References:

https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch-Quotas-Visualize-Alarms.html

https://docs.aws.amazon.com/servicequotas/latest/userguide/intro.html

https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/cloudwatch_architecture.html

 

Check out these Amazon SNS, Amazon ECS, and Amazon CloudWatch Cheat Sheets:

https://tutorialsdojo.com/amazon-sns/

https://tutorialsdojo.com/amazon-elastic-container-service-amazon-ecs/

https://tutorialsdojo.com/amazon-cloudwatch/


56. Question
Category: CSAP – Architecture Design and Implementation Built for the Cloud
A print media company operates a popular on-premises web application that allows users worldwide to search historical newspaper archives and retrieve individual newspaper pages. The company has digitized its newspaper collection into PNG images and uses licensed Optical Character Recognition (OCR) software to extract searchable text. However, the OCR software license is approaching expiration, and the existing infrastructure struggles to accommodate increasing traffic.

The company plans to migrate the application to AWS and replace the licensed OCR software with a managed AI solution. The new architecture must provide durable image storage, highly available web hosting, scalable full-text search, and automated text extraction from scanned newspaper pages while minimizing infrastructure management.

Which solution will meet these requirements with the LEAST operational overhead?

Store the newspaper images in Amazon S3 Intelligent-Tiering and deploy the existing application on Spot Instances in an Auto Scaling group. Install the existing OCR software on each instance and use Amazon OpenSearch Service to index the extracted text for searching.
Store the newspaper images in Amazon S3 and distribute them globally using Amazon CloudFront. Deploy the web application in a load-balanced AWS Elastic Beanstalk environment across multiple Availability Zones. Use Amazon Bedrock Data Automation to extract text from scanned images and Amazon OpenSearch Service to index and search the extracted content.
Deploy the application on Amazon EC2 instances behind an Application Load Balancer across multiple Availability Zones. Store the newspaper images on Amazon EBS volumes and install an open-source OCR engine and search application on the instances.
Store the newspaper images in Amazon S3 and host the website using S3 static website hosting. Configure Amazon Athena to query the PNG files directly for newspaper text and use S3 Lifecycle policies to transition the images to S3 Glacier Flexible Retrieval after three months.
Incorrect
Amazon Bedrock Data Automation (BDA) is a managed capability of Amazon Bedrock that extracts meaningful information from unstructured content, including documents, images, audio, and video. It supports image text detection, which identifies and extracts text appearing in images. For scanned newspaper pages stored in PNG format, Bedrock Data Automation can generate machine-readable text and provide information about detected text locations, reducing the need to manage traditional OCR software or dedicated machine learning infrastructure.

Amazon OpenSearch Service is a managed search and analytics service that supports indexing and searching large volumes of textual data. The company can index the extracted newspaper text along with metadata identifying the original page, publication date, and corresponding S3 object. The web application can then perform full-text searches against OpenSearch instead of examining individual image files for every search request.

For durable storage and global content delivery, Amazon S3 provides object storage for the newspaper images, while Amazon CloudFront caches frequently requested pages at edge locations closer to users. AWS Elastic Beanstalk can manage the web application’s infrastructure, including load balancing and Auto Scaling across multiple Availability Zones, improving availability and reducing operational overhead.

Newspaper Archive Modernization Architecture

In this scenario, the company needs to replace its existing OCR software while improving the scalability, durability, and availability of its newspaper archive platform. Amazon Bedrock Data Automation addresses the text extraction requirement without the need to maintain a custom OCR engine. Amazon OpenSearch Service enables efficient searches across the extracted newspaper content, while Amazon S3 and CloudFront provide durable storage and low-latency global image delivery.

Deploying the application through a load-balanced Elastic Beanstalk environment across multiple Availability Zones also provides automatic scaling and improved fault tolerance. Together, these services satisfy the company’s requirements while reducing the administrative effort associated with maintaining servers, storage volumes, and OCR software.

Hence, the correct answer is: Store the newspaper images in Amazon S3 and distribute them globally using Amazon CloudFront. Deploy the web application in a load-balanced AWS Elastic Beanstalk environment across multiple Availability Zones. Use Amazon Bedrock Data Automation to extract text from scanned images and Amazon OpenSearch Service to index and search the extracted content.

The option that says: Deploy the application on Amazon EC2 instances behind an Application Load Balancer across multiple Availability Zones. Store the newspaper images on Amazon EBS volumes and install an open-source OCR engine and search application on the instances is incorrect because although an Application Load Balancer and multiple Availability Zones can improve application availability, storing the newspaper archive on EBS volumes introduces unnecessary storage management and scaling complexity. The company would also need to maintain the OCR engine and search application, increasing operational overhead compared with managed AWS services.

The option that says: Store the newspaper images in Amazon S3 and host the website using S3 static website hosting. Configure Amazon Athena to query the PNG files directly for newspaper text and use S3 Lifecycle policies to transition the images to S3 Glacier Flexible Retrieval after three months is incorrect because Amazon Athena primarily queries structured and supported semi-structured data rather than performing OCR on PNG images. Athena cannot simply extract searchable text directly from scanned newspaper images. Furthermore, objects transitioned to S3 Glacier Flexible Retrieval require restoration before ordinary access, making this storage class unsuitable for newspaper pages that must remain immediately retrievable.

The option that says: Store the newspaper images in Amazon S3 Intelligent-Tiering and deploy the existing application on Spot Instances in an Auto Scaling group. Install the existing OCR software on each instance and use Amazon OpenSearch Service to index the extracted text for searching is incorrect because although S3 Intelligent-Tiering can optimize storage costs and OpenSearch supports full-text search, the solution still depends on the existing OCR software whose license is expiring. Additionally, Spot Instances can be interrupted when EC2 reclaims capacity. Relying on Spot Instances alone for the application’s production capacity does not provide the required availability.

 

References:

https://docs.aws.amazon.com/bedrock/latest/userguide/bda.html

https://docs.aws.amazon.com/bedrock/latest/userguide/bda-ouput-image.html

https://docs.aws.amazon.com/bedrock/latest/userguide/bda-using-api.html

https://docs.aws.amazon.com/opensearch-service/latest/developerguide/what-is.html

https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html

 

Check out these Amazon OpenSearch Service and Amazon Bedrock Data Automation Cheat Sheets:

https://tutorialsdojo.com/amazon-opensearch-service/

https://tutorialsdojo.com/amazon-bedrock-data-automation-cheat-sheet/


57. Question
Category: CSAP – Architecture Design and Implementation Built for the Cloud
A multinational investment bank has a hybrid cloud architecture that uses a single 1 Gbps AWS Direct Connect connection to integrate the on-premises network to the AWS Cloud. To manage the massive scale of the daily transactional data lakes, the bank utilizes Apache Iceberg tables stored on Amazon S3.

The bank has a total of 10 VPCs, which are all connected to the on-premises data center via the same Direct Connect connection that the engineer manages. Based on the recent IT audit, the existing network setup has a single point of failure that needs to be addressed immediately.

Which of the following is the MOST cost-effective solution that should be implemented in order to improve the connection redundancy of the hybrid network?

Establish a new point-to-point Multiprotocol Label Switching (MPLS) connection to all of your 10 VPCs. Configure BGP to use this new connection with an active/passive routing.
Establish another 1 Gbps Direct Connect connection using a public Virtual Interface (VIF). Prepare a VPN tunnel that will terminate on the virtual private gateway (VGW) of the respective VPC using the public VIF. Handle the failover to the VPN connection through the use of BGP.
Establish VPN tunnels from your on-premises data center to each of the 10 VPCs. Terminate each VPN tunnel connection at the virtual private gateway (VGW) of the respective VPC. Configure BGP for route management.
Establish another 1 Gbps Direct Connect connection with corresponding private Virtual Interfaces (VIFs) to connect all of the 10 VPCs individually. Set up a Border Gateway Protocol (BGP) peering session for all of the VIFs.
Incorrect
With AWS Direct Connect plus VPN, you can combine one or more AWS Direct Connect dedicated network connections with the Amazon VPC VPN. This combination provides an IPsec-encrypted private connection that also reduces network costs, increases bandwidth throughput, and provides a more consistent network experience than Internet-based VPN connections.

You can use AWS Direct Connect to establish a dedicated network connection between your network and create a logical connection to public AWS resources, such as an Amazon virtual private gateway IPsec endpoint. This solution combines the AWS managed benefits of the VPN solution with low latency, increased bandwidth, more consistent benefits of the AWS Direct Connect solution, and an end-to-end, secure IPsec connection.

Customer network connecting to two AWS VPCs via Direct Connect and VPN

It costs a lot of money to establish a Direct Connect connection which you rarely use. For a more cost-effective solution, you can configure a backup VPN connection for failover with your AWS Direct Connect connection.

If you want a short-term or lower-cost solution, you might consider configuring a hardware VPN as a failover option for a Direct Connect connection. VPN connections are not designed to provide the same level of bandwidth available to most Direct Connect connections. Ensure that your use case or application can tolerate a lower bandwidth if you are configuring a VPN as a backup to a Direct Connect connection.

Hence, the correct answer is: Establish VPN tunnels from your on-premises data center to each of the 10 VPCs. Terminate each VPN tunnel connection at the virtual private gateway (VGW) of the respective VPC. Configure BGP for route management.

The following options are incorrect:

– Establish another 1 Gbps Direct Connect connection using a public Virtual Interface (VIF). Prepare a VPN tunnel that will terminate on the virtual private gateway (VGW) of the respective VPC using the public VIF. Handle the failover to the VPN connection through the use of BGP.

– Establish another 1 Gbps Direct Connect connection with corresponding private Virtual Interfaces (VIFs) to connect all of the 10 VPCs individually. Set up a Border Gateway Protocol (BGP) peering session for all of the VIFs.

Establishing yet another 1 Gbps AWS Direct Connect connection is not a cost-effective solution. It is better to establish a VPN connection instead as a backup.

The option that says: Establishing a new point-to-point Multiprotocol Label Switching (MPLS) connection to all of your 10 VPCs and Configuring BGP to use this new connection with an active/passive routing is incorrect because you can’t directly connect to your Multiprotocol Label Switching (MPLS) to AWS. To integrate your MPLS infrastructure, you need to set up a colocation with Direct Connect by placing the CGW in the same physical facility as the Direct Connect location, which will facilitate a local cross-connect between the CGW and AWS devices.

 

References:

https://docs.aws.amazon.com/whitepapers/latest/hybrid-connectivity/vpn-connection-as-a-backup-to-aws-dx-connection-example.html

https://docs.aws.amazon.com/whitepapers/latest/aws-vpc-connectivity-options/aws-direct-connect-plus-vpn-network-to-amazon.html

https://aws.amazon.com/answers/networking/aws-network-connectivity-over-mpls/

 

Check out this AWS Direct Connect Cheat Sheet:

https://tutorialsdojo.com/aws-direct-connect/


58. Question
Category: CSAP – Cost-Optimized Architecture Design
A company develops new Android and iOS mobile apps. The company is considering storing user customization data in AWS. This would provide a more uniform cross-platform experience for users who access its apps on multiple mobile devices. The preference data for each user is estimated to be 4 KB in size. Additionally, 3 million customers are expected to use the application regularly, with social login accounts for easier authentication. The team is already using Amazon Keyspaces (for Apache Cassandra) for processing streaming analytics data, but it does not align with the small, per‑user data access pattern needed here.

How should the Solutions Architect design a highly available, cost-effective, scalable, and secure solution to meet the above requirements?

Launch an Amazon RDS MySQL instance in 2 availability zones to contain the user preference data. Deploy a public-facing application on a server in front of the database, which will manage authentication and access controls.
Provision a table in Amazon DynamoDB containing an item for each user with the necessary attributes to hold the user preferences. The mobile app will query the user preferences directly from the table. Use STS, Web Identity Federation, and DynamoDB's Fine-Grained Access Control for authentication and authorization.
Create an Amazon RDS MySQL instance with multiple read replicas in 2 availability zones to store the user preference data. The mobile application will then query the user preferences from the read replicas. Finally, utilize MySQL's user management and access privilege system to handle the security and access credentials of the users.
Have the user preference data stored in Amazon S3, and set up an Amazon DynamoDB table with an item for each user and an item attribute referencing the user's S3 object. The mobile app will retrieve the S3 URL from DynamoDB and then access the S3 object directly utilizing STS, Web Identity Federation, and S3 Access Points.
Incorrect
Take note that the question mentioned the use of social media logins. With web identity federation, you don’t need to create custom sign-in code or manage your own user identities. Instead, users of your app can sign in using a well-known identity provider (IdP) —such as Login with Amazon, Facebook, Google, or any other OpenID Connect (OIDC)-compatible IdP- receive an authentication token, and then exchange that token for temporary security credentials in AWS that map to an IAM role with permissions to use the resources in your AWS account. Using an IdP helps you keep your AWS account secure, because you don’t have to embed and distribute long-term security credentials with your application.

Amazon DynamoDB Sample items

Hence, the correct answer is: Provision a table in Amazon DynamoDB containing an item for each user with the necessary attributes to hold the user preferences. The mobile app will query the user preferences directly from the table. Use STS, Web Identity Federation, and DynamoDB’s Fine-Grained Access Control for authentication and authorization because it uses DynamoDB for scalability and cost-efficiency. It uses federated access using a Web Identity Provider and fine-grained access privileges for authenticating access.

The option that says: Have the user preference data stored in Amazon S3, and set up an Amazon DynamoDB table with an item for each user and an item attribute referencing the user’s S3 object. The mobile app will retrieve the S3 URL from DynamoDB and then access the S3 object directly utilizing STS, Web Identity Federation, and S3 Access Points is incorrect because it doesn’t use DynamoDB’s built-in Fine-Grained Access Control for authentication and authorization. Additionally, using an Amazon S3 bucket with DynamoDB is recommended for storing large data, with the metadata stored in DynamoDB. The user preference data is only 4KB in size, which can be stored effectively in a DynamoDB table. The use of S3 Access Points is not necessary because these are just unique hostnames that enforce distinct permissions and network controls for any request made through the access point.

The option that says: Launch an Amazon RDS MySQL instance in 2 availability zones to contain the user preference data. Deploy a public-facing application on a server in front of the database, which will manage authentication and access controls is incorrect because RDS MySQL is not as scalable and cost-effective as DynamoDB.

The option that says: Create an Amazon RDS MySQL instance with multiple read replicas in 2 availability zones to store the user preference data. The mobile application will then query the user preferences from the read replicas. Finally, utilize MySQL’s user management and access privilege system to handle the security and access credentials of the users is incorrect because RDS MySQL is not as scalable and cost-effective as DynamoDB. Additionally, the user management and access privilege system for RDS cannot be used to control access.

References:

https://aws.amazon.com/dynamodb/developer-resources

https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/bp-use-s3-too.html

 

Check out this Amazon DynamoDB Cheat Sheet:

https://tutorialsdojo.com/amazon-dynamodb/


59. Question
Category: CSAP – Architecture Design and Implementation Built for the Cloud
A multinational financial firm plans to do a multi-regional deployment of its cryptocurrency trading application that’s being heavily used in the US and in Europe. The containerized application uses Kubernetes and has Amazon DynamoDB Global Tables as a centralized database to store and sync the data from two regions. Amazon S3 Multi-Region Access Points are also used for object storage workloads and hosting static assets. The underlying infrastructure utilizes Cluster Autoscaler to automatically provision new worker nodes when resource utilization peaks.

The architecture has distributed computing resources with several public-facing Application Load Balancers (ALBs). The Network team of the firm manages the public DNS internally and wishes to make the application available through an apex domain for easier access.

Which is the MOST operationally efficient solution that the Solutions Architect should implement to meet the above requirements?

Launch an AWS Transit Gateway that targets specific ALBs in the required AWS Regions. Create a CNAME record in Amazon Route 53 that directly points your custom domain name to the DNS name assigned to the Transit Gateway.
Set up an AWS Transit Gateway with a multicast domain that targets specific ALBs in the required AWS Regions. Create a public record in Amazon Route 53 using the static IP address of the Transit Gateway.
Launch an AWS Global Accelerator with several endpoint groups that target the ALBs in all the relevant AWS Regions. Create an Amazon Route 53 Resolver Inbound Endpoint that points your custom domain name to the CNAME assigned to your accelerator.
Set up an AWS Global Accelerator, which has several endpoint groups that target specific endpoints and ALBs on the required AWS Regions. Create a public alias record in Amazon Route 53 that points your custom domain name to the DNS name assigned to your accelerator.
Incorrect
AWS Global Accelerator is a service in which you create accelerators to improve the performance of your applications for local and global users. Depending on the type of accelerator you choose, you can gain additional benefits:

-With a standard accelerator, you can improve the availability of your internet applications that are used by a global audience. With a standard accelerator, Global Accelerator directs traffic over the AWS global network to endpoints in the nearest Region to the client.

-With a custom routing accelerator, you can map one or more users to a specific destination among many destinations.

For standard accelerators, Global Accelerator uses the AWS global network to route traffic to the optimal regional endpoint based on health, client location, and policies that you configure, which increases the availability of your applications. Endpoints for standard accelerators can be Network Load Balancers, Application Load Balancers, Amazon EC2 instances, or Elastic IP addresses that are located in one AWS Region or multiple Regions. The service reacts instantly to changes in health or configuration to ensure that internet traffic from clients is always directed to healthy endpoints.

Custom routing accelerators only support virtual private cloud (VPC) subnet endpoint types and route traffic to private IP addresses in that subnet.

AWS Global Accelerator multi-region routing architecture diagram

In most scenarios, you can configure DNS to use your custom domain name (such as www.tutorialsdojo.com) with your accelerator instead of using the assigned static IP addresses or the default DNS name. First, using Amazon Route 53 or another DNS provider, create a domain name, and then add or update DNS records with your Global Accelerator IP addresses. Or you can associate your custom domain name with the DNS name for your accelerator. Complete the DNS configuration and wait for the changes to propagate over the internet. Now when a client makes a request using your custom domain name, the DNS server resolves it to the IP addresses in random order or to the DNS name for your accelerator.

To use your custom domain name with Global Accelerator when you use Route 53 as your DNS service, you create an alias record that points your custom domain name to the DNS name assigned to your accelerator. An alias record is a Route 53 extension to DNS. It’s similar to a CNAME record, but you can create an alias record both for the root domain, such as example.com, and for subdomains, such as www.tutorialsdojo.com.

Hence, the correct answer is: Set up an AWS Global Accelerator, which has several endpoint groups that target specific endpoints and ALBs on the required AWS Regions. Create a public alias record in Amazon Route 53 that points your custom domain name to the DNS name assigned to your accelerator.

The option that says: Set up an AWS Transit Gateway with a multicast domain that targets specific ALBs in the required AWS Regions. Create a public record in Amazon Route 53 using the static IP address of the Transit Gateway is incorrect because an AWS Transit Gateway is not meant to be used to distribute traffic to multiple ALBs. In addition, a multicast domain is primarily used to deliver a single stream of data to multiple receiving computers simultaneously. Transit Gateway supports routing multicast traffic between subnets of attached VPCs and not ALBs. You have to use an AWS Global Accelerator instead, since you can configure an accelerator to have several endpoint groups that point to multiple ALBs.

The option that says: Launch an AWS Transit Gateway that targets specific ALBs in the required AWS Regions. Create a CNAME record in Amazon Route 53 that directly points your custom domain name to the DNS name assigned to the Transit Gateway is incorrect. As mentioned in the above rationale, an AWS Transit Gateway is not suitable to be used to integrate all the ALBs. Creating a CNAME record is also not right since the scenario explicitly mentioned that you have to use the apex domain. Remember that a CNAME record cannot be used for apex domain configuration in Amazon Route 53. You have to create a public alias record instead.

The option that says: Launch an AWS Global Accelerator with several endpoint groups that target the ALBs in all the relevant AWS Regions. Create an Amazon Route 53 Resolver Inbound Endpoint that points your custom domain name to the CNAME assigned to your accelerator is incorrect. Although the use of AWS Global Accelerator is a valid solution, creating a Route53 Resolver Inbound Endpoint is irrelevant. An Inbound Resolver endpoint simply allows DNS queries to your Amazon VPCs from your on-premises network or another VPC.

 

References:

https://aws.amazon.com/global-accelerator/

https://docs.aws.amazon.com/global-accelerator/latest/dg/dns-addressing-custom-domains.mapping-your-custom-domain.html

https://docs.aws.amazon.com/global-accelerator/latest/dg/dns-addressing-custom-domains.dns-addressing.html

 

Check out this AWS Global Accelerator Cheat Sheet:

https://tutorialsdojo.com/aws-global-accelerator/


60. Question
Category: CSAP – Architecture Design and Implementation Built for the Cloud
A company has launched a company-wide bug bounty program to find and patch up security vulnerabilities in your web applications as well as the underlying cloud resources. As the solutions architect, you are focused on checking system vulnerabilities on AWS resources for DDoS attacks. Due to budget constraints, the company cannot afford to enable AWS Shield Advanced to prevent higher-level attacks.

Which of the following are the best techniques to help mitigate Distributed Denial of Service (DDoS) attacks for cloud infrastructure hosted in AWS? (Select TWO.)

Use an Application Load Balancer (ALB) to reduce the risk of overloading your application by distributing traffic across many backend instances. Integrate AWS WAF and the ALB to protect your web applications from common web exploits that could affect application availability.

Use an Amazon CloudFront distribution for both static and dynamic content of your web applications. Add CloudWatch alerts to automatically look and notify the Operations team for high CPUUtilization and NetworkIn metrics, as well as to trigger Auto Scaling of your EC2 instances.
Use Reserved EC2 instances to ensure that each instance has the maximum performance possible. Use AWS WAF to protect your web applications from common web exploits that could affect application availability.
Use S3 as a POSIX-compliant storage instead of EBS Volumes for storing data. Install the SSM agent to all of your instances and use AWS Systems Manager Patch Manager to automatically patch your instances.
Add multiple Elastic Network Interfaces to each EC2 instance and use Enhanced Networking to increase the network bandwidth.
Incorrect
The following options are the correct answers in this scenario as they can help mitigate the effects of DDoS attacks:

– Use an Amazon CloudFront distribution for both static and dynamic content of your web applications. Add CloudWatch alerts to automatically look and notify the Operations team for high CPUUtilization and NetworkIn metrics, as well as to trigger Auto Scaling of your EC2 instances.

– Use an Application Load Balancer (ALB) to reduce the risk of overloading your application by distributing traffic across many backend instances. Integrate AWS WAF and the ALB to protect your web applications from common web exploits that could affect application availability.

Amazon CloudFront is a content delivery network (CDN) service that can be used to deliver your entire website, including static, dynamic, streaming, and interactive content. Persistent TCP connections and variable time-to-live (TTL) can be used to accelerate delivery of content, even if it cannot be cached at an edge location. This allows you to use Amazon CloudFront to protect your web application, even if you are not serving static content. Amazon CloudFront only accepts well-formed connections to prevent many common DDoS attacks like SYN floods and UDP reflection attacks from reaching your origin.



Larger DDoS attacks can exceed the size of a single Amazon EC2 instance. To mitigate these attacks, you will want to consider options for load balancing excess traffic. With Elastic Load Balancing (ELB), you can reduce the risk of overloading your application by distributing traffic across many backend instances. ELB can scale automatically, allowing you to manage larger volumes of unanticipated traffic, like flash crowds or DDoS attacks.

Another way to deal with application layer attacks is to operate at scale. In the case of web applications, you can use ELB to distribute traffic to many Amazon EC2 instances that are overprovisioned or configured to auto scale for the purpose of serving surges of traffic, whether it is the result of a flash crowd or an application layer DDoS attack. Amazon CloudWatch alarms are used to initiate Auto Scaling, which automatically scales the size of your Amazon EC2 fleet in response to events that you define. This protects application availability even when dealing with an unexpected volume of requests.

The option that says: Use S3 as a POSIX-compliant storage instead of EBS Volumes for storing data. Install the SSM agent to all of your instances and use AWS Systems Manager Patch Manager to automatically patch your instances is incorrect because using S3 instead of EBS Volumes is mainly for addressing scalability to your storage requirements and not for avoiding DDoS attacks. In addition, Amazon S3 is not a POSIX-compliant storage.

The option that says: Add multiple Elastic Network Interfaces to each EC2 instance and use Enhanced Networking to increase the network bandwidth is incorrect. Even if you add multiple ENIs and are using Enhanced Networking to increase the network throughput of the instances, the CPU of the instance will be saturated with the DDoS requests which will cause the application to be unresponsive.

The option that says: Use Reserved EC2 instances to ensure that each instance has the maximum performance possible. Use AWS WAF to protect your web applications from common web exploits that could affect application availability is incorrect because using Reserved EC2 instances does not provide any additional computing performance compared to other EC2 types.

 

References:

https://docs.aws.amazon.com/waf/latest/developerguide/shield-chapter.html

https://docs.aws.amazon.com/waf/latest/developerguide/what-is-aws-waf.html

https://d0.awsstatic.com/whitepapers/DDoS_White_Paper_June2015.pdf

 

Check out this Amazon CloudFront Cheat Sheet:

https://tutorialsdojo.com/amazon-cloudfront/

 

Best practices on DDoS Attack Mitigation:

https://youtu.be/HnoZS5jj7pk


61. Question
Category: CSAP – Architecture Design and Implementation Built for the Cloud
A company has several IoT-enabled devices and sells it to customers around the globe. Every 5 minutes, each IoT device sends back a data file that includes the device status and other information to an Amazon S3 bucket. Every midnight, a Python cron job runs from an Amazon EC2 instance to read and process each data file in the S3 bucket and load the values into a designated Amazon RDS database. The cron job takes about 10 minutes to process a day’s worth of data. After each data file is processed, it is eventually deleted from the S3 bucket. The company wants to expedite the process and access the processed data on the RDS as soon as possible.

Which of the following actions should be implemented to achieve this requirement with the LEAST amount of effort?

Convert the Python script cron job to an AWS Lambda function. Create an Amazon EventBridge rule scheduled at 1-minute intervals and trigger the Lambda function. Create parallel Amazon CloudWatch rules that trigger the same Lambda function to further reduce the processing time.
Convert the Python script cron job to an AWS Lambda function. Configure the S3 bucket event notifications to trigger the Lambda function whenever an object is uploaded to the bucket.
Increase the EC2 instance size and spawn more instances to speed up the processing of the data files. Set the Python script cron job schedule to a 1-minute interval to further improve the access time.
Convert the Python script cron job to an AWS Lambda function. Configure AWS CloudTrail to log data events of the S3 bucket. Set up an Amazon EventBridge rule to trigger the Lambda function whenever an upload event on the S3 bucket occurs.
Incorrect
The Amazon S3 notification feature enables you to receive notifications when certain events happen in your bucket. To enable notifications, you must first add a notification configuration that identifies the events you want Amazon S3 to publish and the destinations where you want Amazon S3 to send the notifications. You store this configuration in the notification subresource that is associated with a bucket. Amazon S3 event notifications are designed to be delivered at least once. Typically, event notifications are delivered in seconds but can sometimes take a minute or longer.

Amazon S3 Events Notifications

Currently, Amazon S3 can publish notifications for the following events:

New object created events — Amazon S3 supports multiple APIs to create objects. You can request a notification when only a specific API is used (for example, s3:ObjectCreated:Put), or you can use a wildcard (for example, s3:ObjectCreated:*) to request a notification when an object is created regardless of the API used.

Object removal events — Amazon S3 supports deletes of versioned and unversioned objects. For information about object versioning, see Object Versioning and Using versioning.

Restore object events — Amazon S3 supports the restoration of objects archived to the S3 Glacier storage classes. Your request to be notified of object restoration completion by using s3:ObjectRestore:Completed. You use s3:ObjectRestore:Post to request notification of the initiation of a restore.

Reduced Redundancy Storage (RRS) object lost events — Amazon S3 sends a notification message when it detects that an object of the RRS storage class has been lost.

Replication events — Amazon S3 sends event notifications for replication configurations that have S3 Replication Time Control (S3 RTC) enabled. It sends these notifications when an object fails replication, when an object exceeds the 15-minute threshold, when an object is replicated after the 15-minute threshold, and when an object is no longer tracked by replication metrics. It publishes a second event when that object replicates to the destination Region.

Enabling notifications is a bucket-level operation; that is, you store notification configuration information in the notification subresource associated with a bucket. After creating or changing the bucket notification configuration, typically you need to wait 5 minutes for the changes to take effect. Amazon S3 supports the following destinations where it can publish events: Amazon Simple Notification Service (Amazon SNS) topic, Amazon Simple Queue Service (Amazon SQS) queue, and AWS Lambda.

Hence, the correct answer is: Convert the Python script cron job to an AWS Lambda function. Configure the S3 bucket event notifications to trigger the Lambda function whenever an object is uploaded to the bucket because this provides the best processing and access time. Each of the data files will be processed almost immediately once uploaded to the S3 bucket.

The option that says: Increase the EC2 instance size and spawn more instances to speed up the processing of the data files. Set the Python script cron job schedule to a 1-minute interval to further improve the access time is incorrect. This solution is unreliable since the Amazon EC2 instances can process the same data file at the same time, and because of the limitations of cron, the minimum interval for processing is only 1 minute.

The option that says: Convert the Python script cron job to an AWS Lambda function. Configure AWS CloudTrail to log data events of the S3 bucket. Set up an Amazon EventBridge rule to trigger the Lambda function whenever an upload event on the S3 bucket occurs is incorrect. Although this is possible, you do not have to use CloudTrail and Amazon EventBridge to satisfy the given requirement. This solution entails a lot of steps. You can simply use the Amazon S3 event notification feature that can trigger the Lambda function directly.

The option that says: Convert the Python script cron job to an AWS Lambda function. Create an Amazon EventBridge rule scheduled at 1-minute intervals and trigger the Lambda function. Create parallel Amazon CloudWatch rules that trigger the same Lambda function to further reduce the processing time is incorrect. The scheduled Amazon EventBridge rule can only have a minimum of 1-minute intervals. Using Amazon S3 Event notifications as triggers will result in near-real-time processing of the data files.

 

References:

https://docs.aws.amazon.com/AmazonS3/latest/dev/NotificationHowTo.html

https://docs.aws.amazon.com/lambda/latest/dg/with-s3-example.html#with-s3-example-configure-event-source

https://docs.aws.amazon.com/AmazonCloudWatch/latest/events/ScheduledEvents.html

 

Check out this Amazon S3 Cheat Sheet:

https://tutorialsdojo.com/amazon-s3/


62. Question
Category: CSAP – Architecture Design and Implementation Built for the Cloud
A top university has launched its serverless online portal using AWS Lambda and Amazon API Gateway REST API in AWS that enables students to enroll, manage class schedules, and view grades online. After a few weeks, the portal abruptly stopped working and lost all of its data. The university hired an external cybersecurity consultant, and based on the investigation, the outage was due to an SQL injection vulnerability on the portal’s login page, in which the attacker injected malicious SQL code. The university also needs to track historical configuration changes to its firewall rules.

Which of the following is the most suitable and cost-effective solution to avoid another SQL injection attack against the university’s infrastructure in AWS?

Block the IP address of the attacker in the Network Access Control List of your VPC and then set up an Amazon CloudFront distribution. Set up AWS WAF to add a web access control list (web ACL) in front of the CloudFront distribution to block requests that contain malicious SQL code. Use AWS Config to track changes to your web access control lists (web ACLs) such as the creation and deletion of rules including the updates to the WAF rule configurations.
Create a new Application Load Balancer (ALB) and set up AWS WAF in the load balancer. Place the API Gateway behind the ALB and configure a web access control list (web ACL) in front of the ALB to block requests that contain malicious SQL code. Use AWS Firewall Manager to track changes to your web access control lists (web ACLs) such as the creation and deletion of rules including the updates to the WAF rule configurations.
Use AWS WAF to add a web access control list (web ACL) in front of the API Gateway to block requests that contain malicious SQL code. Use AWS Config to track changes to your web access control lists (web ACLs) such as the creation and deletion of rules including the updates to the WAF rule configurations.
Use AWS WAF to add a web access control list (web ACL) in front of the Lambda functions to block requests that contain malicious SQL code. Use AWS Firewall Manager, to track changes to your web access control lists (web ACLs) such as the creation and deletion of rules including the updates to the WAF rule configurations.
Incorrect
AWS WAF is a web application firewall that helps protect your web applications from common web exploits that could affect application availability, compromise security, or consume excessive resources. With AWS Config, you can track changes to WAF web access control lists (web ACLs). For example, you can record the creation and deletion of rules and rule actions, as well as updates to WAF rule configurations.

AWS WAF

AWS WAF gives you control over which traffic to allow or block to your web applications by defining customizable web security rules. You can use AWS WAF to create custom rules that block common attack patterns, such as SQL injection or cross-site scripting, and rules that are designed for your specific application. New rules can be deployed within minutes, letting you respond quickly to changing traffic patterns. Also, AWS WAF includes a full-featured API that you can use to automate the creation, deployment, and maintenance of web security rules.

Hence, the correct answer is: Use AWS WAF to add a web access control list (web ACL) in front of the API Gateway to block requests that contain malicious SQL code. Use AWS Config to track changes to your web access control lists (web ACLs) such as the creation and deletion of rules including the updates to the WAF rule configurations.

The option that says: Use AWS WAF to add a web access control list (web ACL) in front of the Lambda functions to block requests that contain malicious SQL code. Use AWS Firewall Manager, to track changes to your web access control lists (web ACLs) such as the creation and deletion of rules including the updates to the WAF rule configurations is incorrect because you have to use AWS WAF in front of the API Gateway and not directly to the Lambda functions. AWS Firewall Manager is primarily used to manage your Firewall across multiple AWS accounts under your AWS Organizations and hence, it is not suitable for tracking changes to WAF web access control lists. You should use AWS Config instead.

The option that says: Block the IP address of the attacker in the Network Access Control List of your VPC and then set up an Amazon CloudFront distribution. Set up AWS WAF to add a web access control list (web ACL) in front of the CloudFront distribution to block requests that contain malicious SQL code. Use AWS Config to track changes to your web access control lists (web ACLs) such as the creation and deletion of rules including the updates to the WAF rule configurations is incorrect. Even though it is valid to use AWS WAF with CloudFront, it entails an additional and unnecessary cost to launch a CloudFront distribution for this scenario. There is no requirement that the serverless online portal should be scalable and be accessible around the globe; hence, a CloudFront distribution is not necessary.

The option that says: Create a new Application Load Balancer (ALB) and set up AWS WAF in the load balancer. Place the API Gateway behind the ALB and configure a web access control list (web ACL) in front of the ALB to block requests that contain malicious SQL code. Use AWS Firewall Manager to track changes to your web access control lists (web ACLs) such as the creation and deletion of rules including the updates to the WAF rule configurations is incorrect. Launching a new Application Load Balancer entails additional cost and is not cost-effective. In addition, AWS Firewall manager is primarily used to manage your Firewall across multiple AWS accounts under your AWS Organizations. Using AWS Config is much more suitable for tracking changes to WAF web access control lists.

 

References:

https://aws.amazon.com/waf/

https://docs.aws.amazon.com/waf/latest/developerguide/what-is-aws-waf.html

 

Check out this AWS WAF Cheat Sheet:

https://tutorialsdojo.com/aws-waf/


63. Question
Category: CSAP – Architecture Design and Implementation Built for the Cloud
An IT consultancy company has multiple offices located in San Francisco, Frankfurt, Tokyo, and Manila. The company is using AWS Organizations to easily manage its several AWS accounts which are being used by its regional offices and subsidiaries. A new AWS account was recently added to a specific organizational unit (OU) which is responsible for the overall systems administration. The solutions architect noticed that the account is using a root-created Amazon ECS Cluster with an attached service-linked role. For regulatory purposes, the solutions architect created a custom SCP that would deny the new account from performing certain actions in relation to using ECS. However, after applying the policy, the new account could still perform the actions that it was supposed to be restricted from doing.

Which of the following is the most likely reason for this problem?

The default SCP grants all permissions attached to every root, OU, and account. To apply stricter permissions, this policy is required to be modified.
SCPs do not affect any service-linked role. Service-linked roles enable other AWS services to integrate with AWS Organizations and can't be restricted by SCPs.
The ECS service is being run outside the jurisdiction of the organization. SCPs affect only the principals that are managed by accounts that are part of the organization.
There is an SCP attached to a higher-level OU that permits the actions of the service-linked role. This permission would therefore be inherited by the current OU, and override the SCP placed by the administrator.
Incorrect
Users and roles must still be granted permissions using IAM permission policies attached to them or to groups. The SCPs filter the permissions granted by such policies, and the user can’t perform any actions that the applicable SCPs don’t allow. Actions allowed by the SCPs can be used if they are granted to the user or role by one or more IAM permission policies.



When you attach SCPs to the root, OUs, or directly to accounts, all policies that affect a given account are evaluated together using the same rules that govern IAM permission policies:

    – Any action that has an explicit Deny in an SCP can’t be delegated to users or roles in the affected accounts. An explicit Deny statement overrides any Allow that other SCPs might grant.

    – Any action that has an explicit Allow in an SCP (such as the default “*” SCP or by any other SCP that calls out a specific service or action) can be delegated to users and roles in the affected accounts.

    – Any action that isn’t explicitly allowed by an SCP is implicitly denied and can’t be delegated to users or roles in the affected accounts.

By default, an SCP named FullAWSAccess is attached to every root, OU, and account. This default SCP allows all actions and all services. So in a new organization, until you start creating or manipulating the SCPs, all of your existing IAM permissions continue to operate as they did. As soon as you apply a new or modified SCP to a root or OU that contains an account, the permissions that your users have in that account become filtered by the SCP. Permissions that used to work might now be denied if they’re not allowed by the SCP at every level of the hierarchy down to the specified account.

As stated in the documentation of AWS Organizations, SCPs DO NOT affect any service-linked role. Service-linked roles enable other AWS services to integrate with AWS Organizations and can’t be restricted by SCPs.



The option that says: The default SCP grants all permissions attached to every root, OU, and account. To apply stricter permissions, this policy is required to be modified is incorrect. The scenario already implied that the administrator created a Deny policy. By default, an SCP named FullAWSAccess is attached to every root, OU, and account. This default SCP allows all actions and all services. However, you specify a Deny policy if you want to create a blacklist that blocks all access to the specified services and actions. The explicit Deny on specific actions in the blacklist policy overrides the Allow in any other policy, such as the one in the default SCP.

The option that says: There is an SCP attached to a higher-level OU that permits the actions of the service-linked role. This permission would therefore be inherited by the current OU, and override the SCP placed by the administrator is incorrect because even if a higher-level OU has an SCP attached with an Allow policy for the service, the current set up should still have restricted access to the service. Creating and attaching a new Deny SCP to the new account’s OU will not be affected by the pre-existing Allow policy in the same OU.

The option that says: The ECS service is being run outside the jurisdiction of the organization. SCPs affect only the principals that are managed by accounts that are part of the organization is incorrect because the service-linked role must have been created within the organization, most notably by the root account of the organization. It also does not make sense if we make the assumption that the service is indeed outside of the organization’s jurisdiction because the Principal element of a policy specifies which entity will have limited permissions. But the scenario tells us that it should be the new account that is denied certain actions, not the service itself.

 

References:

https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scp.html

https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_about-scps.html

 

Service Control Policies (SCP) vs IAM Policies:

https://tutorialsdojo.com/service-control-policies-scp-vs-iam-policies/

 

Comparison of AWS Services Cheat Sheets:

https://tutorialsdojo.com/comparison-of-aws-services/


64. Question
Category: CSAP – Security, Compliance, and Governance
A multinational media streaming company delivers licensed movies, television shows, and exclusive documentaries to subscribers worldwide. The platform uses Amazon S3 to store video content and requires low-latency delivery to its global audience. Due to international licensing agreements, the company must prevent viewers in specific countries from accessing its streaming content.

The company maintains a list of restricted countries based on its licensing agreements and regulatory requirements. The solutions architect must implement country-level access restrictions while maintaining fast content delivery for subscribers in authorized locations.

Which solution will meet these requirements with the LEAST operational overhead?

Deploy the streaming application using AWS Elastic Beanstalk. Configure network access control lists (NACLs) to deny inbound traffic from IP address ranges associated with restricted countries.
Configure Amazon Route 53 with a geolocation routing policy. Create DNS records for authorized countries and omit records for restricted countries to prevent access to the streaming content.
Create an Amazon CloudFront distribution with S3 as the origin. Enable CloudFront geographic restrictions and configure a block list containing all countries where content distribution is prohibited.
Configure Amazon Route 53 with a geoproximity routing policy. Adjust the routing bias to direct requests from restricted countries away from the streaming infrastructure.
Incorrect
You can use geo restriction – also known as geoblocking – to prevent users in specific geographic locations from accessing content that you’re distributing through a CloudFront web distribution. To use geo restriction, you have two options:

Use the CloudFront geo restriction feature. Use this option to restrict access to all of the files that are associated with a distribution and to restrict access at the country level.
Use a third-party geolocation service. Use this option to restrict access to a subset of the files that are associated with a distribution or to restrict access at a finer granularity than the country level.
When a user requests your content, CloudFront typically serves the requested content regardless of where the user is located. If you need to prevent users in specific countries from accessing your content, you can use the CloudFront geo restriction feature to do one of the following:

-Allow your users to access your content only if they’re in one of the countries on a whitelist of approved countries.

-Prevent your users from accessing your content if they’re in one of the countries on a blacklist of banned countries.

For example, if a request comes from a country where, for copyright reasons, you are not authorized to distribute your content, you can use CloudFront geo restriction to block the request.

Amazon Cloudfront Distribution Geographic Restrictions

Hence, the correct answer is: Create an Amazon CloudFront distribution with S3 as the origin. Enable CloudFront geographic restrictions and configure a block list containing all countries where content distribution is prohibited.

The option that says: Deploy the streaming application using AWS Elastic Beanstalk. Configure network access control lists (NACLs) to deny inbound traffic from IP address ranges associated with restricted countries is incorrect because NACLs primarily control subnet-level network traffic using IP addresses and cannot directly enforce country-based access restrictions. This approach would require manually maintaining potentially extensive IP address lists and does not inherently provide global edge caching for streaming content.

The option that says: Configure Amazon Route 53 with a geolocation routing policy. Create DNS records for authorized countries and omit records for restricted countries to prevent access to the streaming content is incorrect because Route 53 geolocation routing is designed to direct DNS queries based on geographic location. Although it can support geographic content-distribution decisions, it does not directly enforce access restrictions on individual CloudFront content requests. Omitting DNS records is simply insufficient to guarantee that restricted viewers cannot access content through previously resolved or directly accessible endpoints.

The option that says: Configure Amazon Route 53 with a geoproximity routing policy. Adjust the routing bias to direct requests from restricted countries away from the streaming infrastructure is incorrect because geoproximity routing is primarily designed to route traffic based on the geographic locations of resources and an optional routing bias. Adjusting the bias changes which resources receive traffic rather than explicitly blocking requests from particular countries. Therefore, it cannot satisfy the company’s country-level content restriction requirement.

 

References:

https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/georestrictions.html

https://repost.aws/knowledge-center/cloudfront-geo-restriction

 

Check out this Amazon CloudFront Cheat Sheet:

https://tutorialsdojo.com/amazon-cloudfront/

 

Latency Routing vs Geoproximity Routing vs Geolocation Routing:

https://tutorialsdojo.com/latency-routing-vs-geoproximity-routing-vs-geolocation-routing/

 

Comparison of AWS Services Cheat Sheets:

https://tutorialsdojo.com/comparison-of-aws-services-for-udemy-students/


65. Question
Category: CSAP – Cost-Optimized Architecture Design
A company wants to host its internal web application in AWS. The front-end uses Docker containers, and it connects to a MySQL instance as the backend database. The company plans to use AWS-managed container services to reduce the overhead of managing the servers. The application should allow employees to access company documents, which are accessed frequently for the first 3 months and then rarely after that. As part of the company policy, these documents must be retained for at least five years. Because this is an internal web application, the company wants to have the lowest possible cost.

Which of the following implementations is the most cost-effective solution?

Deploy the Docker containers using Amazon Elastic Container Service (Amazon ECS) with Amazon EC2 Spot Instances. Use Amazon Aurora Serverless v2 for the MySQL backend. Create an encrypted Amazon EBS volume on the EC2 hosts that is shared with the containers to store the company documents. Set up a cron job that will delete the files after five years.
Deploy the Docker containers using Amazon Elastic Container Service (Amazon ECS) with Amazon EC2 Spot Instances. Ensure that Spot Instance draining is enabled on the ECS agent config. Use Reserved instance for the Amazon RDS database and its read replicas. Create an encrypted Amazon S3 bucket to store the company documents. Create a bucket lifecycle policy that will move the documents to S3 Glacier after three months and will delete objects older than five years.
Deploy the Docker containers using Amazon Elastic Container Service (Amazon ECS) with Amazon EC2 On-Demand instances. Use On-Demand instances as well for the Amazon RDS database and its read replicas. Create an Amazon EFS volume that is mounted on the EC2 instances to store the company documents. Create a cron job that will copy the documents to Amazon S3 Glacier after three months and then create a bucket lifecycle policy that will delete objects older than five years.
Deploy the Docker containers using Amazon Elastic Kubernetes Service (Amazon EKS) with auto-scaling enabled. Use Amazon EC2 Spot instances for the EKS cluster to further reduce costs. Use On-Demand instances for the Amazon RDS database and its read replicas. Create an encrypted Amazon S3 bucket to store the company documents. Create a bucket lifecycle policy that will move the documents to S3 Glacier after three months and will delete objects older than five years.
Incorrect
A Spot Instance is an unused Amazon EC2 instance that is available for less than the On-Demand price. Because Spot Instances enable you to request unused EC2 instances at steep discounts, you can lower your Amazon EC2 costs significantly. The hourly price for a Spot Instance is called a Spot price. The Spot price of each instance type in each Availability Zone is set by Amazon EC2, and adjusted gradually based on the long-term supply of and demand for Spot Instances. You can register Spot Instances to your Amazon ECS clusters. Amazon EC2 terminates, stops, or hibernates your Spot Instance when the Spot price exceeds the maximum price for your request or capacity is no longer available. Amazon EC2 provides a Spot Instance interruption notice, which gives the instance a two-minute warning before it is interrupted. If Amazon ECS Spot Instance draining is enabled on the instance, ECS receives the Spot Instance interruption notice and places the instance in DRAINING status.

Amazon ECS - Spot Provisioning model

When a container instance is set to DRAINING, Amazon ECS prevents new tasks from being scheduled for placement on the container instance. Service tasks on the draining container instance that are in the PENDING state are stopped immediately. If there are container instances in the cluster that are available, replacement service tasks are started on them. Spot Instance draining is disabled by default and must be manually enabled by adding the line ECS_ENABLE_SPOT_INSTANCE_DRAINING=true on your /etc/ecs/ecs.config file.

S3 Lifecycle helps you store objects cost-effectively throughout their lifecycle by transitioning them to lower-cost storage classes or deleting expired objects on your behalf. To manage the lifecycle of your objects, create an S3 Lifecycle configuration for your bucket. An S3 Lifecycle configuration is a set of rules that define actions that Amazon S3 applies to a group of objects. There are two types of actions:

– Transition – These actions define when objects transition to another storage class. For example, you might transition objects to the S3 Standard-IA storage class 30 days after creating them, or archive objects to the S3 Glacier Flexible Retrieval storage class one year after creating them.

– Expiration actions – These actions define when objects expire. Amazon S3 deletes expired objects on your behalf. For example, you might expire objects after being stored for a regulatory compliance period.

Therefore, the correct answer is: Deploy the Docker containers using Amazon Elastic Container Service (Amazon ECS) with Amazon EC2 Spot Instances. Ensure that Spot Instance draining is enabled on the ECS agent config. Use Reserved instance for the Amazon RDS database and its read replicas. Create an encrypted Amazon S3 bucket to store the company documents. Create a bucket lifecycle policy that will move the documents to S3 Glacier after three months and will delete objects older than five years. This solution combines cost-effective compute (Spot Instances), predictable database pricing (RDS Reserved Instances), and optimal storage lifecycle management (S3 + Glacier + lifecycle policy). This setup minimizes operational overhead while meeting retention and access requirements.

The option that says: Deploy the Docker containers using Amazon Elastic Container Service (Amazon ECS) with Amazon EC2 Spot Instances. Use Amazon Aurora Serverless v2 for the MySQL backend. Create an encrypted Amazon EBS volume on the EC2 hosts that is shared with the containers to store the company documents. Set up a cron job that will delete the files after five years is incorrect. Storing company documents on the EC2 instances will require more disk space on instances, which is unnecessary and expensive. Aurora Serverless v2 may be more expensive than RDS Reserved for predictable workloads. Also, using cron jobs for retention pimarily lacks the automation and durability of S3 lifecycle policies.

The option that says: Deploy the Docker containers using Amazon Elastic Container Service (Amazon ECS) with Amazon EC2 On-Demand instances. Use On-Demand instances as well for the Amazon RDS database and its read replicas. Create an Amazon EFS volume that is mounted on the EC2 instances to store the company documents. Create a cron job that will copy the documents to Amazon S3 Glacier after three months and then create a bucket lifecycle policy that will delete objects older than five years is incorrect. This is possible, however, using EFS volumes is typically more expensive than just storing the files on Amazon S3 in the first place.

The option that says: Deploy the Docker containers using Amazon Elastic Kubernetes Service (Amazon EKS) with auto-scaling enabled. Use Amazon EC2 Spot instances for the EKS cluster to further reduce costs. Use On-Demand instances for the Amazon RDS database and its read replicas. Create an encrypted Amazon S3 bucket to store the company documents. Create a bucket lifecycle policy that will move the documents to S3 Glacier after three months and will delete objects older than five years is incorrect. This option is also possible, however, using on-demand instances for continuously running RDS instances is expensive. You can save costs by using Reserved instances for Amazon RDS.

 

References:

https://docs.aws.amazon.com/AmazonECS/latest/developerguide/container-instance-spot.html

https://aws.amazon.com/ec2/spot/containers-for-less/get-started/

https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lifecycle-mgmt.html

 

Check out this Amazon ECS Cheat Sheet:

https://tutorialsdojo.com/amazon-elastic-container-service-amazon-ecs/


66. Question
Category: CSAP – Resilience, Migration, and Business Continuity
A company has a fitness tracking app that accompanies its smartwatch. The primary customers are North American and Asian users. The application is read-heavy as it pings the servers at regular intervals for user-authorization. The company wants the infrastructure to have the following capabilities:

– The application must be fault-tolerant to problems in any Region.

– The database writes must be highly-available in a single Region.

– The application tier must be able to read the database on multiple Regions.

– The application tier must be resilient in each Region.

– Relational database semantics must be reflected in the application.

Which of the following options must the Solutions Architect implement to meet the company requirements? (Select TWO.)

Create a geoproximity routing policy on Amazon Route 53 to control traffic and direct users to their closest regional endpoint. Combine this with a multivalue answer routing policy with health checks to direct users to a healthy region at any given time.
Deploy the application tier on an Auto Scaling group of EC2 instances for each Region. Create an RDS for MySQL database on each region. Configure the application to perform read/write operations on the local RDS. Enable cross-Region replication for the database servers. Create snapshots of the application and database servers regularly. Store the snapshots in Amazon S3 buckets in both regions.
Deploy the application tier on an Auto Scaling group of EC2 instances for each Region in an active-active configuration. Create a cluster of Amazon Aurora global database in both Regions. Configure the application to use the in-Region Aurora database endpoint for the read/write operations. Create snapshots of the application servers regularly. Store the snapshots in Amazon S3 buckets in both regions.
Deploy the application tier on an Auto Scaling group of EC2 instances for each Region. Create an RDS for MySQL database on each region. Configure the application to perform read/write operations on the local RDS. Enable Multi-AZ failover support for the EC2 Auto Scaling group and the RDS database. Enable cross-Region replication for the database servers.
Create a geolocation routing policy on Amazon Route 53 to point the global users to their designated regions. Combine this with a failover answer routing policy with health checks to direct users to a healthy region at any given time.
Incorrect
Amazon Aurora Global Database is designed for globally distributed applications, allowing a single Amazon Aurora database to span multiple AWS regions. It replicates your data with no impact on database performance, enables fast local reads with low latency in each region, and provides disaster recovery from region-wide outages.

By using an Amazon Aurora global database, you can have a single Aurora database that spans multiple AWS Regions to support your globally distributed applications.

An Aurora global database consists of one primary AWS Region where your data is mastered, and up to five read-only secondary AWS Regions. You issue write operations directly to the primary DB cluster in the primary AWS Region. Aurora replicates data to the secondary AWS Regions using dedicated infrastructure, with latency typically under a second.

You can also change the configuration of your Aurora global database while it’s running to support various use cases. For example, you might want the read/write capabilities to move from one Region to another, say, in different time zones, to ‘follow the sun.’ Or, you might need to respond to an outage in one Region. With Aurora global database, you can promote one of the secondary Regions to the primary role to take full read/write workloads in under a minute.



On Amazon Route 53, after you create a hosted zone for your domain, such as tutorialsdojo.com, you can create records to tell the Domain Name System (DNS) how you want traffic to be routed for that domain. You can create a record that points to the DNS name of your Application Load Balancer on AWS.

When you create a record, you choose a routing policy, which determines how Amazon Route 53 responds to queries:

Simple routing policy – Use for a single resource that performs a given function for your domain, for example, a web server that serves content for the example.com website.

Failover routing policy – Use when you want to configure active-passive failover.

Geolocation routing policy – Use when you want to route traffic based on the location of your users.

Geoproximity routing policy – Use when you want to route traffic based on the location of your resources and, optionally, shift traffic from resources in one location to resources in another.

Latency routing policy – Use when you have resources in multiple AWS Regions and you want to route traffic to the region that provides the best latency.

Multivalue answer routing policy – Use when you want Route 53 to respond to DNS queries with up to eight healthy records selected at random.

Weighted routing policy – Use to route traffic to multiple resources in proportions that you specify.

You can use Route 53 health checks to configure active-active and active-passive failover configurations. You configure active-active failover using any routing policy (or combination of routing policies) other than failover, and you configure active-passive failover using the failover routing policy.

The option that says: Create a geolocation routing policy on Amazon Route 53 to point the global users to their designated regions. Combine this with a failover answer routing policy with health checks to direct users to a healthy region at any given time is correct. You can use geolocation routing policy to direct the North American users to your servers on the North America region and configure failover routing to the Asia region in case the North America region fails. You can configure the same for the Asian users pointed to the Asia region servers and have the North America region as its backup.

The option that says: Deploy the application tier on an Auto Scaling group of EC2 instances for each Region in an active-active configuration. Create a cluster of Amazon Aurora global database in both Regions. Configure the application to use the in-Region Aurora database endpoint for the read/write operations. Create snapshots of the application servers regularly. Store the snapshots in Amazon S3 buckets in both regions is correct. The Amazon Aurora global database solves the problem on read/write as well as syncing the data across all the regions. With both regions in an active-active configuration, each region can accept the traffic from users around the world.

The option that says: Create a geoproximity routing policy on Amazon Route 53 to control traffic and direct users to their closest regional endpoint. Combine this with a multivalue answer routing policy with health checks to direct users to a healthy region at any given time is incorrect. Geoproximity routing policy is good to control the user traffic to specific regions. However, a multivalue answer routing policy may cause the users to be randomly sent to other healthy regions that may be far away from the user’s location.

The option that says: Deploy the application tier on an Auto Scaling group of EC2 instances for each Region. Create an RDS for MySQL database on each region. Configure the application to perform read/write operations on the local RDS. Enable cross-Region replication for the database servers. Create snapshots of the application and database servers regularly. Store the snapshots in Amazon S3 buckets in both regions is incorrect. You can’t sync two MySQL master databases that both accept writes on their respective regions.

The option that says: Deploy the application tier on an Auto Scaling group of EC2 instances for each Region. Create an RDS for MySQL database on each region. Configure the application to perform read/write operations on the local RDS. Enable Multi-AZ failover support for the EC2 Auto Scaling group and the RDS database. Enable cross-Region replication for the database servers is incorrect. You can’t sync two MySQL master databases that both accept writes on their respective regions. Enabling Multi-AZ on the RDS MySQL server does not protect you from AWS Regional failures.

 

References:

https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/routing-policy.html

https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-global-database.html#aurora-global-database-overview

https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Aurora.Overview.html

https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-global-database-connecting.html

 

Check out these Amazon Aurora and Route 53 Cheat Sheets:

https://tutorialsdojo.com/amazon-aurora/

https://tutorialsdojo.com/amazon-route-53/


67. Question
Category: CSAP – Security, Compliance, and Governance
A company has created multiple accounts in AWS to support the rapid growth of its cloud services. To monitor administrative actions, the security team configures AWS CloudTrail to send all audit events to a centralized Amazon CloudWatch log group. The multiple accounts are used to separate its various departments such as finance, human resources, engineering, and many others. Each account is managed by a Systems Administrator who has root access for that specific account only. There is a requirement to centrally manage policies across multiple AWS accounts by allowing or denying particular AWS services for individual accounts, or for groups of accounts.

Which is the most suitable solution that should be implemented with the LEAST amount of complexity?

Connect all departments by setting up cross-account access to each of the AWS accounts of the company. Create and attach IAM policies to your resources based on their respective departments to control access.
Use AWS Organizations and Service Control Policies to control the list of AWS services that can be used by each member account.
Set up AWS Organizations and Organizational Units (OU) to connect all AWS accounts of each department. Create a custom IAM Policy to allow or deny the use of certain AWS services for each account.
Provide access to externally authenticated users via Identity Federation. Set up an IAM role to specify permissions for users from each department whose identity is federated from your organization or a third-party identity provider.
Incorrect
AWS Organizations offers policy-based management for multiple AWS accounts. With Organizations, you can create groups of accounts, automate account creation, and apply and manage policies for those groups. Organizations enables you to centrally manage policies across multiple accounts, without requiring custom scripts and manual processes. It allows you to create Service Control Policies (SCPs) that centrally control AWS service use across multiple AWS accounts.

Remember that AWS Organizations does not replace associating IAM policies with users, groups, and roles within an AWS account. Hence, you still need to set up appropriate IAM policies for your root and member accounts.

Hierarchy of AWS Organizations

IAM policies let you allow or deny access to AWS services (such as Amazon S3), individual AWS resources (such as a specific S3 bucket), or individual API actions (such as s3:CreateBucket). An IAM policy can be applied only to IAM users, groups, or roles, and it can never restrict the root identity of the AWS account.

By contrast, AWS Organizations lets you use service control policies (SCPs) to allow or deny access to particular AWS services for individual AWS accounts, or for groups of accounts within an organizational unit (OU). The specified actions from an attached SCP affect all IAM users, groups, and roles for an account, including the root account identity.

When you apply an SCP to an OU or an individual AWS account, you choose to either enable (whitelist), or disable (blacklist) the specified AWS service. Access to any service that isn’t explicitly allowed by the SCPs associated with an account, its parent OUs, or the master account is denied to the AWS accounts or OUs associated with the SCP. When an SCP is applied to an OU, it is inherited by all of the AWS accounts in that OU.

Hence, the correct answer is: Use AWS Organizations and Service Control Policies to control the list of AWS services that can be used by each member account.

The option that says: Setting up AWS Organizations and Organizational Units (OU) to connect all AWS accounts of each department and creating a custom IAM Policy to allow or deny the use of certain AWS services for each account is incorrect. Although it is correct to use AWS Organizations, this option is incorrect regarding IAM Policy. It is the Service Control Policy (SCP) that enables you to allow or deny the use of certain AWS services for each account, not the IAM Policy.

The option that says: Connecting all departments by setting up cross-account access to each of the AWS accounts of the company, then creating and attaching IAM policies to your resources based on their respective departments to control access is incorrect. Although you can set up cross-account access to each department, this entails a lot of configuration compared with using AWS Organizations and Service Control Policies (SCPs). Cross-account access would be a more suitable choice if you only have two accounts to manage, but not for multiple accounts.

The option that says: Providing access to externally authenticated users via Identity Federation and setting up an IAM role to specify permissions for users from each department whose identity is federated from your organization or a third-party identity provider is incorrect. This option is primarily focused on the Identity Federation authentication setup for your AWS accounts, but not on IAM policy management for multiple AWS accounts. A combination of AWS Organizations and Service Control Policies (SCPs) is a better choice compared to this option.

 

References:

https://aws.amazon.com/organizations/

https://aws.amazon.com/premiumsupport/knowledge-center/iam-policy-service-control-policy/

https://docs.aws.amazon.com/organizations/latest/userguide/orgs_introduction.html

 

Check out this AWS Organizations Cheat Sheet:

https://tutorialsdojo.com/aws-organizations/


68. Question
Category: CSAP – Architecture Design and Implementation Built for the Cloud
A company has a hybrid setup for its mobile application. The on-premises data center hosts a 3TB MySQL database server that handles the write-intensive requests from the application. The on-premises network is connected to the AWS VPC with a VPN. On AWS, the serverless application runs on AWS Lambda and Amazon API Gateway, with an Amazon DynamoDB table used to save user preferences. The application scales well as more users use the mobile app. User traffic is unpredictable, but it averages about a 20% increase each month. A few months into operation, the company noticed an exponential increase in Lambda costs. The Solutions Architect noticed that the Lambda execution time averages 4.5 minutes, and most of that is wait time due to latency when calling the on-premises MySQL data server.

Which of the following solutions should the Solutions Architect implement to reduce the overall cost?


1. Migrate the on-premises MySQL database server to Amazon RDS for MySQL. Enable Multi-AZ to ensure high availability.
2. Configure API caching on API Gateway to reduce the overall number of invocations to the Lambda functions.
3. Gradually lower the timeout and memory properties of the Lambda functions without increasing the execution time.
4. Configure AWS Application Auto Scaling on DynamoDB to automatically adjust the capacity based on user traffic.

1. Migrate the on-premises MySQL database server to Amazon RDS for MySQL. Enable Multi-AZ to ensure high availability.
2. Create an Amazon CloudFront distribution with the API Gateway as the origin to cache the API responses and reduce the Lambda invocations.
3. Gradually lower the timeout and memory properties of the Lambda functions without increasing the execution time.
4. Configure AWS Application Auto Scaling on DynamoDB to automatically adjust the capacity with user traffic and enable DynamoDB Accelerator to cache frequently accessed records.


1. Provision an AWS Direct Connect connection from the on-premises data center to Amazon VPC instead of a VPN to significantly reduce the network latency to the MySQL server.
2. Create an Amazon CloudFront distribution with the API Gateway as the origin to cache the API responses and reduce the Lambda invocations.
3. Convert the Lambda functions to run on Amazon EC2 Reserved Instances. Use Auto Scaling during peak times with a combination of Spot instances to further reduce costs.
4. Configure AWS Application Auto Scaling on DynamoDB to automatically adjust the capacity with user traffic.


1. Provision an AWS Direct Connect connection from the on-premises data center to Amazon VPC instead of a VPN to significantly reduce the network latency to the MySQL server.
2. Configure caching on the mobile application to reduce the overall Lambda function calls.
3. Gradually lower the timeout and memory properties of the Lambda functions without increasing the execution time.
4. Add an Amazon ElastiCache cluster in front of DynamoDB to cache the frequently accessed records.
Incorrect
Amazon API Gateway is an AWS service for creating, publishing, maintaining, monitoring, and securing REST, HTTP, and WebSocket APIs at any scale. API developers can create APIs that access AWS or other web services, as well as data stored in the AWS Cloud. As an API Gateway API developer, you can create APIs for use in your own client applications.

You can enable API caching in Amazon API Gateway to cache your endpoint’s responses. With caching, you can reduce the number of calls made to your endpoint and also improve the latency of requests to your API.

When you enable caching for a stage, API Gateway caches responses from your endpoint for a specified time-to-live (TTL) period, in seconds. API Gateway then responds to the request by looking up the endpoint response from the cache instead of making a request to your endpoint. The default TTL value for API caching is 300 seconds. The maximum TTL value is 3600 seconds. TTL=0 means caching is disabled.

With AWS Lambda, you pay only for what you use. You are charged based on the number of requests for your functions and the duration, the time it takes for your code to execute. Lambda counts a request each time it starts executing in response to an event notification or invoke call, including test invokes from the console.

Duration is calculated from the time your code begins executing until it returns or otherwise terminates, rounded up to the nearest 1 ms*. The price depends on the amount of memory you allocate to your function.

Auto Scaling for DynamoDB helps automate capacity management for your tables and global secondary indexes. You simply specify the desired target utilization and provide upper and lower bounds for read and write capacity. DynamoDB will then monitor throughput consumption using Amazon CloudWatch alarms and will adjust provisioned capacity up or down as needed.

Amazon DynamoDB auto scaling uses the AWS Application Auto Scaling service to dynamically adjust provisioned throughput capacity on your behalf, in response to actual traffic patterns. This enables a table or a global secondary index to increase its provisioned read and write capacity to handle sudden increases in traffic, without throttling. When the workload decreases, Application Auto Scaling decreases the throughput so that you don’t pay for unused provisioned capacity.

Visual workflow for the correct answer

Migrating the on-premises MySQL server to Amazon RDS provides the best latency for the Lambda functions, which will significantly reduce the cost for execution time. API Gateway can cache the API request to reduce Lambda invocations, which can reduce the cost further. Auto Scaling for DynamoDB also reduces the cost by provisioning capacity depending on the current user traffic.

Hence, the correct answer is:

– Migrate the on-premises MySQL database server to Amazon RDS for MySQL. Enable Multi-AZ to ensure high availability.

– Configure API caching on API Gateway to reduce the overall number of invocations to the Lambda functions.

– Gradually lower the timeout and memory properties of the Lambda functions without increasing the execution time.

– Configure AWS Application Auto Scaling on DynamoDB to automatically adjust the capacity based on user traffic.

The following option is incorrect:

– Provision an AWS Direct Connect connection from the on-premises data center to Amazon VPC instead of a VPN to significantly reduce the network latency to the MySQL server.

– Configure caching on the mobile application to reduce the overall Lambda function calls.

– Gradually lower the timeout and memory properties of the Lambda functions without increasing the execution time.

– Add an Amazon ElastiCache cluster in front of DynamoDB to cache the frequently accessed records.

Although the Direct Connect connection can reduce the network latency compared to a VPN connection, provisioning a Direct Connection just for a single application is not economical. Having the MySQL server hosted in AWS offers even better network latency. Provisioning an Elasticache cluster also increases the cost. Caching the API requests should be done on the API Gateway, not on the mobile app itself.

The following option is incorrect:

– Provision an AWS Direct Connect connection from the on-premises data center to Amazon VPC instead of a VPN to significantly reduce the network latency to the MySQL server.

– Create an Amazon CloudFront distribution with the API Gateway as the origin to cache the API responses and reduce the Lambda invocations. 

– Convert the Lambda functions to run on Amazon EC2 Reserved Instances. Use Auto Scaling during peak times with a combination of Spot instances to further reduce costs.

– Configure AWS Application Auto Scaling on DynamoDB to automatically adjust the capacity with user traffic.

Provisioning a Direct Connection just for the application is not economical even if it offers better latency than a VPN connection. Caching the API requests should be done on the API Gateway, and not on CloudFront. EC2 Reserve instances could be more expensive than Lambda functions when application traffic is low.

The following option is incorrect:

– Migrate the on-premises MySQL database server to Amazon RDS for MySQL. Enable Multi-AZ to ensure high availability.

– Create an Amazon CloudFront distribution with the API Gateway as the origin to cache the API responses and reduce the Lambda invocations.

– Gradually lower the timeout and memory properties of the Lambda functions without increasing the execution time.

– Configure AWS Application Auto Scaling on DynamoDB to automatically adjust the capacity with user traffic and enable DynamoDB Accelerator to cache frequently accessed records.

Caching the API requests should be done on the API Gateway, and not on CloudFront. DynamoDB Accelerator is typically used for caching requests if you need response times in microseconds. This is very expensive.

 

References:

https://docs.aws.amazon.com/apigateway/latest/developerguide/api-gateway-caching.html

https://aws.amazon.com/api-gateway/faqs/

https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/AutoScaling.html

https://aws.amazon.com/lambda/pricing/

 

Check out these Amazon API Gateway, Amazon DynamoDB, and AWS Lambda Cheat Sheets:

https://tutorialsdojo.com/amazon-api-gateway/

https://tutorialsdojo.com/amazon-dynamodb/

https://tutorialsdojo.com/aws-lambda/

 


69. Question
Category: CSAP – Security, Compliance, and Governance
A company operates several clusters of Amazon EC2 instances across multiple subnets in an Amazon VPC. The security team recently detected unusual API activity and repeated port-scanning attempts originating from a specific external IP address. The affected EC2 instances are exposed through Elastic IP addresses, and the company needs to immediately block the suspicious source without disrupting legitimate traffic.

Following the incident, the company also wants to strengthen its defenses against network-layer and transport-layer Distributed Denial of Service (DDoS) attacks. The security team requires advanced DDoS detection, attack visibility, and additional protection for its public-facing EC2 resources.

Which solution will meet these requirements MOST effectively?

Configure Amazon Route 53 to block DNS requests originating from the offending IP address. Enable Amazon Macie to identify suspicious network activity and protect the EC2 instances against DDoS attacks.
Configure a network access control list (NACL) with an explicit inbound deny rule for the offending IP address. Enable AWS Shield Advanced and protect the Elastic IP addresses associated with the EC2 instances.
Configure host-based firewall rules on the EC2 instances to block the offending IP address. Enable Amazon GuardDuty to detect reconnaissance activity and AWS Systems Manager Patch Manager to protect against DDoS attacks.
Configure security groups with explicit inbound deny rules for the offending IP address. Enable AWS WAF and AWS Config to protect the EC2 instances against network-layer and transport-layer DDoS attacks.
Incorrect
Amazon VPC network access control lists (NACLs) provide an additional layer of security by controlling inbound and outbound traffic at the subnet level. Unlike security groups, NACLs support both Allow and Deny rules, enabling administrators to explicitly block traffic from specific IP addresses or CIDR ranges. NACL rules are evaluated in ascending numerical order, and the first matching rule determines whether traffic is allowed or denied.

AWS Shield is a managed service that protects AWS resources against Distributed Denial of Service (DDoS) attacks. AWS Shield Standard is automatically available to AWS customers at no additional charge and provides protection against common network-layer (Layer 3) and transport-layer (Layer 4) DDoS attacks. AWS Shield Advanced offers additional protection capabilities, including enhanced detection, attack visibility, and access to specialized DDoS response assistance.

For Amazon EC2 instances, AWS Shield Advanced can protect resources associated with registered Elastic IP addresses. Shield Advanced identifies the resources associated with the protected Elastic IP addresses and applies appropriate DDoS detection and mitigation mechanisms. This allows companies to strengthen protection for public-facing EC2 workloads without relying solely on subnet-level filtering.

Network ACL and AWS Shield Advanced

In this scenario, the security team has identified a specific external IP address responsible for repeated port-scanning attempts. Configuring an inbound NACL Deny rule with the offending IP address as the source allows the company to block traffic at the subnet boundary. The rule must have a lower number than any matching Allow rule to ensure that the malicious traffic is denied.

To strengthen protection against DDoS attacks, the company can enable AWS Shield Advanced and register the Elastic IP addresses associated with its public-facing EC2 instances. This provides enhanced network-layer and transport-layer DDoS protection, along with additional monitoring and response capabilities.

Hence, the correct answer is: Configure a network access control list (NACL) with an explicit inbound deny rule for the offending IP address. Enable AWS Shield Advanced and protect the Elastic IP addresses associated with the EC2 instances.

The option that says: Configure Amazon Route 53 to block DNS requests originating from the offending IP address. Enable Amazon Macie to identify suspicious network activity and protect the EC2 instances against DDoS attacks is incorrect because Route 53 primarily provides DNS routing capabilities rather than IP-based traffic filtering for EC2 instances. Amazon Macie is designed to discover and classify sensitive data stored in Amazon S3, not detect or mitigate DDoS attacks. Therefore, this combination cannot satisfy the network security requirements.

The option that says: Configure host-based firewall rules on the EC2 instances to block the offending IP address. Enable Amazon GuardDuty to detect reconnaissance activity and AWS Systems Manager Patch Manager to protect against DDoS attacks is incorrect because although GuardDuty can identify suspicious reconnaissance activities such as port scanning, it does not directly block malicious traffic. Patch Manager primarily automates operating system and application patching rather than mitigating DDoS attacks. Host-based firewall rules can block specific IP addresses, but this approach requires additional instance-level administration and does not provide comprehensive DDoS protection.

The option that says: Configure security groups with explicit inbound deny rules for the offending IP address. Enable AWS WAF and AWS Config to protect the EC2 instances against network-layer and transport-layer DDoS attacks is incorrect because security groups support only Allow rules and cannot explicitly deny traffic from a specific IP address. AWS WAF primarily protects supported application resources against HTTP and HTTPS threats at Layer 7, while AWS Config evaluates resource configurations and compliance. Neither service replaces AWS Shield’s network-layer and transport-layer DDoS protections.

 

References:

https://docs.aws.amazon.com/vpc/latest/userguide/vpc-network-acls.html

https://docs.aws.amazon.com/vpc/latest/userguide/nacl-rules.html

https://docs.aws.amazon.com/vpc/latest/userguide/vpc-network-acls.html

https://docs.aws.amazon.com/waf/latest/developerguide/ddos-overview.html

 

Check out these Amazon VPC and AWS Shield Cheat Sheets:

https://tutorialsdojo.com/amazon-vpc/

https://tutorialsdojo.com/aws-shield/


70. Question
Category: CSAP – Operational Excellence and Automation
An accounting firm hosts a mix of Windows and Linux Amazon EC2 instances in its AWS account. The solutions architect has been tasked with conducting a monthly performance check on all production instances. There are more than 200 On-Demand EC2 instances running in its production environment, and it is required to ensure that each instance has a logging feature that collects various system details such as memory usage, disk space, and other metrics. The system logs will be analyzed using AWS Analytics tools, and the results will be stored in an Amazon S3 bucket. The team currently uses an AWS Systems Manager Automation runbook for routine instance patching and maintenance.

Which of the following is the most efficient way to collect and analyze logs from the instances with minimal effort?

Set up and install the Systems Manager Agent (SSM Agent) on each On-Demand EC2 instance, which will automatically collect and push data to Amazon CloudWatch Logs. Analyze the log data with CloudWatch Log Analytics.
Set up and install the AWS Inspector Agent on each On-Demand EC2 instance, which will collect and push data to Amazon CloudWatch Logs periodically. Set up a CloudWatch dashboard to properly analyze the log data of all instances.
Set up and configure a unified Amazon CloudWatch Logs agent in each On-Demand EC2 instance that will automatically collect and push data to CloudWatch Logs. Analyze the log data with CloudWatch Log Analytics.
Enable the Traffic Mirroring feature and install AWS CDK on each On-Demand EC2 instance. Create a custom daemon script that would collect and push data to Amazon CloudWatch Logs periodically. Set up CloudWatch detailed monitoring and use CloudWatch Log Analytics to analyze the log data of all instances.
Incorrect
To collect logs from your Amazon EC2 instances and on-premises servers into CloudWatch Logs, AWS offers both a new unified CloudWatch agent and an older CloudWatch Logs agent. It is recommended to use the unified CloudWatch agent, which has the following advantages:

– You can collect both logs and advanced metrics with the installation and configuration of just one agent.

– The unified agent enables the collection of logs from servers running Windows Server.

– If you are using the agent to collect CloudWatch metrics, the unified agent also enables the collection of additional system metrics for in-guest visibility.

– The unified agent provides better performance.

CloudWatch Log Analytics

Log Analytics is a unified console experience in Amazon CloudWatch Logs that brings together log analysis capabilities in one place. You can query and analyze log data with CloudWatch Logs Insights, stream logs in real time with Live Tail, and identify your top contributors with CloudWatch Contributor Insights. Log Analytics is the default experience for analyzing logs in the CloudWatch Logs console.

Log Analytics brings together the following capabilities:

Query and analyze log data – Run queries against your log groups with CloudWatch Logs Insights. You can run multiple queries in different tabs, save and reuse queries with parameters, explore your data with facets, generate queries using natural language, and visualize results.
Stream logs in near real time – Use Live Tail to view a streaming list of log events as they are ingested, and filter or highlight the events that matter to you.
Identify top contributors – Use CloudWatch Contributor Insights to analyze high-cardinality log data and see the contributors that have the greatest impact on your system.
Hence, the correct answer is: Set up and configure a unified Amazon CloudWatch Logs agent in each On-Demand EC2 instance that will automatically collect and push data to CloudWatch Logs. Analyze the log data with CloudWatch Log Analytics.

The option that says: Enable the Traffic Mirroring feature and install AWS CDK on each On-Demand EC2 instance. Create a custom daemon script that would collect and push data to Amazon CloudWatch Logs periodically. Set up CloudWatch detailed monitoring and use CloudWatch Log Analytics to analyze the log data of all instances is incorrect. Although this is a valid solution, this entails a lot of effort to implement, as you have to allocate time to install the AWS CDK on each instance and develop a custom monitoring solution. Traffic Mirroring is an Amazon VPC feature that you can use to copy network traffic from an Elastic Network Interface of Amazon EC2 instances. As per the scenario, you are specifically looking for a solution that can be implemented with minimal effort. In addition, it is unnecessary and not cost-efficient to enable detailed monitoring in CloudWatch in order to meet the requirements, since this can be done using CloudWatch Logs.

The option that says: Set up and install the Systems Manager Agent (SSM Agent) on each On-Demand EC2 instance, which will automatically collect and push data to Amazon CloudWatch Logs. Analyze the log data with CloudWatch Log Analytics is incorrect. Although this is also a valid solution, it is more efficient to use a CloudWatch agent than an SSM agent. Manually connecting to an instance to view log files and troubleshoot an issue with an SSM Agent is time-consuming. Hence, for more efficient instance monitoring, you can typically use the CloudWatch Agent instead to send the log data to Amazon CloudWatch Logs.

The option that says: Set up and install the AWS Inspector Agent on each On-Demand EC2 instance, which will collect and push data to Amazon CloudWatch Logs periodically. Set up a CloudWatch dashboard to properly analyze the log data of all instances is incorrect. AWS Inspector is simply a security assessment service that only helps you check for unintended network accessibility of your EC2 instances and for vulnerabilities on those EC2 instances. Furthermore, setting up an Amazon CloudWatch dashboard is not suitable since it’s primarily used for scenarios where you have to monitor your resources in a single view, even those resources that are spread across different AWS Regions. It is better to use CloudWatch Log Analytics instead since it enables you to interactively search and analyze your log data.

 

References:

https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/WhatIsCloudWatchLogs.html

https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/LogAnalytics.html

https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/AnalyzingLogData.html

 

Check out this Amazon CloudWatch Cheat Sheet:

https://tutorialsdojo.com/amazon-cloudwatch/

 

CloudWatch Agent vs SSM Agent vs Custom Daemon Scripts

https://tutorialsdojo.com/cloudwatch-agent-vs-ssm-agent-vs-custom-daemon-scripts/


71. Question
Category: CSAP – Architecture Design and Implementation Built for the Cloud
A media company uses the AWS Cloud to process and convert its video collection. An Auto Scaling group of Amazon EC2 instances processes the videos and scales based on the number of messages in an Amazon Simple Queue Service (SQS) queue. These SQS messages contain links to the videos, each taking about 20-40 minutes to process.

The management has set a redrive policy on the SQS queue to send failed messages to a dead-letter queue. The visibility timeout has been set to 1 hour, and the maxReceiveCount has been set to 1. When there are messages on the dead-letter queue, an Amazon CloudWatch alarm has been set up to notify the development team.

Within a few days of operation, the dead-letter queue received several videos that failed to process. The developers did not find any operational errors in the application logs and confirmed that no videos exceeded the expected processing time. Upon examining the CloudTrail logs, the team noted that the application was making repeated ReceiveMessage API calls in quick succession for specific videos, indicating retry attempts.

Which of the following options should the solutions architect implement to help solve the above problem?

The videos were not processed because the Amazon EC2 scale-up process takes too long. Set a minimum number of EC2 instances on the Auto Scaling group to solve this.
Update the visibility timeout for the Amazon SQS queue to 2 hours to solve this problem.

Reconfigure the SQS redrive policy and set maxReceiveCount to 10. This will allow the consumers to retry the messages before sending them to the dead-letter queue.
Configure a higher delivery delay setting on the Amazon SQS queue. This will give time for the consumers more time to pick up the messages on the SQS queue.
Incorrect
Amazon SQS supports dead-letter queues (DLQ), which other queues (source queues) can target for messages that can’t be processed (consumed) successfully. Dead-letter queues are useful for debugging your application or messaging system because they let you isolate unconsumed messages to determine why their processing doesn’t succeed.

Occasionally, producers and consumers might fail to interpret aspects of the protocol that they use to communicate, causing message corruption or loss. Also, the consumer’s hardware errors might corrupt message payload. If a message can’t be consumed successfully, you can send it to a dead-letter queue (DLQ). Dead-letter queues let you isolate problematic messages to determine why they are failing.

 



The Maximum receives value determines when a message will be sent to the DLQ. If the ReceiveCount for a message exceeds the maximum receive count for the queue, Amazon SQS moves the message to the associated DLQ (with its original message ID).

As you redrive your messages, the redrive status will show you the most recent message redrive status for your dead-letter queue.

The redrive policy specifies the source queue, the dead-letter queue, and the conditions under which Amazon SQS moves messages from the former to the latter if the consumer of the source queue fails to process a message a specified number of times. The maxReceiveCount is the number of times a consumer tries receiving a message from a queue without deleting it before being moved to the dead-letter queue. Setting the maxReceiveCount to a low value, such as 1, would result in any failure to receive a message to cause the message to be moved to the dead-letter queue. Such failures include network errors and client dependency errors.

The redrive allow policy specifies which source queues can access the dead-letter queue. This policy applies to a potential dead-letter queue. You can choose whether to allow all source queues, allow specific source queues, or deny all source queues. The default is to allow all source queues to use the dead-letter queue.

Therefore, the correct answer is: Reconfigure the SQS redrive policy and set maxReceiveCount to 10. This will allow the consumers to retry the message from the dead-letter queue. This setting ensures that any message that failed to be processed will be sent back to the queue to be picked up by other consumers and re-processed.

The option that says: The videos were not processed because the Amazon EC2 scale-up process takes too long. Set a minimum number of EC2 instances on the Auto Scaling group to solve this is incorrect. The Auto Scaling group responds to the number of messages on the queue, setting a fixed minimum number of instances is not cost-effective when there are no messages on the SQS queue.

The option that says: Update the visibility timeout for the Amazon SQS queue to 2 hours to solve this problem is incorrect. This option will have negligible effect and would only make sense if messages are taking longer to process than the current timeout (1 hour). However, as mentioned in the scenario, no video processing exceeds the expected time of 20-40 minutes. The current visibility timeout should already provide sufficient time for the messages to be processed without becoming visible again for reprocessing.

The option that says: Configure a higher delivery delay setting on the Amazon SQS queue. This will give time for the consumers more time to pick up the messages on the SQS queue is incorrect. This setting does not affect the videos that were already on the queue, picked up for processing, but failed to process completely.

 

References:

https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-dead-letter-queues.html

https://docs.aws.amazon.com/AWSSimpleQueueService/latest/APIReference/API_SetQueueAttributes.html

https://aws.amazon.com/blogs/compute/introducing-amazon-simple-queue-service-dead-letter-queue-redrive-to-source-queues/

 

Check out these Amazon SQS and AWS Auto Scaling Cheat Sheets:

https://tutorialsdojo.com/amazon-sqs/

https://tutorialsdojo.com/aws-auto-scaling/


72. Question
Category: CSAP – Operational Excellence and Automation
A company has production, development, and test environments in its software development department, and each environment contains tens to hundreds of Amazon EC2 instances, along with other AWS services. Recently, Ubuntu released a series of security patches for a critical flaw detected in the Ubuntu operating system. Although this is an urgent matter, there is no guarantee that these patches will be bug-free and production-ready; hence, the company must immediately patch all of its affected EC2 instances in all the environments, except for the production environment. The EC2 instances in the production environment will only be patched after it has been verified that the patches work effectively. Each environment also has different baseline patch requirements that needed to be satisfied.

Which AWS Systems Manager approach should the company use to perform this task with the least amount of effort?

Tag each instance based on its OS. Create a patch baseline in Systems Manager Patch Manager for each environment. Categorize EC2 instances based on their tags using Patch Groups and then apply the patches specified in the corresponding patch baseline to each Patch Group. Afterward, verify that the patches have been installed correctly using Patch Compliance. Record the changes to patch and association compliance statuses using AWS Config.
Schedule a maintenance period in Systems Manager Maintenance Windows for each environment, where the period is after business hours so as not to affect daily operations. During the maintenance period, Systems Manager will execute a cron job that will install the required patches for each EC2 instance in each environment. After that, verify in Systems Manager Managed Instances that your environments are fully patched and compliant.
Tag each instance based on its environment and OS. Create various shell scripts for each environment that specifies which patch will serve as its baseline. Using Systems Manager Run Command, place the EC2 instances into Target Groups and execute the script corresponding to each Target Group.
Tag each instance based on its environment and OS. Create a patch baseline in Systems Manager Patch Manager for each environment. Categorize EC2 instances based on their tags using Patch Groups and apply the patches specified in the corresponding patch baseline to each Patch Group. Patch the development and test environments first, and patch the production environment only after the updates have been verified.
Incorrect
AWS Systems Manager Patch Manager automates patching managed instances with security-related and other supported updates. You can patch fleets of Amazon EC2 instances, on-premises servers, and virtual machines (VMs) by operating system type.

Patch Manager uses patch baselines, which include rules for auto-approving patches within days of their release, as well as a list of approved and rejected patches. You can install patches on a regular basis by scheduling patching to run as a Systems Manager Maintenance Window task. You can also install patches individually or to large groups of instances by using Amazon EC2 tags. For each auto-approval rule that you create, you can specify an auto-approval delay. This delay is the number of days of wait after the patch was released, before the patch is automatically approved for patching.

ssm_maintenance_window

A patch group is an optional means of organizing instances for patching. For example, you can create patch groups for different operating systems (Linux or Windows), different environments (Development, Test, and Production), or different server functions (web servers, file servers, databases). Patch groups can help you avoid deploying patches to the wrong set of instances. They can also help you avoid deploying patches before they have been adequately tested. You create a patch group by using Amazon EC2 tags. A patch group must be defined using either the Patch Group or PatchGroup tag key. If tags in EC2 instance metadata are enabled, you must use PatchGroup without a space. After you create a patch group and tag instances, you can register the patch group with a patch baseline. By registering a patch group with a patch baseline, you ensure that instances in the group use the corresponding patch approval rules when patching operations are executed.

In this scenario, you should apply the approved security patches to the development and test patch groups first. After verifying that the patches work correctly, you can apply the corresponding patches to the production patch group. This allows each environment to follow its own patch baseline without deploying unverified patches to production.

Hence, the correct answer is: Tag each instance based on its environment and OS. Create a patch baseline in Systems Manager Patch Manager for each environment. Categorize EC2 instances based on their tags using Patch Groups and apply the patches specified in the corresponding patch baseline to each Patch Group. Patch the development and test environments first, and patch the production environment only after the updates have been verified.

The option that says: Tag each instance based on its environment and OS. Create various shell scripts for each environment that specifies which patch will serve as its baseline. Using Systems Manager Run Command, place the EC2 instances into Target Groups and execute the script corresponding to each Target Group is incorrect because maintaining custom patching scripts requires more effort. Patch Manager already provides built-in patch baseline management and supports patch execution through Run Command.

The option that says: Tag each instance based on its OS. Create a patch baseline in Systems Manager Patch Manager for each environment. Categorize EC2 instances based on their tags using Patch Groups and then apply the patches specified in the corresponding patch baseline to each Patch Group. Afterward, verify that the patches have been installed correctly using Patch Compliance. Record the changes to patch and association compliance statuses using AWS Config is incorrect because tagging instances only by OS does not explicitly distinguish the environments for patch targeting. The additional compliance reporting steps are unnecessary for the least-effort requirement.

The option that says: Schedule a maintenance period in Systems Manager Maintenance Windows for each environment, where the period is after business hours so as not to affect daily operations. During the maintenance period, Systems Manager will execute a cron job that will install the required patches for each EC2 instance in each environment. After that, verify in Systems Manager Managed Instances that your environments are fully patched and compliant is incorrect because it does not specify separate patch baselines or ensure that production patches are applied only after verification. Maintenance Windows can schedule patching operations, but scheduling alone does not satisfy all the requirements.


References:

https://docs.aws.amazon.com/systems-manager/latest/userguide/systems-manager-patch.html

https://aws.amazon.com/blogs/mt/patching-your-windows-ec2-instances-using-aws-systems-manager-patch-manager/

 

Check out this AWS Systems Manager Cheat Sheet:

https://tutorialsdojo.com/aws-systems-manager/


73. Question
Category: CSAP – Security, Compliance, and Governance
An IT consulting company has multiple AWS accounts for its teams and departments that have been grouped into several organizational units (OUs) using AWS Organizations. The lead solutions architect received a report from the security team that there was a suspected breach in one of the environments wherein a third-party AWS account was suddenly added to the AWS Organization without any prior approval. The external account has high-level access privileges to the accounts that the company owns. Fortunately, no detrimental action was performed yet. The company also wants centralized visibility into resource configuration changes and compliance across all its AWS accounts.

Which of the following actions should the solutions architect take to properly set up a monitoring system that notifies for any changes to the company AWS accounts? (Select TWO.)

Configure AWS Control Tower to manage and monitor all child accounts under the organization. Use Amazon Inspector to analyze any possible breach and notify the administrators using Amazon SNS.
Configure service control policies (SCPs) in Organizations to monitor all changes to the organization. Use Amazon EventBridge to notify administrators whenever a new AWS account is added.
Set up an Amazon CloudWatch Dashboard to monitor any changes to your organization and create an Amazon SNS topic that would send you a notification.
Enable AWS Config in the relevant AWS accounts and Regions, and configure an Config aggregator to collect configuration and compliance data across the organization. Use Amazon EventBridge and Amazon SNS to notify administrators of relevant Config configuration or compliance changes.
Create a trail in Amazon CloudTrail to capture all API calls to your AWS Organizations, including calls from the AWS Organizations console and from code calls to the AWS Organizations APIs. Use Amazon EventBridge and Amazon SNS to raise events when administrator-specified actions occur in an organization and send a notification to you.
Incorrect
AWS Organizations can work with Amazon EventBridge to raise events when administrator-specified actions occur in an organization. For example, because of the sensitivity of such actions, most administrators would want to be warned every time someone creates a new account in the organization or when an administrator of a member account attempts to leave the organization. You can configure Amazon EventBridge rules that look for these actions and then send the generated events to administrator-defined targets. Targets can be an Amazon SNS topic that emails or text messages its subscribers. Combining this with Amazon CloudTrail, you can set an event to trigger whenever a matching API call is received.

AWS Organizations Change MonitoringMulti-account, multi-region data aggregation in AWS Config enables you to aggregate configuration and compliance data from multiple AWS accounts and Regions into a single account. This allows central IT administrators to monitor resource configurations and compliance across the organization. To collect this data, AWS Config must be enabled in the relevant source accounts and Regions. An AWS Config aggregator provides a centralized, read-only view of the collected data. Additionally, Amazon EventBridge can detect AWS Config configuration item changes and compliance changes, and Amazon SNS can notify administrators when matching events occur.

Hence, the correct answers are:

– Create a trail in Amazon CloudTrail to capture all API calls to your AWS Organizations, including calls from the AWS Organizations console and from code calls to the AWS Organizations APIs. Use Amazon EventBridge and Amazon SNS to raise events when administrator-specified actions occur in an organization and send a notification to you.

– Enable AWS Config in the relevant AWS accounts and Regions, and configure an Config aggregator to collect configuration and compliance data across the organization. Use Amazon EventBridge and Amazon SNS to notify administrators of relevant Config configuration or compliance changes.

The option that says: Configure service control policies (SCPs) in Organizations to monitor all changes to the organization. Use Amazon EventBridge to notify administrators whenever a new AWS account is added is incorrect because service control policies (SCPs) are used to define the maximum available permissions for IAM principals in member accounts of AWS Organizations. They do not monitor changes or generate notifications when new accounts are added to an organization. To detect these activities, the company should use AWS CloudTrail with Amazon EventBridge and Amazon SNS to capture relevant API events and notify administrators.

The option that says: Set up an Amazon CloudWatch Dashboard to monitor any changes to your organizations and create an Amazon SNS topic that would send you a notification is incorrect because Amazon CloudWatch dashboards are primarily used to visualize metrics and monitoring data. They do not automatically detect changes to AWS Organizations or trigger notifications. Instead, the company should configure Amazon EventBridge rules to match relevant AWS Organizations API events recorded by AWS CloudTrail and send notifications through Amazon SNS.

The option that says: Configure AWS Control Tower to manage and monitor all child accounts under the organization. Use Amazon Inspector to analyze any possible breach and notify the administrators using Amazon SNS is incorrect. AWS Control Tower can send logs to CloudWatch and CloudTrail for monitoring AWS accounts in the organization. However, Amazon Inspector is used as an automated vulnerability management service that continually scans AWS workloads for software vulnerabilities, not for monitoring events on individual AWS accounts.

 

References:

https://docs.aws.amazon.com/organizations/latest/userguide/orgs_monitoring.html

https://docs.aws.amazon.com/organizations/latest/userguide/orgs_tutorials_cwe.html

https://docs.aws.amazon.com/organizations/latest/userguide/services-that-can-integrate-config.html

 

Check out these AWS Organizations and AWS Config Cheat Sheets:

https://tutorialsdojo.com/aws-organizations/

https://tutorialsdojo.com/multi-account-multi-region-data-aggregation-on-aws-config/


74. Question
Category: CSAP – Resilience, Migration, and Business Continuity
A company is hosting its production environment in AWS Fargate. To save costs, the Chief Information Officer (CIO) wants to deploy its new development environment workloads on its on-premises servers, as this leverages existing capital investments. The company also uses AWS Artifact to access compliance reports and agreements for its hybrid environment. The CIO tasks the Solutions Architect to provide a solution that will:

have both on-premises and Fargate managed in the same cluster

easily migrate development environment workloads running on-premises to production environment running in Fargate

ensure consistent tooling and API experience across container-based workloads

Which of the following is the MOST operationally efficient solution that meets these requirements?

Use Amazon EKS Anywhere to simplify on-premises Kubernetes management with default component configurations and automated cluster management tools. This makes it easy to migrate the development workloads running on-premises to EKS in an AWS region on Fargate.
Install and configure AWS Outposts in your on-premises data center. Run Amazon EKS Anywhere on Outposts to launch container-based workloads. Migrate development workloads to production that are running on Fargate.
Utilize Amazon ECS Anywhere to streamline software management on-premises and on AWS with a standardized container orchestrator. This makes it easy to migrate the development workloads running on-premises to ECS in an AWS region on Fargate.
Install and configure AWS Outposts in your on-premises data center. Run Amazon ECS on Outposts to launch the development environment workloads. Migrate development workloads to production that is running on Fargate.
Incorrect
Amazon Elastic Container Service (ECS) Anywhere is a feature of Amazon ECS that lets you run and manage container workloads on your infrastructure. This feature helps you meet compliance requirements and scale your business without sacrificing your on-premises investments.

It ensures consistency with the same on-premises Amazon ECS tools when you migrate to AWS.

ECS Anywhere extends the reach of Amazon ECS to provide you with a single management interface for all of your container-based applications, irrespective of the environment they’re running in. As a result, you have a simple, consistent experience when it comes to cluster management, workload scheduling, and monitoring for both the cloud and on-premises. With ECS Anywhere, you do not need to install and maintain any container orchestration software, thus removing the need for your team to learn specialized knowledge domains and skillsets for disparate tooling.

ECS Anywhere makes it easy for you to run your applications in on-premises environments as long as desired and then migrate to the cloud with a single click at any time.

Amazon ECS Anywhere

Therefore, the correct answer is: Utilize Amazon ECS Anywhere to streamline software management on-premises and on AWS with a standardized container orchestrator. This makes it easy to migrate the development workloads running on-premises to ECS in an AWS region on Fargate as it can have on-premises compute, EC2 instances, and Fargate in the same ECS cluster, making it easy to migrate ECS workloads running on-premises to ECS in an AWS region on Fargate or EC2 in the future if necessary.

The option that says: Use Amazon EKS Anywhere to simplify on-premises Kubernetes management with default component configurations and automated cluster management tools. This makes it easy to migrate the development workloads running on-premises to EKS in an AWS region on Fargate is incorrect because Amazon EKS Anywhere is not primarily designed to run in the AWS Cloud. It does not integrate with the Kubernetes Cluster API Provider for AWS.

The option that says: Install and configure AWS Outposts in your on-premises data center. Run Amazon ECS on Outposts to launch the development environment workloads. Migrate development workloads to production that is running on Fargate is incorrect because AWS Fargate is not supported on AWS Outposts. Amazon ECS on AWS Outposts typically requires Amazon EC2 instances as the compute capacity provider. Fargate tasks cannot be launched or managed from an Outposts environment.

The option that says: Install and configure AWS Outposts in your on-premises data center. Run Amazon EKS Anywhere on Outposts to launch container-based workloads. Migrate development workloads to production that are running on Fargate is incorrect because Amazon EKS Anywhere is not designed to run on AWS Outposts. It is intended for customer-managed infrastructure, such as on-premises servers or VMware environments, and does not integrate with AWS-managed Kubernetes services or Fargate for workload migration.

 

References:

https://aws.amazon.com/ecs/anywhere/

https://aws.amazon.com/ecs/anywhere/faqs/

https://docs.aws.amazon.com/AmazonECS/latest/developerguide/ecs-on-outposts.html

https://docs.aws.amazon.com/eks/latest/userguide/eks-deployment-options.html

 

Check out this Amazon Elastic Container Service Cheat Sheet:

https://tutorialsdojo.com/amazon-elastic-container-service-amazon-ecs/


75. Question
Category: CSAP – Architecture Design and Implementation Built for the Cloud
A company currently hosts its online immigration system on one large Amazon EC2 instance with attached Amazon EBS volumes to store all of the applicants’ data. The platform also uses Amazon Bedrock to power a generative AI chatbot that assists applicants with immigration inquiries and document submissions.

The registration system accepts the information from the user, including documents and photos, and then performs automated verification and processing to check if the applicant is eligible for immigration. The immigration system becomes unavailable at times when there is a surge of applicants using the system. The existing architecture needs improvement, as it takes a long time for the system to complete processing, and the attached EBS volumes are not enough to store the ever-growing data being uploaded by the users.

Which of the following options is the recommended option to achieve high availability and more scalable data storage?

Use Amazon SNS to distribute the tasks to a group of EC2 instances. Use Auto Scaling to dynamically increase or decrease the group of EC2 instances depending on the length of the Amazon SQS queue.
Upgrade your architecture to use an Amazon S3 bucket with cross-region replication (CRR) enabled as the storage service. Set up an Amazon SQS queue to distribute the tasks to a group of EC2 instances with Auto Scaling to dynamically increase or decrease the group of EC2 instances depending on the length of the SQS queue. Use AWS CloudFormation to replicate your architecture to another region.
Upgrade to EBS with Provisioned IOPS as your main storage service and change your architecture to use an Amazon SQS queue to distribute the tasks to a group of EC2 instances. Use Auto Scaling to dynamically increase or decrease the group of EC2 instances depending on the length of the SQS queue.
Use EBS with Provisioned IOPS to store files, Amazon SNS to distribute tasks to a group of EC2 instances working in parallel, and Auto Scaling to dynamically size the group of EC2 instances depending on the number of SNS notifications. Use AWS CloudFormation to replicate your architecture to another region.
Incorrect
In this scenario, you need to overhaul the existing immigration service to upgrade its storage and computing capacity. Since EBS Volumes can only provide limited storage capacity and are not scalable, you should use S3 instead. The system goes down at times when there is a surge of requests, which indicates that the existing large EC2 instance could not handle the requests any longer. In this case, you should implement a highly available architecture and a queueing system with SQS and Auto Scaling.

AWS multi-region active-active disaster recovery architecture diagram

Hence, the correct answer is: Upgrade your architecture to use an Amazon S3 bucket with cross-region replication (CRR) enabled as the storage service. Set up an Amazon SQS queue to distribute the tasks to a group of EC2 instances with Auto Scaling to dynamically increase or decrease the group of EC2 instances depending on the length of the SQS queue. Use AWS CloudFormation to replicate your architecture to another region. This option provides high availability and scalable data storage with S3. Auto-scaling of EC2 instances reduces the overall processing time, and SQS helps in distributing the tasks to a group of EC2 instances.

The option that says: Use EBS with Provisioned IOPS to store files, Amazon SNS to distribute tasks to a group of EC2 instances working in parallel, and Auto Scaling to dynamically size the group of EC2 instances depending on the number of SNS notifications. Use AWS CloudFormation to replicate your architecture to another region is incorrect because EBS is not an easily scalable and durable storage solution compared to Amazon S3. Using SQS is more suitable for distributing tasks to an Auto Scaling group of EC2 instances than SNS.

The option that says: Use Amazon SNS to distribute the tasks to a group of EC2 instances. Use Auto Scaling to dynamically increase or decrease the group of EC2 instances depending on the length of the Amazon SQS queue is incorrect because SNS is not a valid choice in this scenario. Using SQS is more suitable for distributing the tasks to an Auto Scaling group of EC2 instances, not SNS.

The option that says: Upgrade to EBS with Provisioned IOPS as your main storage service and change your architecture to use an Amazon SQS queue to distribute the tasks to a group of EC2 instances. Use Auto Scaling to dynamically increase or decrease the group of EC2 instances depending on the length of the SQS queue is incorrect. Having a large EBS volume attached to each of the EC2 instances in the auto-scaling group is not economical. And it will be hard to sync the growing data across these EBS volumes. You should use S3 instead.

 

References:

https://docs.aws.amazon.com/autoscaling/ec2/userguide/as-using-sqs-queue.html

https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html

 

Check out this Amazon S3 Cheat Sheet:

https://tutorialsdojo.com/amazon-s3/