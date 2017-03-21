# !!! IN DRAFT !!! #


## Overview ##

The New Zealand Geographic Board Ngā Pou Taunaha o Aotearoa (NZGB) PostgreSQL database is a key component that allows the NZGB to manage official and unofficial place names. It keeps a record of decisions about names, events that have affected their status, identifies the physical locations associated with those names, and includes their story where available or known.

The NZGB Gazetteer database must be migrated from the old production server as this server is to be decommissioned. The server (Windows 2003) and PostgreSQL (8.4) instance on this server are well past end of life for vendor support. This can cause both operational and security support problems. 

The database has two main interfaces. 1) NZGB Gazetteer QGIS Plugin for maintaining the database, 2) a [web application](http://www.linz.govt.nz/regulatory/place-names/find-name/new-zealand-gazetteer-official-geographic-names/new-zealand-gazetteer-search-place-names#zoom=0&lat=-41.14127&lon=172.5&layers=BTTT) where the data is published, displayed and made available to the public. This project concerns the migration of the NZGB Gazetteer Database to a new operating environment and the configuration of the interfaces. The migration will focus on DevOps methodology such as automated deployment and testing to ensure robustness in the migration process.

## Terminology ##
* Demilitarized Zone (DMZ): separate sub-network that contains and exposes an organization's external-facing services to a usually larger and untrusted network, usually the Internet for the purpose of security risks mitigation
* DevOps: combination of cultural philosophies, practices, and tools that increases an organisation’s ability to deliver applications and services delivery at high velocity and quality
* Land Information New Zealand (LINZ): (Māori: Toitū Te Whenua) is the public service department of New Zealand charged with geographical information and surveying functions as well as handling land titles, and managing Crown land and property
* LINZ Data Service (LDS): LINZ web data publishing service
* Recovery Point Objective (RPO): The age of files that must be recovered from backup storage for normal operations to resume if a computer, system, or network goes down as a result of a hardware, program, or communications failure
* Recovery Time Objective (RTO): The targeted duration of time and a service level within which a business process must be restored after a disaster (or disruption) in order to avoid unacceptable consequences associated with a break in business continuity.


## Roles ##

* Datacom (DC): New Zealand based company contracted as LINZ main IT services vendor
* LINZ Data Services Group (DS): LINZ business group responsible for managing and providing support to Data Publishing Pipelines and steering LDS operations and supporting contracts. LINZ's Agency LDS Owner and Agency LDS Administrator roles belongs to this group
* New Zealand Geographic Board Ngā Pou Taunaha o Aotearoa (NZGB):  New Zealand’s national place naming authority responsible for official place names in New Zealand, its offshore islands and continental shelf, and the Ross Dependency of Antarctica.

## Requirements ##
*  LINZ’s [Spatial Solution Development Lifecycle framework](https://github.com/linz/data-services-upgrade/wiki/Spatial-Solutions-Framework) is to be followed to ensure modern DevOps practises are employed and ensure a robust project management framework. The rationale of this chosen method of implementation is focused on handing the NZGB team a quality, maintainable, database while using Data Services time most efficiently
*  The **data migration must be lossless and non-corrupting**. The data being migrated is of great national significance and it is of the upmost importance all migrated data is verified by **automated tests** to be complete and without any corruption. 
* The newly built **database must be complete**. The migration must be verified by means of **automated test** and confirm all database objects (e.g. table, columns, sequences, indices, etc.) have been assembled and assembled correctly.
* **Current database access must be maintained**. The NZGB QGIS plugin and NZGB Place name web app must have the same level of access to the database as granted on the current server. Data Services will support the **configuration of interfaces**. 
* **Users roles** must be migrated
* Once the new system is stood up, data must be **backed up at intervals agreed with the business owner (TBC)** 
* The entire system is **recoverable (Disaster Recovery) within a time as agree with the business owner (TBC)**. 
* The **migration must be of minimal disruption** to the NZGB Secretariat team and users
* Establishment of **development and test environments** must be straight forward **to support future development**.
* The entire provisioning, deployment and testing of the NZGB database **must be documented**. 
* CSV files **downloads from the webapp and LDS** will continue to operate as they did pre-migration.

## Constraints ##
A number of large projects are occurring at same time as the proposed NZGB Gazetteer Database Migration that have potential to limit available human resources. 
 * This includes the LDS migration project that requires the same Spatial Architect resource. The NZGB Gazetteer database migration project will require ~ 5 days of the Spatial Architect time over March / April
 * No NZGB resources are available in March. However, the NZGB resource are not expected to be required until April. 
 * The Primary NZGB user acceptance tester resource (the project will require ~2 days user testing) is not available in April. It has been communicated other NZGB staff can step in if user testing is required in the month of April. 
Provisioning scripts on DC hardware will most have to be run by DC staff. This will most likely follow the usual DC waiting times

## Assumptions ##
It is assumed that Datacom is keen to support modern Devops provisioning and deployment.

## Principles ## 

The target solution will follow agile, iterative processes and selected modern DevOps practices, such as automated provisioning, deployment and testing.

## Architectural View ##

### Current Operating Model ###

The NZGB database is currently operating on a datacom server (Windows 2003) with PostgreSQL (8.4) installed. As typical with LINZ's current state, the NZGB database is deployed into an existing databases cluster on this server. 

Any deployment using the current state involves a lot of manual steps executed by the administrator, see Below
 

[[https://github.com/linz/gazetteer/blob/1-deployment/deployment/doc/Migration_Curr_state.png]]
Diagram: Current state of NZGB Database deployment. Note; the many manual steps as illustrated by the system administrator. Also note; there is no step included for provisioning as current LINZ databases are typically installed into existing database clusters

#### Current Operating Model Botheration ####
Database deployment and data migration is far more complex than need be. Below are issues with the current operating model

**Botheration:**
* **Time / Effort:** Current Migration requires a large effort and over sight from the system administrator. 
* **Orchestration**: As each step is initiated by the administrator there is high orchestration risk whereby migration steps may not be performed in order resulting in a failed migration. Each failed migration exasperates the above botheration.
* **System Verification:** The current migration process does not include test automation. This leads to a product of which the state can not be easily verified. 
* **Development:** Without having an easy to install NZGB Gazetteer Database, further development of the database and its interfaces as well as subsequent testing is much more difficult as manual installs do not integrate with modern development practises and tools. 

### Future Operating Model ###

The future state is to follow modern DevOps practices including the employment of orchestration tools for automated deployment and testing. This will mean Data Service can be far more confident in the product, recover from disaster rapidly and perform future migrations with ease and without ambiguity.  

Automated testing will be applied where possible. Automated testing will verify the state of the database, completeness and quality of migrated data. Automated tests will be run at high frequency through out the development of the product via Continuous Integration tools.  

The final product will see a process that will run an entire migration with a minimal user input commands (ideally one, but no more than three) and report on the state of the migrated product.

#### Backup and Disaster Recovery ####
A process for taking and storing back ups for recovery will be developed and deployed as part of the migration.  

The recovery point objective (RPO) and  Recovery Time Objective (RTO) metrics will be established in the detailed  design phase once data volumes are understood. 

#### Supporting Future Development ####
While this project is to only develop a process to migrate the NZGB Gazetteer database and data, the product will have the benefit of making future development more straight forward and robust. This is as the new process for development will allow for quick, simple deployment and the integration with modern DevOps tools such as (CI)

## Risk ##

### Data Loss Risk ###
There is risk that during migration data could be lost.

#### Risk Mitigation ####
Automated data migration tests will be performed to grantee completeness

### Extended Downtime Risk ###
The database is an important tool of the NZGB. Prolonged down time will impact on their ability to undertake there statuary obligations. 

#### Risk Mitigation ####
By employing modern DevOps practises, the database can easily be assembled, data migrated, have the state verified and then be destroyed. This process can be performed many times over with the current production database continuing its operation. Therefore not until Data Services has thoroughly tested the process will the NZGB be asked to cease interaction with the current database while the migration occurs and the interfaces are reconfigured to use this new database. It is expected to take a few hours to migrate however the service will be down for 1-2 days while user acceptance testing is undertaken. 

### Target Application Parameterisation Risks ###
If the target application changes during migration it could become incompatible with the migrated data.

#### Risk Mitigation ####
Automated tests will validate the database assembly

### Interference Configuration Risk ###
Failed interface configuration will see the QGIS plugin and or web application unable to communicate with the database. 

#### Risk Mitigation ####
Before the production / 'go live' migration is undertaken, test migrations will be performed that will included system configuration tests. 

### Orchestration Risk ###
If the migration steps are performed out of order there is a risk the migration will fail and a complete product will not be migrated.

#### Risk Mitigation ####
The migration will be conducted via an automated orchestration tool to ensure the steps are set in a immutable order. Automated tests will also evaluated and report on the success of the migration

### Reputation Risks ###
Data Services reputation for supporting such service could be damaged if expectations concerning communication, downtime, recovery, data completeness, data purity and system completeness is not meet. 

#### Risk Mitigation ####
Having in place and following the Spatial Solutions framework will go a long way towards managing expectations (e.g. proposals, designs and points of failure). Following modern DevOps practises will support the delivery of a robust product. 

### Compatibility Risks ###
The Target will be running a more modern version of PostgreSQL and PostGIS. This raises a risk that some functionality the NGZB database relies on may be no longer supported

#### Risk Mitigation ####
A proactive approach to migration will see the detailed design consider compatibility. Reactionary - Post migration automated tests will ensure the databases correct operation. 
 

## Security ##
Currently the web application's database has direct connectivity via the DMZ to the production database. This will most likely also be the case with the future state.

**IVAN, ANYTHING ELSE ???**

## Roles and Responsibilities ##
| Role                           |                                 |
| -------------------------------|---------------------------------|
| Technical lead                 | Ivan Mincik (Spatial Architect) |   
| Project Manager                | TO DO *???*                     |  
| Automation                     | Simon Planzer (Spatial Analyst) |
| Documentation                  | Simon Planzer (Spatial Analyst) |         
| User Acceptance                | NZGB Resource                   |
| Supplier of hardware resource  | Datacom                         |

## Cost Estimate ##
**??? I Am UNSURE What is required here**
A statement about DS contuing  to cover costs?
As JP has recently outlined - there are currently no funds provided by the NZGB to support such services.