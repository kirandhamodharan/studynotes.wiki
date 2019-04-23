# Authentication, Authorization, and Admission Control
## Authentication
### User kinds
* Normal users
* Service Accounts
* Anonymous requests are also supported if needed

Different [Authentication Modules](https://kubernetes.io/docs/reference/access-authn-authz/authentication/#authentication-strategies)

## Authorization
Start the API server with the required authorization-mode. Eg: --authorization-mode=ABAC
## Types
* Node Authorizer
* Attribute-Based Access Control (ABAC) Authorizer
* Webhook Authorizer
* Role-Based Access Control (RBAC) Authorizer [Documentation](https://kubernetes.io/docs/reference/access-authn-authz/rbac/)

## Admission Control
* Specify granular access control policies
* Different admission controllers - ***ResourceQuota***, ***AlwaysAdmit***, ***DefaultStorageClass***, etc
* To use admission controls, we must start the Kubernetes API server with the admission-control
* [Documentation](https://kubernetes.io/docs/reference/access-authn-authz/admission-controllers)

[Demo](https://youtu.be/qWuznmEESac)
