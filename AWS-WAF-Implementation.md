  

 



Access Logs- ISI-ALB-ACCESS-LOG-01


The components of this solution can be grouped into the following areas of protection:
•	Honeypot (A) for bad bots and scrapers: This component automatically sets up a honeypot, which is a security mechanism intended to lure and deflect an attempted attack. This solution’s honeypot is a trap endpoint that you can insert in your website to detect inbound requests from content scrapers and bad bots. If a source accesses the honeypot, the Access Handler AWS Lambda function will intercept and inspect the request to extract its IP address, and then add it to an AWS WAF block list.
•	SQL injection (B) and cross-site scripting (C) protection: The solution configures two native AWS WAF rules that are designed to protect against common SQL injection or cross-site scripting (XSS) patterns in the URI, query string, or body of a request.
•	Log parsing (D): This component is the Log Parser AWS Lambda function that parses access logs to identify suspicious behavior, such as an abnormal amount of errors. It then blocks those suspicious source IP addresses for a customer-defined period of time.
As Amazon CloudFront or an Application Load Balancer receives requests on behalf of your web application, it sends access logs to an Amazon S3 bucket, triggering the Lambda function. Note that you can use an existing S3 bucket or have the template create a new bucket during launch (see Step 1 for more information about this resource).
•	Manual IP lists (E): This component creates two specific AWS WAF rules that allow you to manually insert IP addresses that you want to block (blacklist) or allow (whitelist).
•	IP-list parsing (F): This component is the IP Lists Parser AWS Lambda function which checks third-party IP reputation lists hourly for new IP ranges to block. These lists include the Spamhaus Don’t Route Or Peer (DROP) and Extended Drop (EDROP) lists, the Proofpoint Emerging Threats IP list, and the Tor exit node list.
•	HTTP flood protection (G): This component configures a rate-based rule to protect against attacks that consist of a large number of requests from a particular IP address, such as a web-layer DDoS attack or a brute-force login attempt. The rate-based rule is automatically triggered when web requests from a client exceed a configurable threshold, which defines the maximum number of incoming requests allowed from a single IP address within a five-minute period. Once this threshold is breached, additional requests from the IP address are blocked until the request rate falls below the threshold.






•	Cross-site scripting attacks – Attackers sometimes insert scripts into web requests in an effort to exploit vulnerabilities in web applications. Cross-site scripting match conditions identify the parts of web requests, such as the URI or the query string, that you want AWS WAF to inspect for possible malicious scripts.
•	SQL injection attacks – Attackers sometimes insert malicious SQL code into web requests in an effort to extract data from your database. SQL injection match conditions identify the part of web requests that you want AWS WAF to inspect for possible malicious SQL code.
•	Attacks from known bad IP addresses – You can use IP match conditions to allow, block, or count web requests based on the IP addresses that the requests originate from. An IP match condition lists up to 1,000 IP addresses or IP address ranges that you specify.



Observations

	9 different log streams are getting created
 	Log Groups	Expire Events After	Metric Filters	Subscriptions
 
/aws/lambda/iis-waf-alb-LambdaWAFBadBotParserFunction-M7ZX5M03IDEB
Never Expire
0 filters
None
 
/aws/lambda/iis-waf-alb-LambdaWAFCustomResourceFunction-IXJFFUCA7L7T
Never Expire
0 filters
None
 
/aws/lambda/iis-waf-alb-LambdaWAFReputationListsParserFunction-T8FS7LUZ4RFC
Never Expire
0 filters
None
 
/aws/lambda/iis-waf-alb-SolutionHelper-1R0770MGHJP1H
Never Expire
0 filters
None
 
/aws/lambda/us-west-waf-01-LambdaWAFCustomResourceFunction-A55AODS8UCT7
Never Expire
0 filters
None
 
/aws/lambda/us-west-waf-01-LambdaWAFReputationListsParserFunct-LX9UD6QBYI70
Never Expire
0 filters
None
 
/aws/lambda/us-west-waf-01-SolutionHelper-12OD7DKU4U8EA
Never Expire
0 filters
None
 
/aws/lambda/waf-auto-LambdaWAFCustomResourceFunction-2WQW1DPY6RZX
Never Expire
0 filters
None
 
/aws/lambda/waf-auto-SolutionHelper-UXX01Q6VZDEB
Never Expire
0 filters
None

	5 IAM roles are getting created
Lambda BadBot role
Lambda CustomResource Role
Lambda LogParser Role
Lambda ReputationList Role
Solution Helper Role

	5 Lambda Functions
us-west-waf-01-LambdaWAFReputationListsParserFunct-LX9UD6QBYI70

us-west-waf-01-LambdaWAFReputationListsParserFunct-LX9UD6QBYI70	Node.js 6.10	This lambda function checks third-party IP reputation lists hourly for new IP ranges to block. These lists include the Spamhaus Dont Route Or Peer (DROP) and Extended Drop (EDROP) lists, the Proofpoint Emerging Threats IP list, and the Tor exit node list.	
us-west-waf-01-LambdaWAFBadBotParserFunction-8YXFW7PDG5HP	Python 2.7	This lambda function will intercepts and inspects trap endpoint requests to extract its IP address, and then add it to an AWS WAF block list.
us-west-waf-01-LambdaWAFCustomResourceFunction-A55AODS8UCT7	Python 2.7	This lambda function configures the Web ACL rules based on the features enabled in the CloudFormation template.
us-west-waf-01-LambdaWAFLogParserFunction-1UZY8VH4PSY30	Python 2.7	This function parses ALB access logs to identify suspicious behavior, such as an abnormal amount of errors. It then blocks those IP addresses for a customer-defined period of time. Parameters: 50,240.
us-west-waf-01-SolutionHelper-12OD7DKU4U8EA	Python 2.7	This lambda function executes generic common tasks to support this solution.

	1 API Gateway (Security Automations - WAF Bad Bot API)
Security Automations - WAF Bad Bot API
API created by AWS WAF Security Automations CloudFormation template. This endpoint will be used to capture bad bots.


	Web Application Firewall
us-west-waf-01
		9 WAF ACL rules



Reputation IP list gathered from three different sites

https://www.spamhaus.org/drop/drop.txt
https://check.torproject.org/exit-addresses
https://rules.emergingthreats.net/fwrules/emerging-Block-IPs.txt


This lambda function checks third-party IP reputation lists hourly for new IP ranges to block. These lists include the Spamhaus Dont Route Or Peer (DROP) and Extended Drop (EDROP) lists, the Proofpoint Emerging Threats IP list, and the Tor exit node list.
IAM user policy

1.	us-west-waf-01-SolutionHelperRole-1T13N86KDFKF8

{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Action": [
                "logs:CreateLogGroup",
                "logs:CreateLogStream",
                "logs:PutLogEvents"
            ],
            "Resource": "arn:aws:logs:us-east-1:434472560409:log-group:/aws/lambda/*",
            "Effect": "Allow"
        }
    ]
}













 


 




 
 


***************************************

Enabling S3 Access log for Application Load Balancers

http://docs.aws.amazon.com/elasticloadbalancing/latest/classic/enable-access-logs.html 






















































Reference 
How to Use AWS CloudFormation to Automate Your AWS WAF Configuration with Example Rules and Match Conditions

https://aws.amazon.com/blogs/security/how-to-use-aws-cloudformation-to-automate-your-aws-waf-configuration-with-example-rules-and-match-conditions/ 

How to Import IP Address Reputation Lists to Automatically Update AWS WAF IP Blacklists

https://aws.amazon.com/blogs/security/how-to-import-ip-address-reputation-lists-to-automatically-update-aws-waf-ip-blacklists/ 

AWS WAF Security Automations GitHub

https://github.com/awslabs/aws-waf-security-automations 

https://aws.amazon.com/blogs/security/how-to-import-ip-address-reputation-lists-to-automatically-update-aws-waf-ip-blacklists/ 


https://aws.amazon.com/blogs/security/how-to-reduce-security-threats-and-operating-costs-using-aws-waf-and-amazon-cloudfront/ 

https://www.spamhaus.org/drop s



