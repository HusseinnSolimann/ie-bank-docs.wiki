# 1.0 Introduction
## Product Description:

The following document is the IE Bank Corp. Software Requirements Specifications (SRS). The fundamental needs, limitations, and specifications for the creation and implementation of the bank system are described in this paper. Here, I provide a thorough rundown of all the essential elements and features of the software ecosystem.

I work at IE Bank Corp. in the IT development division, and I have been tasked by my IT director to continue developing the bank account management system. Our company's business analysts have asked the IT director to add additional functionality and put the web application in a User Acceptance Testing (UAT) environment so they may test it out before it goes live. The prior individual generated a schematic that shows the present condition of the program, which the IT director has also given me, but with inadequate documentation:

## 


# 2.0 Constraints

### Requirements for the Project

This project mandates the deployment of the application on Microsoft Azure, following Azure's best practices for cloud-native applications. Version control will be conducted through GitHub, with GitHub Actions managing continuous integration and deployment according to GitHub's recommended workflow. The budget is indirectly linked to the Azure service tier provided by the course instructor, which comes with resource and capability limitations affecting the application's design and scalability.

The project has a firm deadline of October 15, 2023, at 11:59 pm, imposing time limitations on all development phases, such as deployment, testing, and documentation. An extension is possible if access to Azure services for students is delayed.


### Compulsory Development Tools

* Vue CLI for frontend development, which provides a development server and build tools.
* GitHub for version control and team collaboration.
* GitHub Actions for automating testing and deployment.
* Flask as the web framework for creating the backend API.
* Azure for hosting the application and database.


### Preferred Programming Languages and Frameworks

* Python, specifically the Flask framework, for backend development to manage API requests and business logic.
* Vue.js for the frontend, with a focus on user interface and experience.
* PostgreSQL as the relational database management system for persistent data storage.


### Security Considerations

While specific security requirements are not defined, the project anticipates the implementation of basic security measures such as HTTPS encryption for data in transit and secure data storage for sensitive information in future iterations.

Currently, there are no specific policies or regulations to adhere to, but the development process will strive to align with industry best practices for software development and cloud deployment. In summary, the project requirements encompass various restrictions, including architectural, time, budget, and technological constraints that the development team must consider during application design and implementation.

While specific risks have not been identified, there is a general concern about exceeding resource limits within the Azure service tier, potentially leading to extra costs or reduced application performance.


# 3.0 General System Description

## System


## System Architecture design


## Release strategy & environments design