
# Welcome to the documentation for the HealthCare North website modernization project. 

In this guide, we outline the workflow and best practices for transitioning HealthCare North's website infrastructure to a more cost-effective, efficient, and secure solution on Amazon Web Services (AWS).

**Background**: HealthCare North, a regional hospital, recently faced a significant challenge when their sole cloud engineer departed without leaving any documentation for their cloud environment. This departure left the hospital vulnerable, as their website, a critical channel for patient communication and information dissemination, was hosted on an expensive and high-maintenance traditional cloud server setup.

**Business Problem**: The absence of documentation and reliance on a single engineer led to increased operational costs, inefficiencies, and a lack of robust DevOps practices. Unplanned changes occasionally caused website issues, highlighting the need for a more reliable and cost-effective solution that aligns with best DevOps practices.

**Project Objective:** Our primary goal is to transition HealthCare North's website to a static S3 website on AWS, leveraging AWS services to reduce costs, improve efficiency, and enhance security. Additionally, we aim to establish sound DevOps practices, including a CI/CD pipeline, to ensure website reliability and performance.

This documentation provides a comprehensive guide to the project's workflow, from setting up the development environment to deploying changes to production. By following these guidelines, HealthCare North can achieve a more stable, secure, and scalable website infrastructure, ultimately improving patient communication and operational efficiency.

- [Workflow Overview](#section-1)
- [Best Practices: Infrastructure as Code (IaC)](#section-2)
- [Navigating Project Hurdles: Pod2 Documentation](#section-3)



***


## Workflow Overview
<a name="section-1"></a>

![MicrosoftTeams-image (6)](https://github.com/Kristinimum/HealthCareNproj/assets/126536824/138c6947-f197-41eb-8125-ab862a5c9a40)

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

![GitHubFlow Diagram](https://github.com/Kristinimum/HealthCareNproj/assets/126536824/a9c4eb3a-7c6d-4731-afda-8d2e5df4cf94)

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

Days 1-2 
Learned about merge requests, pull request templates, and using Trello and SCRUM cards as forms of communication.

**Permission Challenges**
Upon logging into the sandbox environment and enabling Multi-Factor Authentication (MFA), the process of creating access keys for utilization in VS Code to execute Terraform for resource provisioning within this account was initiated.



***
**This project was completed by:** _Project Manager:_ Kristin Maxwell **along with POD2 members:** Angel Chaidez, Corey Ducre, Samuel Duncan, James Flermeon, Melissa Foster, Courtney Harris, and Jeremy Reid
