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

The workflow for the HealthCare North website modernization project follows a structured process designed to ensure efficient development, testing, and deployment of changes to the website infrastructure. Below is an overview of the key steps in the workflow: 

**Project Setup:** The project begins with the setup of the GitHub repository, where all code and configuration files for the website infrastructure will be stored. Collaborators are granted appropriate permissions to contribute to the project.

**Development Environment Setup:** Developers set up their local development environments by cloning the GitHub repository and installing necessary dependencies. They work on feature branches to implement changes and improvements to the website.

Developers initiated local environments to with AWS Configuration following these steps provided in our - [Navigating Project Hurdles: Pod2 Documentation : Initial Day](#section-5)

**Static S3 Website Configuration:** Once changes are implemented and tested locally, they are pushed to the development branch on GitHub. Configuration files for the static S3 website are updated to reflect these changes.

**CI/CD Pipeline Execution:** With changes pushed to the development branch, the CI/CD pipeline is triggered automatically. The pipeline, configured using AWS CodePipeline, retrieves the latest code from GitHub, runs automated tests, and deploys the changes to the development environment for further testing.

**Unit Testing:** As part of the CI/CD pipeline, unit tests are executed to ensure that critical elements of the website, such as key components and functionalities, are working as expected. Any failures are reported, allowing developers to address issues promptly.

**Manual Approval for Production Deployment:** Once changes are validated in the development environment, a manual approval step is triggered in the CI/CD pipeline before deployment to the production environment. This ensures that changes are reviewed and approved by stakeholders before going live.

**Deployment to Production:** Upon approval, changes are deployed to the production environment using the CI/CD pipeline. The website is updated with the latest changes, and users can access the updated content securely over HTTPS via AWS CloudFront.

**Monitoring and Maintenance:** Following deployment, the website is monitored for any issues or performance concerns. Regular maintenance tasks, such as updating dependencies or optimizing configurations, are performed to ensure the continued reliability and security of the website infrastructure.

By following this workflow, HealthCare North can effectively manage changes to their website infrastructure, ensure adherence to best practices, and maintain a reliable and secure communication channel for patients and stakeholders.


***

## Best Practices: Infrastructure as Code (IaC)
<a name="section-2"></a>

_**Utilize Terraform:**_ Terraform for defining and provisioning infrastructure resources. This allows for version-controlled, reproducible infrastructure and facilitates easier management and scaling. Cost management is a benefit, by the fact that more precise control is over resources is allowed. Auditability is achieved because changes to the infrastructure are recorded. The risk of discrepancies between different environments is also reduced.

_**Use Git for version control and collaboration:**_ Ensure all changes to code, configurations, and infrastructure are tracked, reviewed, and documented in the GitHub repository. This also enables reverting to previous versions when needed, and furnishes a clear understanding of how the code has been revised. In Git, multiple developers are able to work on the same codebase concurrently.

![GitHubFlow Diagram_ed](https://github.com/Kristinimum/HealthCareNproj/assets/126536824/aedd1acd-66be-441b-a0cd-8145ed99fc64)

_**Adopt a branching strategy such as Gitflow:**_ Gitflow to manage development, testing, and deployment workflows effectively. Use feature branches for development, a development branch for integration and testing, and a master branch for production- ready code. The isolation of features into separate branches make it simpler to review and implement changes. Stability is achieved by the familiar branch structure, allowing the developers to speed up the work process. In the event a hot fix is needed, GitFlow also supports this feature.

* **Branching Strategy:**
As stated in the README, GitHub Flow is the branching strategy for this project. The main branch contains the production-ready code. Feature branches will be created and used for developing code. To create a new branch type, 'git checkout -b '. This will create a new branch and switch to the working branch to make code revisions. By creating a branch, you create a space to work without affecting the main branch. Once a Developer is ready to push code to the main branch, they will use a pull request and follow the pull request template in the text window on GitHub. The user will ask one of the other contributors to review the pull request. Once the other contributor confirms the new features are ready to be merged with the main branch, they will approve the pull request. The creator of the feature branch can then delete the feature branch and then confirm the main branch is up to date with 'git status'.

_**Implement a code review process:**_ For all changes to the codebase. Peer reviews help identify potential issues, improve code quality, and ensure adherence to coding standards and best practices. By doing this quality assurance is achieved. Continuous improvement is also accomplished by having areas in the code identified for improvement, having a positive impact on the overall codebase health.

_**Configure automated CI/CD pipelines using AWS CodePipeline:**_ To automate the build, test, and deployment process. Ensure that every code change triggers automated tests to maintain code quality and reliability. Continuous Integration (CI) is achieved by using AWS CodePipeline to automate the process of integrating code changes into a shared repository, in which developers can identify and correct integration flaws early. Continuous Deployment (CD) is actively implemented by the use of CodePipeline. With this service you are able to model, visualize, and automate the required steps to release
software to production.

_**Automate deployment:**_ to development and production environments using CI/CD pipelines. Deploy changes to development for testing and validation before promoting to production. This enforces risk mitigation by eliminating the chance of introducing issues or bugs that could impact end-users. With infrastructure monitoring, real-time visibility into the performance, status, and health of infrastructure components is provided. By monitoring important metrics, any incident can receive a prompt response so system performance and stability can be maintained.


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
It was determined that each user must update their credentials files by incorporating their new access keys and token with every session to facilitate the usage of Terraform. Consequently, users are required to input their updated access keys and token with each session to access the sandbox environment and employ Terraform through the CLI. As well we discovered that each user must update their credentials files by providing their new access keys and tokens at the start of each session to utilize Terraform. This entails passing in the new access keys and tokens every time a user accesses the sandbox and utilizes Terraform via the CLI. <a name="section-5"></a>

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

### **Project Update Day 2:**
One team member was unavailable for the duration of the project's future, necessitating the redistribution of tasks among the remaining team members. Despite this setback, we managed to complete 5 stories by the end of the day.

Additionally, while reviewing [existing Terraform documentation,](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/s3_bucket_website_configuration) it came to our attention that the standard **aws_s3_bucket resource** couldn't be utilized. Instead, we discovered that the **aws_s3_bucket_website_configuration** was the correct choice. 

### **Project Update Day 3:**
Customer took the initiative to update permissions, allowing us to view the permissions associated with our IAM Group. This update proved invaluable as it enabled us to double-check permissions, helping us differentiate between permission-related issues and other errors. Notably, certain policies remain set at the OU level, potentially contributing to hidden permission-related issues not apparent in the IAM Group policy. Furthermore, we realized the importance of utilizing VS Code whenever possible, as the Cloud9 IDE was not enabled in the sandbox environment.

Corey made an attempt to link our GitHub repository to CodePipeline through the console. However, when trying v2 for the Source Provider, an error was encountered.

![Corey Error](https://github.com/Kristinimum/HealthCareNproj/assets/126536824/337f5186-0d52-4727-b43a-e1ce105c1625)
**Error Resolution:** Discovered that trying GitHub v1 first might be a viable approach to evaluate its functionality.

### **Project Update Day 4:**
Unfortunately, a team member notified our shift lead they would no longer be available for the duration of the project's future. However, there wasn't a need to redistribute assignments, due to lack of follow through on their part. Additionally, it is imperative to note that after configuring Multi-Factor Authentication (MFA) for our users, it is essential to log out of the console, log back in, and proceed with configuring the Command Line Interface (CLI).

During our exploration Angel, encountered the challenge of testing the test index.html file by directly pasting the URL into a browser. Instead of rendering as a webpage within the browser window, the file would download. However, running the command **curl <s3-domain>** continued to display the contents of the test index.html file.
**Group IAM Policy**
![IAM Group Policy](https://github.com/Kristinimum/HealthCareNproj/assets/126536824/ed9afc82-187b-438c-9f86-95899b65b7d8)

**Discovered Error** in Policy; _**Resolved**_ by including: "Action": [    	"cloudfront:TagResource"	],

![Updated Policy](https://github.com/Kristinimum/HealthCareNproj/assets/126536824/07357b3c-c911-4321-b3d8-91a467383b64)

_**Throughout this process,**_ we gained insights suggesting that prioritizing the establishment of a functional S3 Static website before implementing a CloudFront distribution would be a more effective strategy. This recommendation was provided by Sam.

**Story 6** involved configuring a Terraform setup for an S3 Bucket in the development environment. Despite its creation, the functionality was compromised.

During discussions between Sam and Angel, it was suggested that the issue might be related to Access Control Lists (ACLs). While ACLs are typically not enabled when building resources in the console, the **aws_s3_bucket_website_configuration** resource in Terraform defaults to enabling ACLs. This hypothesis was tested by initially running the Terraform configuration with only the bucket and objects, confirming that the default "Block public access" setting was still active. Subsequently, the configuration was re-run with the inclusion of **aws_s3_bucket_website_configuration**, leading to speculation regarding a potential conflict between ACLs and the bucket policy.

Angel, drawing from previous experience with functional S3 code from another project, contributed to the troubleshooting process.

Sam's investigation revealed that, before applying the aws_s3_bucket_public_access_block resource with appropriate arguments, attempting to access the site URL in a browser resulted in a **"403 Access" error**. However, upon applying this resource block to the configuration, pasting the URL in the browser prompted a download instead of opening the site. Despite mirroring the settings of a static website created via the console, the one built using Terraform failed to open. Sam emphasized the critical importance of resolving this issue, as the inability to open the site in a browser overshadowed other considerations.

**_This experience underscores the significance of prioritizing key stories to pinpoint areas requiring focused attention._**

While Sam & Angel continued to set up the foundation to our project, fellow team members Courtney & Jim worked on accessing the the index.html file from the Customer's EC2 via the SSM. _**An Error occurred:**_  
![error for SSM](https://github.com/Kristinimum/HealthCareNproj/assets/126536824/dc57e73a-c96e-40d2-9006-84dc3e525ff0)
**Resolved:** by a refresh of the console and access was achieved. 

The next challenge regarding the index.html file surrounding identifying the correct path in our Terraform code & S3. _(Resolved on Day 5)_ 

To conclude our fourth day, with the deadline approaching, it was decided to reach out to our mentor to inform them of the progress so far, and update them with roadblocks that played a pertinent part in the delay.

### **Project Update Day 5:**
_**Mentor responded:**_

![Response from Customer](https://github.com/Kristinimum/HealthCareNproj/assets/126536824/47866a9e-3733-4f93-99c8-2f9016aa891f)

Sam expressed frustration with HashiCorp's documentation practices, highlighting the deprecated website attribute and its replacement with an independent resource block. This transition appears to conflict with AWS's static website hosting provisions, resulting in a **403 access denied error** in the browser, albeit an improvement from the previous behavior of attempting to download the .html file. Despite successful deployment, accessing the site's true URL remains problematic. Sam exhaustively explored various configurations, including bucket policies, ACLs, and public access block configurations, to no avail. Subsequently, Sam shared his s3.tf file with Troy for further examination and troubleshooting.

In response, our mentor suggested adding the **getobject action** to the bucket policy and setting the **content_type** attribute to "text/html" in the **aws_s3_object** resource. Upon realizing the oversight, Angel acknowledged the need for **GetObject** in the original setup but mistakenly deleted other necessary actions.

To conclude our fifth day working on the Website Modernization Project for HealthCare North, during a collaborative discussion that evening, 5 team members, comprising the majority of the remaining 8, convened to address the project's timeline. Following a consensus, it was collectively agreed upon to request a one-week extension. Corey proposed the exploration of additional modules he had identified, anticipating their potential alignment with our project requirements to expedite the completion of several remaining stories. Subsequently, the decision was communicated to the remaining 3 team members.
![Email to Customer](https://github.com/Kristinimum/HealthCareNproj/assets/126536824/e8ed7f18-00a9-48cb-91ef-f381e8e97c83)

### **Project Update Day 6:**
A reminder was issued to utilize SCRUM cards, which were initially employed by the team for approximately one day.

Despite this reminder, several team members continued to face challenges with MFA tokens. In response, Sam created instructional images and provided clarification: Terraform operates using the default configuration profile. Working under a temporary profile renders Terraform ineffective for creating resources in the account. To address this, one could potentially change the default profile to the temporary one (not recommended). Alternatively, and as Sam personally recommended, one could modify the credentials in the default profile to the session credentials for the sandbox account. However, it is crucial to ensure that access keys for the personal account are stored elsewhere beforehand, enabling the reversion of the default profile to the personal account later on.

Furthermore, Mel and Sam reviewed the file organization for the **unit_test.py** file. Through testing, they determined that the **unit_test.py** file needed to be placed in the files folder alongside the 'www' files within the Terraform file structure.

![unit test](https://github.com/Kristinimum/HealthCareNproj/assets/126536824/28c01e96-62f9-4db9-b957-7a2d10f8fe7b)

The bucket policy underwent revision to designate the Cloudfront service as the principal, ensuring that end-users no longer accessed the bucket directly. Additionally, all configurations were restructured into modules to facilitate seamless integration with CodePipeline modules. 
Several team members, including Mel, Sam, and Angel, collaborated on enhancing the functionality of the **unit_test.py** file to ensure proper traversal.

Angel outlined the objectives as follows:

1. Traverse and locate the index.html file.
2. Validate that the title of the website meets our criteria.
3. Matches our criteria.

Sam affirmed the objectives, emphasizing the need to ensure that any modifications to the **index.html** file are accurately detected. He noted that the previous implementation consistently returned a positive result regardless of changes made. Angel elaborated on the process, explaining that the operating system facilitated the search and traversal. Once inside the index.html file, comparisons were made against the predefined criteria.

![adding the traverse](https://github.com/Kristinimum/HealthCareNproj/assets/126536824/46453767-d15a-4260-8588-b9e02fdf5255)

Wrapping up our sixth day we clarified that if you logged out or closed the terminal session previously, your access keys from earlier may no longer be valid. In such cases, you would need to repeat the process to obtain new access keys and tokens. We also received a response from the Customer allowing us to have an extension. With this knowledge in hand, our team regrouped and reassigned tasks for the team members with availability to work towards completion.  

### **Project Update Day 7:**
With our foundation built, we were left with a team member working on the core section surrounding CodePipeline. Corey encountered an issue with Terraform attempting to create new roles and policies. The errors he encountered indicated** access denied issues while creating IAM roles and policies for the CodePipelineServiceRole.**

![Corey Error on Saturday](https://github.com/Kristinimum/HealthCareNproj/assets/126536824/4776a34e-c777-4afb-a40d-228e6f30f640)

Our mentor provided guidance, noting that the code was configured to create roles instead of using existing ones. He suggested either hardcoding the ARNs or using a data block. He also advised Corey that there was no need to import roles and recommended using the **role_arn** argument when creating **CodePipeline resources**.

Meanwhile, Sam proposed a plan for transitioning from the development to production environment in response to Jeremy's interest in working on story 12. The plan involved renaming the Terraform folder to **"Terraform-dev"** and creating a new folder for **"Terraform-prod."** All contents of the dev folder were to be copied to the prod folder, with the exception of the lock file. Additionally, Sam recommended manually creating a new S3 bucket and DynamoDB table for storing tfstate files in the sandbox account console, as attempting this with Terraform proved inefficient. He outlined specific changes needed in the production configuration, including updating backend blocks and bucket names. Once successful in the sandbox, a pull request was to be submitted to add these changes to the GitHub repo.

### **Project Update Day 8:** 
Corey continued to encounter issues with IAM roles. Our mentor identified that the permissions error was related to assuming the role and suggested that CodePipeline should be assuming the role, not the user. He recommended commenting out the role assumption in the provider block and testing again. Corey persisted in encountering the same error despite various attempts to resolve it. 

### **Project Update Day 9:** 

Corey sought additional assistance with unresolved errors. He discovered the need to make modifications to the pipeline **role_arn**, and after encountering a constraint related to the length of a map in my stage 1:

![Creating Codepipeline](https://github.com/Kristinimum/HealthCareNproj/assets/126536824/f0113062-cfd0-4940-9921-2b21e582f34b)
![Error Codepipeline](https://github.com/Kristinimum/HealthCareNproj/assets/126536824/87260bf5-2f6e-4de3-8770-63ed27d2894f)

This error occurred in the file **codepipeline_cp.tf** at line 1, within the resource "aws_codepipeline" "Pod2_HCN_Pipeline".
![Error Codepipeline_Creating](https://github.com/Kristinimum/HealthCareNproj/assets/126536824/a9ed8b24-16ce-43d4-893f-70bc070bf3ee)
This is the point at which we discovered that version 1 is deprecated in Terraform, despite being available in the console, and our mentor set up a meeting with Corey and Sam to troubleshoot as a group. 

**_Key Snippets of trial/errors/resolution from collaboration:_**

* The process involves transitioning output from the S3 module to input into the CodePipeline module. This approach allows flexibility as the bucket name may not be known until its creation. Typically, variables are not set in the** main.tf** module file.

* Our mentor instructed Corey to remove variables below the module-codepipeline in the main.tf file, streamlining the CodePipeline to meet minimal version requirements, which include the pipeline name and role_arn. As our code pipeline requires only two stages—deploy and build—to deploy the **index.html** from the repository, Terraform apply or plan stages are unnecessary.

* Key components include defining the deploy stage with considerations for GitHub versions and specifying the version run in the CodePipeline configuration file. The provider is identified as **CodeStarSourceConnection**, and critical details such as the source address for the **index.html** file and the S3 bucket configuration are delineated in the **dev-app.tfvars** file.

* The bare minimum pipeline involves pulling code from the source, zipping up index.html and error.html, and deploying them to the S3 bucket across two stages. Documentation clarity was sought regarding the provider, eventually determining it to be S3 with AWS as the owner.

* Special attention is required when integrating CodeStar values with GitHub, and running the Terraform plan command is essential to validate the configuration.

![Summary Image 1](https://github.com/Kristinimum/HealthCareNproj/assets/126536824/0bed47cc-9278-4737-a9e8-2397631a3885)
* Received an error once running **apply** command
![Error running apply](https://github.com/Kristinimum/HealthCareNproj/assets/126536824/b1692fb1-8def-4660-9357-1017f56f99e4)
* Error: No default variable in default value of variables_cp.tf file.
![variable](https://github.com/Kristinimum/HealthCareNproj/assets/126536824/f78b9849-a376-41b2-91d6-eb3d5c4756b5)
* Implemented passing the CodeStar variable into the child module to assess functionality without transmitting it to the GitHub repository. To execute, utilize the following command: **terraform apply -var-file=”dev-app.tfvars” -var=”createdBy=c_ducre”**
![Summary Image 4](https://github.com/Kristinimum/HealthCareNproj/assets/126536824/07e90038-fcec-4218-837e-67338c634a36)








**Key Suggestions to move forward with the project:**

* It is recommended to save the current code in a separate local file as a precautionary measure.
* Transfer all variables from the tfvars file to the variables file within your codepipeline module, excluding the codestar credentials variable.
* Continue troubleshooting the correct method for passing the codestar credentials variable.
* Once the variables have been adjusted, consider removing the arn role from the codepipeline_cp.tf file and add a comment indicating that it will be included in the tfvars file. This allows for pushing the changes to GitHub, enabling team members to test the tfvars approach in their local environments.

The overall meeting highlighted the complexity of collaborative coding, requiring the provision of codepipeline arn in multiple files, alongside codestar connector credentials in both .tfvars and variables_cp.tf files. 
![Terraform apply command](https://github.com/Kristinimum/HealthCareNproj/assets/126536824/6b772301-9dec-4c40-b36d-7c387d06ad3a)

### **Project Update Day 10:** 

Upon consultation with the customer, the question was posed: "At this juncture, what constitutes the minimum viable product required by the customer?" This inquiry aimed to align project timelines with the availability of team members actively engaged in project tasks, who are currently prioritizing project commitments over other pursuits such as job searching or personal responsibilities.

The customer's response outlined the minimum viable product as follows: "At a bare minimum, the CloudFront component can be omitted. The primary focus should be on establishing a pipeline with a build phase that deploys to the main S3 bucket. This deployment process could involve either directing the deployment to the development bucket for visual inspection followed by manual approval for the production bucket, or integrating a build phase that includes testing before pushing to the production bucket."

Amidst these discussions, Corey diligently continued to refine his portion of Terraform codes, ensuring alignment with the project requirements and customer expectations. Meanwhile, Mel and Kristin proactively gathered troubleshooting insights from Teams discussions, preparing to incorporate them into the Wiki Documentation to facilitate knowledge sharing and enhance project collaboration.

Following the customer's guidance, it is imperative for team members to assess their availability and commit to realistic project goals aligned with the identified minimum requirements. Each team member is encouraged to consider their available "real spare time" for the project and communicate their perspectives on achievable objectives. This collective reflection will inform the team's decision-making process and enable the establishment of realistic project priorities moving forward.

### **Project Update Day 11:** 
We temporarily halted the EC2 instance at the behest of the customer, performing the action manually via the console. Corey is meticulously allocating his personal time to refine the code, with Samuel offering assistance as required. Concurrently, Kristin, Mel, are actively finalizing all documentation tasks up to the point of completed stories. Mel reached out to Jeremy to collaborate on improving the content for the Best Practices section, as unforeseen timing constraints emerged, preventing his continued support in aiding Corey.

### **Project Update Day 12:** 
We are presently engaged in updating the CodePipeline Terraform code. Team members are actively reviewing their respective portions and working towards ensuring the pipeline functions as expected.

### **Project Update Day 13:** 
[NEED UPDATE]

***
## Follow Contributors
<a name="section-4"></a>

![Follow Us_ed3](https://github.com/Kristinimum/HealthCareNproj/assets/126536824/bae785b1-7fbc-41d2-ad14-bd888dd0a0af)

* Angel Chaidez- [Project Portfolio](https://medium.com/@angelomarchaidez) [LinkedIn](https://www.linkedin.com/in/angel-chaidez-23722645/) [GitHub](https://github.com/AngelChaidez)
* Corey Ducre- [Project Portfolio](https://medium.com/@corey-ducre) [LinkedIn](https://www.linkedin.com/in/corey-ducre/) [GitHub](https://github.com/Xabiere-Designs)
* Samuel Duncan- [Project Portfolio](https://medium.com/@samuel.p.duncan) [LinkedIn](https://www.linkedin.com/in/samuel-p-duncan/) [GitHub](https://github.com/DuncanB112P)
* James Flermeon- [Project Portfolio](https://medium.com/@james.flermoen) [LinkedIn](https://www.linkedin.com/in/jimflermoen/)
* Melissa (Mel) Foster- [Project Portfolio](https://medium.com/@mel.foster) [LinkedIn](https://www.linkedin.com/in/melissafoster08/) [GitHub](https://github.com/mel-foster)
* Courtney Harris- [Project Porfolio](https://medium.com/@csharrisjax) [LinkedIn](https://www.linkedin.com/in/cortneyshenel/) [GitHub](https://github.com/csharrisjax)
* Kristin Maxwell-[Project Porfolio](https://medium.com/@kristinmaxwell43) [LinkedIn](https://www.linkedin.com/in/kristinmaxwell/)
* Jeremy Reid- [Project Porfolio](https://medium.com/@jeremyreid757) [LinkedIn](https://www.linkedin.com/in/jeremyreid757/)

**This project was completed by:** Project Manager: Kristin Maxwell **along with POD2 members:** Angel Chaidez, Corey Ducre, Samuel Duncan, James Flermeon, Melissa Foster, Courtney Harris, and Jeremy Reid

**Documentation compiled and written by:**  Melissa Foster, Kristin Maxwell, and Jeremy Reid

**Images provided by:** Kristin Maxwell, Samuel Duncan, Corey Ducre, and edited by: Melissa Foster