# AWS Organizations
* Consolidate multiple AWS accounts into an organization
* budgetary, security, or compliance needs
* Root account + Organizational Units (OUs)
* OU can contain accounts or other OUs [nesting upto a depth of five levels]
* Policies are attached to OU
* Service control policies (**SCP**) - Maximum permissions for member accounts in the organization. Any restrictions from SCP overrides even the administrators of member accounts in the organization.
* tag policies to maintain consistent tags
* When you enable an AWS service to perform tasks on your behalf in your organization's member accounts, AWS Organizations creates an IAM service-linked role for that service in each member account.
* Pricing - No additional cost

<img src="https://docs.aws.amazon.com/organizations/latest/userguide/images/BasicOrganization.png" width="600" />

* An OU can have exactly one parent, and currently each account can be a member of exactly one OU.
* When you attach a policy to one of the nodes in the hierarchy, it flows down and affects all the branches (OUs) and leaves (accounts) beneath it
* Feature Set - AWS Organizations has two available feature sets:
  1. All features
  2. Consolidated Billing Only
* The master account isn't affected by any **SCP**
