In this guide, we outline the workflow and best practices for transitioning HealthCare North's website infrastructure to a more cost-effective, efficient, and secure solution on Amazon Web Services (AWS).

**Background**: HealthCare North, a regional hospital, recently faced a significant challenge when their sole cloud engineer departed without leaving any documentation for their cloud environment. This departure left the hospital vulnerable, as their website, a critical channel for patient communication and information dissemination, was hosted on an expensive and high-maintenance traditional cloud server setup.

**Business Problem**: The absence of documentation and reliance on a single engineer led to increased operational costs, inefficiencies, and a lack of robust DevOps practices. Unplanned changes occasionally caused website issues, highlighting the need for a more reliable and cost-effective solution that aligns with best DevOps practices.

**Project Objective:** Our primary goal is to transition HealthCare North's website to a static S3 website on AWS, leveraging AWS services to reduce costs, improve efficiency, and enhance security. Additionally, we aim to establish sound DevOps practices, including a CI/CD pipeline, to ensure website reliability and performance.

This documentation provides a comprehensive guide to the project's workflow, from setting up the development environment to deploying changes to production. By following these guidelines, HealthCare North can achieve a more stable, secure, and scalable website infrastructure, ultimately improving patient communication and operational efficiency.

- [Workflow Overview](#section-1)
- [Best Practices: Infrastructure as Code (IaC)](#section-2)
- [Navigating Project Hurdles: Pod2 Documentation](#section-3)
- [Follow Contributors](#section-4)

***

## Workflow Overview
<a name="section-1"></a>
![Project Overflow](https://github.com/Kristinimum/HealthCareNproj/assets/126536824/a278099c-e0b9-4fed-b309-7c2dc3c1bf02)

The workflow for the HealthCare North website modernization project follows a structured process designed to ensure efficient development, testing, and deployment of changes to the website infrastructure. Below is an overview of the key steps in the workflow: 

**Project Setup:** The project begins with the setup of the GitHub repository, where all code and configuration files for the website infrastructure will be stored. Collaborators are granted appropriate permissions to contribute to the project.

**Development Environment Setup:** Developers set up their local development environments by cloning the GitHub repository and installing necessary dependencies. They work on feature branches to implement changes and improvements to the website.

Developers initiated local environments to with AWS Configuration following these steps: [MEL NEEDS TO ADD BACK IN STEPS]

**Static S3 Website Configuration:** Once changes are implemented and tested locally, they are pushed to the development branch on GitHub. Configuration files for the static S3 website are updated to reflect these changes.

**CI/CD Pipeline Execution:** With changes pushed to the development branch, the CI/CD pipeline is triggered automatically. The pipeline, configured using AWS CodePipeline, retrieves the latest code from GitHub, runs automated tests, and deploys the changes to the development environment for further testing.

**Unit Testing:** As part of the CI/CD pipeline, unit tests are executed to ensure that critical elements of the website, such as key components and functionalities, are working as expected. Any failures are reported, allowing developers to address issues promptly.

**Manual Approval for Production Deployment:** Once changes are validated in the development environment, a manual approval step is triggered in the CI/CD pipeline before deployment to the production environment. This ensures that changes are reviewed and approved by stakeholders before going live.

Deployment to Production: Upon approval, changes are deployed to the production environment using the CI/CD pipeline. The website is updated with the latest changes, and users can access the updated content securely over HTTPS via AWS CloudFront.

Monitoring and Maintenance: Following deployment, the website is monitored for any issues or performance concerns. Regular maintenance tasks, such as updating dependencies or optimizing configurations, are performed to ensure the continued reliability and security of the website infrastructure.

By following this workflow, HealthCare North can effectively manage changes to their website infrastructure, ensure adherence to best practices, and maintain a reliable and secure communication channel for patients and stakeholders.


***

## Best Practices: Infrastructure as Code (IaC)
<a name="section-2"></a>

_**Utilize Terraform**_ for defining and provisioning infrastructure resources. This allows for version-controlled, reproducible infrastructure and facilitates easier management and scaling.


_**Use Git for version control and collaboration.**_ Ensure all changes to code, configurations, and infrastructure are tracked, reviewed, and documented in the GitHub repository.

![GitHubFlow Diagram_ed](https://github.com/Kristinimum/HealthCareNproj/assets/126536824/aedd1acd-66be-441b-a0cd-8145ed99fc64)

_**Adopt a branching strategy such as Gitflow**_ to manage development, testing, and deployment workflows effectively. Use feature branches for development, a development branch for integration and testing, and a master branch for production-ready code.

**Branching Strategy:**
As stated in the README, GitHub Flow is the branching strategy for this project. The main branch contains the production-ready code. Feature branches will be created and used for developing code. To create a new branch type, 'git checkout -b '. This will create a new branch and switch to the working branch to make code revisions. By creating a branch, you create a space to work without affecting the main branch. Once a Developer is ready to push code to the main branch, they will use a pull request and follow the pull request template in the text window on GitHub. The user will ask one of the other contributors to review the pull request. Once the other contributor confirms the new features are ready to be merged with the main branch, they will approve the pull request. The creator of the feature branch can then delete the feature branch and then confirm the main branch is up to date with 'git status'.

_**Implement a code review process**_ for all changes to the codebase. Peer reviews help identify potential issues, improve code quality, and ensure adherence to coding standards and best practices.
Continuous Integration (CI):

_**Configure automated CI/CD pipelines using AWS CodePipeline**_ to automate the build, test, and deployment process. Ensure that every code change triggers automated tests to maintain code quality and reliability.
Continuous Deployment (CD):

_**Automate deployment**_ to development and production environments using CI/CD pipelines. Deploy changes to development for testing and validation before promoting to production.
Infrastructure Monitoring:


***
## Navigating Project Hurdles: Pod2 Documentation
<a name="section-3"></a>

This section provides guidance on navigating the project's structure and offers troubleshooting tips to address common challenges encountered during development and deployment.

### **Initial Day:** Introduction to Merge Requests, Pull Request Templates, and Communication Tools

**Permission Challenges**
Upon logging into the sandbox environment and enabling Multi-Factor Authentication (MFA), the process of creating access keys for utilization in VS Code to execute Terraform for resource provisioning within this account was initiated.

**Identification of a permissions issue can be discerned when:**
* Executing the command "aws s3 ls" from the command line to verify the functionality of access keys, with the expectation of observing the recently created bucket, yields failure. An error message stating **"An error occurred (AccessDenied) when calling the ListBuckets operation: Access Denied"** is encountered. Further attempts to create a test bucket via the command line also result in failure with the same error message.
* Endeavors to directly pass the access key and secret access key into the provider block in Terraform were undertaken, as an initial step for an open test before refining the configuration for enhanced security. However, this approach proved futile.
* An attempt to initialize the Terraform backend for the S3 bucket was made, resulting in failure, as expected, given that the provided credentials could not interact with S3 from the AWS-CLI.
* Efforts to employ the standard local backend were made, alongside the addition of a resource to the Terraform configuration in an attempt to create a test bucket. The outcome, while unsurprising, confirmed the presence of an error: **"Operation error S3: CreateBucket, https response error StatusCode: 403, RequestID: TZWB9WRENM2V03PV, HostID: /zst1dr6n6C+4WfT6K18bZu7yLz9IpIM1XOjxQY4eJSYseg0FsmM Pa6/foW+M/xXLZxwrHhxCCY=, api error AccessDenied: Access Denied".**
* An attempt to add a bucket policy that would permit ARN as principal to "list bucket" resulted in another error: **"An error occurred (AccessDenied) when calling the ListBuckets operation: Access Denied".**

Subsequently, an additional set of access keys for local utilization (as opposed to the CLI option) was generated, and the aforementioned steps were repeated. Regrettably, the issue persisted. _**It is important to note:**_ _when a permission policy mandates MFA, this requirement extends to CLI terminals._ Ideally, Terraform should reference the local credentials to determine the sufficiency of permissions to access the remote backend and deploy the requisite resources. Shared credentials are intended for scenarios wherein all team members possess identical credentials. Therefore, while the default location for these credentials is typically **/.aws/credentials** on the local machine, their validity is paramount for successful execution.
It was determined that each user must update their credentials files by incorporating their new access keys and token with every session to facilitate the usage of Terraform. Consequently, users are required to input their updated access keys and token with each session to access the sandbox environment and employ Terraform through the CLI. As well we discovered that each user must update their credentials files by providing their new access keys and tokens at the start of each session to utilize Terraform. This entails passing in the new access keys and tokens every time a user accesses the sandbox and utilizes Terraform via the CLI.

![AWS Creditial setup 1](https://github.com/Kristinimum/HealthCareNproj/assets/126536824/1294e369-82da-48e5-8f41-5d8e4413898e)
![AWS Creditial setup 2](https://github.com/Kristinimum/HealthCareNproj/assets/126536824/1e720b25-4b7a-45fe-975a-b979212a42ca)
![AWS Creditial setup 3](https://github.com/Kristinimum/HealthCareNproj/assets/126536824/46a740f9-1a5c-4fbd-8a28-3a11a2ea8107)
![AWS Creditial setup 4](https://github.com/Kristinimum/HealthCareNproj/assets/126536824/740bd842-0348-4135-8a75-361afd52f846)

The provision of step-by-step visual guidance by Sam, facilitated other team members in attaining access to the sandbox via their local Command Line Interface (CLI). With Multi-Factor Authentication (MFA) activated and the configuration of the CLI established, it is imperative that the MFA device be acknowledged, and a token from said device must be utilized by each respective user.
For our team members working on Terraform projects, obtaining temporary access keys and tokens within their default profile is crucial. This becomes especially important as we do not utilize the "shared_credentials_files" or "profile" options within the .tf configuration itself. Here are the methods our team employs to accomplish this:

**Option 1.** Copying the access key, secret key, and token into the default profile in the **~\.aws\credentials file**

**Option 2.** Running  **aws configure**, then passing in the access key and secret key, then adding the token to the credentials file

**Option 3.** Creating a profile with these credentials and then making that the default profile with the command (in PowerShell for Windows users)  **$Env:AWS_PROFILE="<name of profile>**" 

_**Note:**_ Option 3 is an unfavorable option; due to the cumbersome process of unsetting environment variables in Windows, which lacks intuitiveness. However, it's important to note that neglecting to do so will result in environment variables overriding any settings in the credentials file. 

### **Second Day:**
One team member was unavailable for the duration of the project's future, necessitating the redistribution of tasks among the remaining team members. Despite this setback, we managed to complete 5 stories by the end of the day.

Additionally, while reviewing [existing Terraform documentation,](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/s3_bucket_website_configuration) it came to our attention that the standard **aws_s3_bucket resource** couldn't be utilized. Instead, we discovered that the **aws_s3_bucket_website_configuration** was the correct choice. 

### **Third Day:**
Customer took the initiative to update permissions, allowing us to view the permissions associated with our IAM Group. This update proved invaluable as it enabled us to double-check permissions, helping us differentiate between permission-related issues and other errors. Notably, certain policies remain set at the OU level, potentially contributing to hidden permission-related issues not apparent in the IAM Group policy. Furthermore, we realized the importance of utilizing VS Code whenever possible, as the Cloud9 IDE was not enabled in the sandbox environment.

Corey made an attempt to link our GitHub repository to CodePipeline through the console. However, when trying v2 for the Source Provider, an error was encountered.

![Corey Error](https://github.com/Kristinimum/HealthCareNproj/assets/126536824/337f5186-0d52-4727-b43a-e1ce105c1625)
**Error Resolution:** Discovered that trying GitHub v1 first might be a viable approach to evaluate its functionality.

### **Fourth Day:**
Unfortunately, a team member notified our shift lead they would no longer available for the duration of the project's future. However there wasn't a need to redistribute assignments, due to lack of follow through on their part. Additionally, it is imperative to note that after configuring Multi-Factor Authentication (MFA) for our users, it is essential to log out of the console, log back in, and proceed with configuring the Command Line Interface (CLI).

During our exploration Angel, encountered the challenge of testing the test index.html file by directly pasting the URL into a browser. Instead of rendering as a webpage within the browser window, the file would download. However, running the command **curl <s3-domain>** continued to display the contents of the test index.html file.





***
***
## Follow Contributors
<a name="section-4"></a>

![Follow Us_ed3](https://github.com/Kristinimum/HealthCareNproj/assets/126536824/bae785b1-7fbc-41d2-ad14-bd888dd0a0af)

* Angel Chaidez- [Project Portfolio](https://medium.com/@angelomarchaidez) [LinkedIn](https://www.linkedin.com/in/angel-chaidez-23722645/)
* Corey Ducre- [Project Portfolio](https://medium.com/@corey-ducre) [LinkedIn](https://www.linkedin.com/in/corey-ducre/)
* Samuel Duncan- [Project Portfolio](https://medium.com/@samuel.p.duncan) [LinkedIn](https://www.linkedin.com/in/samuel-p-duncan/)
* James Flermeon- [Project Portfolio](https://medium.com/@james.flermoen) [LinkedIn](https://www.linkedin.com/in/jimflermoen/)
* Mel Foster- [Project Portfolio](https://medium.com/@mel.foster) [LinkedIn](https://www.linkedin.com/in/melissafoster08/)
* Courtney Harris- [Project Porfolio](https://medium.com/@csharrisjax) [LinkedIn](https://www.linkedin.com/in/cortneyshenel/)
* Kristin Maxwell-[Project Porfolio](https://medium.com/@kristinmaxwell43) [LinkedIn](https://www.linkedin.com/in/kristinmaxwell/)
* Jeremy Reid- [Project Porfolio](https://medium.com/@jeremyreid757) [LinkedIn](https://www.linkedin.com/in/jeremyreid757/)

**This project was completed by:** _Project Manager:_ Kristin Maxwell **along with POD2 members:** Angel Chaidez, Corey Ducre, Samuel Duncan, James Flermeon, Melissa Foster, Courtney Harris, and Jeremy Reid

**Documentation compiled and written by:**  Melissa Foster and Kristin Maxwell

**Images provided by:** Kristin Maxwell, Samuel Duncan, Corey Ducre, and Melissa Foster