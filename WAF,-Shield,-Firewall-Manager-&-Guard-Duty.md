# AWS WAF (filter malicious web traffic)
AWS WAF is a web application firewall that lets you monitor the HTTP and HTTPS requests and can be deployed on
1. **Amazon CloudFront** as part of your CDN solution - rules run in all AWS Edge Locations. So, doesn’t come at the expense of performance
2. the **Application Load Balancer** - rules run in region and can be used to protect internet-facing as well as internal load balancers 
3. **Amazon API Gateway** - secure and protect your REST APIs.

Web ACL is created and then attached to the different Web resources (eg: CloudFront).
HTTP 403 is sent for denied traffic. You can also customize the error page.
Rules can be AWS Managed or custom. 
Rules contain set of conditions and action(allow or deny) for each condition.

At the simplest level, AWS WAF lets you choose one of the following behaviors:
1. Allow all requests except the ones that you specify 
2. Block all requests except the ones that you specify
3. Count the requests that match the properties that you specify

Security rules that filter out specific traffic patterns you define :- 
* IP address based
* region from where the request originated
* Other condition in the request like SQL injection or cross-site scripting

Rate-based rules - lets you define rules that can block or count web requests that not only meet the specified conditions, but also exceed a specified number of requests in any 5-minute period.

### Pricing
* Per Web ACL ($5 per month as of 1/20)
* Per rule ($1 per month as of 1/2020)
* Requests

# AWS Shield(DDoS protection)
Provides advanced protection against DDoS attacks.
Additional Web resource for Shield - Elastic IP address (other than CloudFront, API Gateway, and Application Load Balancer)
Two Flavors
1. AWS Shield Standard -- included at no extra cost beyond what you already pay for AWS WAF
2. AWS Shield Advanced (Costly $3000 per monthly including WAF and is per organization. Multiple accounts within the Organization are covered)

* Shield Advanced also provides **DDoS cost protection** for scaling protects your AWS bill against higher fees due to usage spikes from protected Amazon EC2, Elastic Load Balancing (ELB), Amazon CloudFront, AWS Global Accelerator, and Amazon Route 53 during a DDoS attack.
* Protects outside of AWS - AWS Shield is integrated with Amazon CloudFront, which supports custom origins outside of AWS

# AWS Firewall Manager 
* AWS Firewall Manager simplifies your AWS WAF Classic, AWS Shield Advanced, and Amazon VPC security groups administration and maintenance tasks across multiple accounts and resources.

# Amazon Guard​Duty
* GuardDuty analyzes tens of billions of events across multiple AWS data sources, such as AWS CloudTrail, Amazon VPC Flow Logs, and DNS logs
* Provides recommendations - console or generate cloud trail events
* Account
  * Master account - one account. Need not be the organization master account
  * Member account - can only be member for one master account
* After the event facts to take any corrective action for preventing future issues
* Requires Service Role to other services to get data
* Trusted IP list - you can define per account. These IDs are excluded from findings
* Threat List - is common for all organizations

