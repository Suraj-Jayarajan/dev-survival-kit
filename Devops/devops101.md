# Devops

Devops is a process of improving the application delivery by ensuring
- Automation: Reducing manual effort by automating processes.
- Quality: Maintaining high standards in the code and the application.
- Continuous Monitoring (or Observability): Ensuring that if issues occur or if quality drops, the system reports it back.
- Continuous Testing: Integrating testing into the delivery cycle to ensure the process remains efficient and reliable.

#### Why Devops?

**Before Devops (10 years)**
Devlopers --> [Store build files on a FTP server] --> System/Server Administrator  --> [Deploys to a development server] --> Tester --> (Approves) 
                                                                                                                                            |
.-------------------------------------------------------------------------------------------------------------------------------------------'
|
 --> Build And Release Engginere (BRE) --> [Deploy to Staging/Pre Prod server] --> Customer --> Appoves Pre Prod --> BRE --> [Deploys to Prod Server] --> Customer

Devops evolved to improve the process of delivery.


#### How to introduce yourself as Devops engg.
I am devops engg from last 5 years, before that I was a php/python developer.
In the organizations I work I take care of Automation, I ensure that there is quality of code we maintain, I ensure that we ar monitoring the application and I have automated testing to the devops lifecycle.

## SDLC: Software Development Lifecycle
Set of standards followed by the industry for software developement.
Phases:
1. Design
2. Develop
3. Test

## Example Company
- ECommerce Application

                   [Planning]
                   /        \
              [Deploy]     [Defining]
                  |          |
            [Testing]       [Designing]
                   \        /
                   [Building]

- **Planning**
    - Planning and requirement gathering
      - Done by Business analysts, CTO's etc
- **Defining**
    - define in terms of documents
        - Software Requirement Secification Documentation
- **Designing**
    - Architech
      - HLD
      - LLD
- **Building**
    - Devs push to git repository
- **Testing**
    - QA tests in dev server
- **Deployemnet**
    - Push to production/ show to customer

> **Note:** Devops engg. job is to ensure that the Building, Testing and Deployemnt phases are follwed in an automated way
> so that increase efficiency.


## Roles in a Company
- Business Analyst (BA)  - Interacts with customers, Sales, marketing to gather requirements, create a Business Requirements Document (BRD)
- Product Manager (PM) - Reads BRD and interacts with the BA to prioritize and modify BRD according to the Project and Capabilites of the Team
- Product Owner (PO) - Takes the requriements from the PM and breaks it down to Actionable Items called "Epics"
- Software Architect - Prepare LLD and HLD
- Developers - develop. if they require Infra, docker , Git, k8 etc pass the requiement to DevOps Engg.
- QE Engineers - Tests Develpers stories
- DBA - Maintain Database
- DevOps Engineers: Coordinate with developers, QE, DBA to ensure that the code is built Ci/CD pipelines
- Release Mangers (Optional) - Manages Release
- SRE - Ensure uptime, performance and reliability Post releas
- Techical Writers - Create documentation for the software, API's etc