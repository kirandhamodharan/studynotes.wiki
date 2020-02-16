# AWS Organizations
* Consolidate multiple AWS accounts into an organization
* budgetary, security, or compliance needs
* Root account + Organizational Units (OUs)
* OU can contain accounts or other OUs [nesting upto a depth of five levels]
* Policies are attached to OU
* Service control policies (**SCP**) - Maximum permissions for member accounts in the organization. Any restrictions from SCP overrides even the administrators of member accounts in the organization.
* tag policies to maintain consistent tags

