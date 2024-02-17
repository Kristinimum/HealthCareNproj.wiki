**Workflow Overview:** The workflow for the HealthCare North website modernization project follows a structured process designed to ensure efficient development, testing, and deployment of changes to the website infrastructure. Below is an overview of the key steps in the workflow:
![MicrosoftTeams-image (1)](https://github.com/Kristinimum/HealthCareNproj/assets/126536824/0650723f-e0a8-41b3-8cb6-6d2d2f6ca8a7)


***


**Project Setup:** The project begins with the setup of the GitHub repository, where all code and configuration files for the website infrastructure will be stored. Collaborators are granted appropriate permissions to contribute to the project.

![GitHubFlow Diagram](https://github.com/Kristinimum/HealthCareNproj/assets/126536824/a9c4eb3a-7c6d-4731-afda-8d2e5df4cf94)

**Development Environment Setup:** Developers set up their local development environments by cloning the GitHub repository and installing necessary dependencies. They work on feature branches to implement changes and improvements to the website. 


Developers initiated local environments to with AWS Configuration following these steps: 
![MicrosoftTeams-image (2)](https://github.com/Kristinimum/HealthCareNproj/assets/126536824/2795642b-94bb-4f17-bb8a-90e4207f83bb)

![MicrosoftTeams-image (3)](https://github.com/Kristinimum/HealthCareNproj/assets/126536824/bdcab515-dc32-49a7-8dea-8cd61424f94f)


![MicrosoftTeams-image (4)](https://github.com/Kristinimum/HealthCareNproj/assets/126536824/5a889b81-7c86-45a3-a978-534624722ab1)
![MicrosoftTeams-image (5)](https://github.com/Kristinimum/HealthCareNproj/assets/126536824/faa9c157-1385-40c6-b28e-25ddef4c614c)


***

**Static S3 Website Configuration:** Once changes are implemented and tested locally, they are pushed to the development branch on GitHub. Configuration files for the static S3 website are updated to reflect these changes.


**CI/CD Pipeline Execution:** With changes pushed to the development branch, the CI/CD pipeline is triggered automatically. The pipeline, configured using AWS CodePipeline, retrieves the latest code from GitHub, runs automated tests, and deploys the changes to the development environment for further testing.


**Unit Testing:** As part of the CI/CD pipeline, unit tests are executed to ensure that critical elements of the website, such as key components and functionalities, are working as expected. Any failures are reported, allowing developers to address issues promptly.

**Manual Approval for Production Deployment:** Once changes are validated in the development environment, a manual approval step is triggered in the CI/CD pipeline before deployment to the production environment. This ensures that changes are reviewed and approved by stakeholders before going live.

**Deployment to Production:** Upon approval, changes are deployed to the production environment using the CI/CD pipeline. The website is updated with the latest changes, and users can access the updated content securely over HTTPS via AWS CloudFront.

**Monitoring and Maintenance**: Following deployment, the website is monitored for any issues or performance concerns. Regular maintenance tasks, such as updating dependencies or optimizing configurations, are performed to ensure the continued reliability and security of the website infrastructure.

By following this workflow, HealthCare North can effectively manage changes to their website infrastructure, ensure adherence to best practices, and maintain a reliable and secure communication channel for patients and stakeholders.