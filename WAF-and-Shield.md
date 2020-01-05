# AWS WAF (filter malicious web traffic)
AWS WAF is a web application firewall that lets you monitor the HTTP and HTTPS requests and can be deployed on
1. **Amazon CloudFront** as part of your CDN solution - rules run in all AWS Edge Locations. So, doesn’t come at the expense of performance
2. the **Application Load Balancer** - rules run in region and can be used to protect internet-facing as well as internal load balancers 
3. **Amazon API Gateway** - secure and protect your REST APIs.

create security rules that filter out specific traffic patterns you define :- 
* SQL injection or cross-site scripting, and rules . 

# AWS Shield(DDoS protection)
