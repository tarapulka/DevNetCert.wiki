**Continuous Integration** is a software development practice where members of a team integrate their work frequently... Each integration is verified by an automated build (including test) to detect integration errors as quickly as possible.

CI contains two parts:
*  **Source Code Manager (SCM)** (Git, SVN, or Team Foundation Source Control (TFVC)) - where everyone push their code several times per dat/week
* CI server - The server will retrieve the code and then do the following:
  * **Build** the application package—compilation, file transformation, and so on.
  * Perform unit **tests** (with code coverage).

Once continuous integration has been successfully completed, the next step is to deploy the application automatically in one or more non-production environments, which is called **staging**. This process is called **continuous delivery** (CD).

CD aims to test the entire application with all of its dependencies.




![CI/CD Pipelines](https://github.com/tarapulka/DevNetCert/blob/master/Images/CDpipeline.png)


