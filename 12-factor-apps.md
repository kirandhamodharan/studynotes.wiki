# [The Twelve Factors](https://12factor.net/)
I. Codebase  
* One codebase tracked in revision control, many deploys   
 ![alt text](https://12factor.net/images/codebase-deploys.png "Codebase")
***
II. Dependencies  
* Explicitly declare and isolate dependencies   
* A twelve-factor app never relies on implicit existence of system-wide packages. It declares all dependencies, completely and exactly, via a dependency declaration manifest.
***
III. Config  
* Store config in the environment
* A litmus test for whether an app has all config correctly factored out of the code is whether the codebase could be made open source at any moment, without compromising any credentials.
***
IV. Backing services  
* Treat backing services as attached resources
* (A backing service is any service the app consumes over the network as part of its normal operation.)
***
V. Build, release, run  
* Strictly separate build and run stages
* The build stage is a transform which converts a code repo into an executable bundle known as a build.
* The release stage takes the build produced by the build stage and combines it with the deploy’s current config.
* The run stage (also known as “runtime”) runs the app in the execution environment, by launching some set of the app’s processes against a selected release.
***
VI. Processes  
* Execute the app as one or more stateless processes
* Twelve-factor processes are stateless and share-nothing.
***
VII. Port binding  
* Export services via port binding
* The twelve-factor app is completely self-contained and does not rely on runtime injection of a webserver into the execution environment to create a web-facing service. 
***
VIII. Concurrency  
* Scale out via the process model
***
IX. Disposability  
* Maximize robustness with fast startup and graceful shutdown
* The twelve-factor app’s processes are disposable, meaning they can be started or stopped at a moment’s notice.
***
X. Dev/prod parity  
* Keep development, staging, and production as similar as possible
* Code authors are the code deployers
***
XI. Logs  
Treat logs as event streams
***
XII. Admin processes  
Run admin/management tasks as one-off processes