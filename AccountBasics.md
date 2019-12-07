* Root user - initial user with all acces
* Principal (users)
* Authentication - confirming identity
* Authorization - access to a particular service


* 'Blast Radius' - when an account is compromised, the impact is limited to the resources of that account only. An isolated entity.. Dev account is isolated from a Prod (different) account. Access can given to principals from another account though.

### Region
* Each AWS Region is a separate geographic area
* For geo-political isolation, consider multiple regions

### AZ
* Each AWS Region has multiple, isolated locations known as Availability Zones
* High availability - in case of technical issues, isolated issues

### Edge locations
* A site that CloudFront uses to cache copies of your content for faster delivery to users at any location
* You can't have resources (EC2 etc) on a Edge location