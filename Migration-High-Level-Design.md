**Author:**
* Ivan Mincik, <imincik@linz.govt.nz>, Spatial IT Solutions Architect, Data
  Services
* Simon Planzer, <splanzer@linz.govt.nz>, Spatial Analyst, Data Services

**Date:** TODO

**TODO:** solve all TODO notes in text below and remove this note

# Introduction
## Overview
### Terminology
* **Demilitarized Zone (DMZ):** separate sub-network that contains and exposes an
  organization's external-facing services to a usually larger and untrusted
  network, usually the Internet for the purpose of security risks mitigation
* **DevOps:** combination of cultural philosophies, practices, and tools that
  increases an organisation’s ability to deliver applications and services
  delivery at high velocity and quality
* **Land Information New Zealand (LINZ):** (Māori: Toitū Te Whenua) is the
  public service department of New Zealand charged with geographical information
  and surveying functions as well as handling land titles, and managing Crown
  land and property
* **RACI Matrix:** responsibility assignment matrix, describes the participation
  by various roles in completing tasks or deliverables for a project or business
  process. RACI coding: R - responsible, A - assist, C - consulted, I - informed
* **Recovery Point Objective (RPO):** The age of files that must be recovered
  from backup storage for normal operations to resume if a computer, system, or
  network goes down as a result of a hardware, program, or communications
  failure
* **Recovery Time Objective (RTO):** The targeted duration of time and a service
  level within which a business process must be restored after a disaster
  (or disruption) in order to avoid unacceptable consequences associated with a
  break in business continuity.

### Roles
* **Datacom (DC):** New Zealand based company contracted as LINZ main IT
  services vendor
* **LINZ Data Services Group (DS):** LINZ business group responsible for
  managing and providing support to Data Publishing Pipelines and steering LDS
  operations and supporting contracts.
* **New Zealand Geographic Board Ngā Pou Taunaha o Aotearoa (NZGB):** New
  Zealand’s national place naming authority responsible for official place names
  in New Zealand, its offshore islands and continental shelf, and the Ross
  Dependency of Antarctica.

### Gazetteer
The New Zealand Geographic Board Ngā Pou Taunaha o Aotearoa (NZGB) Gazetteer is
a system which allows the NZGB to manage official and unofficial New Zealand
place names. It keeps a record of decisions about names, events that have
affected their status, identifies the physical locations associated with those
names, and includes their story where available or known.

### Epic Story
The NZGB Gazetteer Database is key Gazetteer storage component which must be
migrated from the old production server as this server is to be decommissioned.
The server (Windows 2003) and PostgreSQL (8.4) instance on this server are well
past end of life for vendor support. This can cause both operational and
security support problems.

This project concerns the migration of the NZGB Gazetteer Database to a new
operating environment and maintained by modern DevOps methodologies such as
automated deployment and testing to ensure robustness in the migration process,
maintenance and future development.

## Requirements
* The **data migration must be lossless and non-corrupting**. The data being
  migrated is of great national significance and it is of the upmost importance
  all migrated data is verified by **automated tests** to be complete and
  without any corruption.
* The newly built **database must be complete**. The migration must be verified
  by means of **aut`omated test** and confirm all database objects (e.g. table,
  columns, sequences, indexes, user roles, etc.) have been assembled and
  assembled correctly.
* **Database access for NZGB QGIS Plugin and NZGB Place Names Web Application
  must be preserved**.
* Once the new system is stood up, data must be **backed up at intervals agreed
  with the business owner**.
* The entire system is **recoverable (Disaster Recovery) within a time as agreed
  with the business owner**.
* The **migration must be of minimal disruption** to the NZGB Secretariat team
  and users
* CSV files **downloads from the NZGB Place Names Web Application and LDS** will
  continue to operate as they did pre-migration.
* **Modern DevOps practises are employed** to ensure robustness in the migration
  processm maintenance and future development
* The entire provisioning, deployment and testing of the NZGB database **must be
  documented**.

## Constraints

NZGB resources are required to be avialble to support document reivew in the
desing stage and testing of the migrated database.

## Assumptions
It is assumed that Datacom is keen and capable to support automated deployment.

## Risks
### Data Loss Risk
There is risk that during migration data could be lost.

#### Risk Mitigation
Automated data migration tests will be performed to guarantee data completeness.

### Extended Downtime Risk
The database is an important tool of the NZGB. An unexpected prolonged downtime
will impact their ability to undertake their statutory obligations.

#### Risk Mitigation
By employing automated deployment and robust automated testing we can be sure
of a successful deployment.

### Compatibility Risks
The Target Solution will be running a more recent version of PostgreSQL and
PostGIS. This raises a risk that some functionality the NGZB database relies on
may be no longer supported.

#### Risk Mitigation
Atuomated tests will ensure all functionality is operating as expected within
the new environment.

## Principles
The target solution will follow agile, iterative processes and selected modern
DevOps practices, such as automated provisioning, deployment and testing.


## Architectural View
### Current Operating Model
#### Description
NZGB Gazetteer system is built from three main components:

* **NZGB Gazetteer Database:** Data store for New Zealand place name information
including a record of decsions and a history of database data change. A web
schema also holds a subset of this information in the format as required by
the web application. Data in the web application schema is periodically updated by NZGB staff using the publish data function in the administration tool (QGIS Plugin).
This runs a custom stored database procedure that updates the web app schema.
* **NZGB Gazetteer QGIS Plugin:** Data editing and maintenance interface. The
plugin connects to the NZGB Gazetteer database and allows the plugin's user to edit the data stored in this database. The connection to the NZGB Gazetteer database is via a Python/pg library that is passed the users AD creditials.
* [NZGB Place Names Web Application: ](http://www.linz.govt.nz/regulatory/place-names/find-name/new-zealand-gazetteer-official-geographic-names/new-zealand-gazetteer-search-place-names) Public user interface that allows the public to search and review official and non-official place name information. This is developed by Datacom. The NZGB Gazetteer Database schema to support this was developed in-house (LINZ). The web application is hosted in the DMZ and connects directly to the production database (server:prdgeo01).

![current-state-database-deployment](images/gazetteer_components.png)

Diagram: NZGB Gazetteer Database components

#### NZGB Gazetteer Database
The NZGB Gazetteer Database is currently operating on shared Windows 2003 server
with PostgreSQL 8.4 installed.

Every Gazetteer Database update requires a lot of manual steps executed by the
administrator. There is high risk whereby migration steps may not be performed
in correct order resulting in a failed update and broken system.

There is no automated deployment of required underlying operating system and
software dependencies. This greatly extends required time for potential disaster
recovery and prevents reliable maintenance, support and development.

![current-state-database-deployment](images/futurestate_gazetteer_components.png)
Diagram: Current state of NZGB Database deployment

#### NZGB Gazetteer QGIS Plugin
The NZGB Gazetteer QGIS Plugin is installed on NZGB staff desktop machines. The connection to the NZGB Gazetteer Database is handled by a python module (database.py). For database connection parameters ('host, 'database' ...) this modules either uses operating system environment variables or defualts to hardcoded (in the python module) production environment paramters.      

#### NZGB Gazetteer Place Names Web Application
The NZGB Gazetteer Place Names Web Application is owner by the NZGB and maintained by Datacom. Datacom manages all configurations and connections to the NZGB Gazetteer Database.

### Target Operating Model
#### Description
The objective is to move the NZGB Gazetteer Database from the old server to a
new operating environment by utilising modern DevOps practices including the
use of orchestration tools for automated deployment and testing.

Automated testing will be applied where possible and will verify the state of
the database, completeness and quality of migrated data. Automated tests will
be ran at high frequency throughout the development of the product via Continuous Integration tools.  

The final product will see a process that will run an entire migration with
minimal user input commands (ideally one, but no more than three) and report on
the state of the migrated product.

![current-state-database-deployment](images/Migration_Curr_state.png)
Diagram: Future state of NZGB Database. Note this is a migration project. The final product does not differ greatly from the current state product.  



#### Roles and Responsibilities
List of roles and responsibilities in logical order using RACI Matrix:


| Activity                                           | DC | DS | NZGB |
|----------------------------------------------------|----|----|------|
| LINZ networking                                    | R  | C  |      |
| Gazetteer Database VM, Linux kernel and basic OS   | R  | C  |      |
| Gazetteer Database                                 | I  | R  | I    |
| Gazetteer Database monitoring                      | R  | I  | I    |
| Gazetteer Database backup and restore              | R  | A  | I    |
| QGIS Plugin configuration                          |    | R  | I    |
| Web Application configuration                      | R  | A  | I    |

#### Availability, Backup and Disaster Recovery
Gazetteer Database service high availability is not implemented.

Full Gazetteer Database backup is performed weekly and database write-ahead log
(WAL) is continuously archived between full backups. Both, full backup and WAL
files are archived to off-site backup storage.

Point-in-time disaster recovery process (PITR) is fully automated and can be
executed manually to restore data to any time between last full backup and time
of disaster event. PITR functionality is implemented using WAL archives.


#### Security
Currently the web application's database has direct connectivity via the DMZ to
the production database. This will most likely also be the case with the future
state.

#### Actions
List of required actions in logical order:

**Automated Deployment:**
* **Automated Deployment:** development of LINZ network integration (security
  hardening, Email)

**Gazetteer Database/Development:**
* **Gazetteer Database:** service automated deployment development
* **Gazetteer Database:** Gazetteer Database deployment updates required to
  ensure deployment process idempotence

**Gazetteer Database/Deployment:**
* **Gazetteer Database:** Gazetteer Database virtual machine deployment
* **Gazetteer Database:** service deployment and configuration
* **Gazetteer Database:** backup and disaster recovery deployment
* **LINZ Network:** firewall rules update

**Gazetteer Database/Migration:**
* **Gazetteer Database:** Gazetteer Database migration to new service

#### Decommissioned Servers
List of servers to be decommissioned:


| Server Name | Description                                  |
|-------------|----------------------------------------------|
| prdgeo01    | kill                                         |

#### Cost Estimate

##### One-off Costs
The service provider may potentailly provision the oprating environment and
deploy the database on our behalf. There would be a one-off cost associated with
this estimated at approximately $xxxxx

##### Ongoing Costs
The only ongoing cost is that of running a server to host the database it is
estimate that this would cost approximately $YYYYY per annum

##### Total Costs
The total estimate for the project at this early stage is therefore
XXXXX + YYYYYY = ZZZZZZ
