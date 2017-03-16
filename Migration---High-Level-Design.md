# !!! IN EARLY DRAFT !!! #


## Overview ##

The New Zealand Geographic Board Ngā Pou Taunaha o Aotearoa (NZGB) PostgreSQL database is a key component that allows the NZGB to manage official and unofficial place names. It keeps a record of decisions about names, events that have affected their status, identifies the physical locations associated with those names, and includes their story where available or known.

The NZGB Gazetteer database must be migrated from the old production server as this server is to be decommissioned. The server (Windows 2003) and PostgreSQL (8.4) instance on this server are well past end of life for vendor support. This can cause both operational and security support problems. 

The database has two main interfaces. 1) NZGB Gazetteer QGIS Plugin for maintaining the database base, 2) a [web application](http://www.linz.govt.nz/regulatory/place-names/find-name/new-zealand-gazetteer-official-geographic-names/new-zealand-gazetteer-search-place-names#zoom=0&lat=-41.14127&lon=172.5&layers=BTTT) where the data is published, displayed and made available to the public. This project concerns the migration of the NZGB Gazetteer Database to a new operating environment and the configuration of the interfaces. The migration will focus on DevOps methodology such as automated deployment and testing to ensure robustness in migration the process.

## Terminology ##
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
*  The LINZ’s **Spatial Solution Development Lifecycle** will be followed to ensure modern DevOps practises are employed. The rationale of this chosen method of implementation is focused on handing the NZGB team a quality, maintainable, database while using Data Services time most efficiently
*  The **data migration must be lossless and non-corrupting**. The data being migrated is of great national significance and it is of the upmost importance all migrated data is verified by **automated tests** to be complete and without any corruption. 
* The newly built database must be complete. The migration must be verified by means of **automated test** all all database objects (e.g. table, columns, sequences, indices, etc.) have been assembled and assembled correctly.
* **Current database access must be maintained**. The NZGB QGIS plugin and NZGB Place name web app must have the same level of access to the database as granted on the current server. Data Services will support the configuration of these applications. 
* **Users roles** must be migrated
* Once the new system is stood up, data must be **backed up at intervals agreed with the business owner (TBC)** 
* The entire system is **recoverable (Disaster Recovery) within a time as agree with the business owner (TBC)**. 
* The **migration must be of minimal disruption** to the NZGB Secretariat team and users
* Establishment of **development and test environments** must be straight forward **to support future development**.
* The entire provisioning, deployment and testing of the NZGB database **must be documented**. 
* CSV files **downloads from the webapp and LDS** will continue to operate as they did pre-migration.

## Constraints ##
* A number of large projects are occurring at same time as the proposed NZGB Gazetteer Database Migration. 
 * This includes the LDS migration project that requires the same Spatial Architect resource. This project will require ~ 5 days of the Spatial Architect time over March / April
 * No NZGB resources are available in March. However the NZGB resource are not expected to be required until April. 
 * The Primary NZGB user acceptance tester resource (the project will require ~2 days user testing) is not available in April. It has been communicated other NZGB staff can step in if user testing is required in the month of April. 


## Assumptions ##


## Risks ##

## Principles ## 

The target solution will follow agile, iterative processes and selected modern DevOps practices, such as automated provisioning, deployment and testing.

## Architectural View ##

### Current Operating Model ###

The NZGB database is currently operating on a datacom server (Windows 2003) with PostgreSQL (8.4) installed. 

Any deployment using the current state involves a lot of manual steps executed by the administrator. See Below
 

current-state
[[https://github.com/linz/gazetteer/blob/1-deployment/deployment/doc/Migration_Curr_state.png]]
Diagram: Current state of NZGB Database Deployment. Note; the many manual steps as illustrated by the system administrator.


### Future Operating Model ###

The future state is to follow modern DevOps practises such as employing tools for automated deployment and testing. This will mean Data Service can be far more confident in the product, recover from disaster rapidly and perform future migration with ease.  

This will see a process that will run an entire migration with a single command. An automation tool will orchestrate the provisioning of an operating environment, deployment of database and verification of the system.

#### Backup and Disaster Recovery ####
A process for taking and storing back ups for recovery will be developed and deployed as part of the migration.  

The recovery point objective (RPO) and  Recovery Time Objective (RTO) metrics will be established in the detailed  deign phase once data volumes are understood.

### Risk ###

#### Data lose ####
##### Risk Mitigation #####

Orchestration Risk

### Security ###
### Roles and Responsibilities ###
| Role                         |                                 |
| -----------------------------|---------------------------------|
| Technical lead               | Ivan Mincik (Spatial Architect) |   
| Automation                   | Simon Planzer (Spatial Analyst) |
| Documentation                | Simon Planzer (Spatial Analyst) |         
| User Acceptance              | NZGB Resource                   |



## Target Minimal Viable Product ##


## Cost Estimate ##