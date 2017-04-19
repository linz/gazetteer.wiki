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
  by means of **automated test** and confirm all database objects (e.g. table,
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
TODO: I am not sure if all of these points are valid

A number of large projects are occurring at same time as the proposed NZGB Gazetteer Database Migration that have the potential to limit available human resources.
 * This includes the LDS migration project that requires the same Spatial Architect resource. The NZGB Gazetteer database migration project will require ~ 5 days of the Spatial Architect time over March / April
 * No NZGB resources are available in March. However, the NZGB resource are not expected to be required until April.
 * The Primary NZGB user acceptance tester resource (the project will require ~2 days user testing) is not available in April. It has been communicated other NZGB staff can step in if user testing is required in the month of April.
* Provisioning scripts on DC hardware will most have to be run by DC staff. This will most likely follow the usual DC waiting times

## Assumptions
It is assumed that Datacom is keen and capable to support automated deployment.

## Risks
### Data Loss Risk
There is risk that during migration data could be lost.

#### Risk Mitigation
Automated data migration tests will be performed to guarantee data completeness.

### Extended Downtime Risk
The database is an important tool of the NZGB. Prolonged down time will impact
on their ability to undertake there statuary obligations.

#### Risk Mitigation
By employing modern DevOps practises, the database can easily be assembled, data
migrated, have the state verified and then be destroyed. This process can be
performed many times over with the current production database continuing its
operation. Therefore not until Data Services has thoroughly tested the process
will the NZGB be asked to cease interaction with the current database while the
migration occurs and the interfaces are reconfigured to use this new database.
It is expected to take a few hours to migrate however the service will be down
for 1-2 days while user acceptance testing is undertaken.

### Target Application Parameterisation Risks
If the target application changes during migration it could become incompatible
with the migrated data.

#### Risk Mitigation
Automated tests will validate the database assembly

### Interference Configuration Risk
Failed interface configuration will see the QGIS plugin and or web application
unable to communicate with the database.

#### Risk Mitigation
Before the production / 'go live' migration is undertaken, test migrations will
be performed that will included system configuration tests.

### Orchestration Risk
If the migration steps are performed out of order there is a risk the migration
will fail and a complete product will not be migrated.

#### Risk Mitigation
The migration will be conducted via an automated orchestration tool to ensure
the steps are set in a immutable order. Automated tests will also evaluated and
report on the success of the migration

### Compatibility Risks
The Target Solution will be running a more recent version of PostgreSQL and
PostGIS. This raises a risk that some functionality the NGZB database relies on
may be no longer supported

#### Risk Mitigation
A proactive approach to migration will see the detailed design consider
compatibility. Reactionary - Post migration automated tests will ensure the
databases correct operation.

## Principles
The target solution will follow agile, iterative processes and selected modern
DevOps practices, such as automated provisioning, deployment and testing.


## Architectural View
### Current Operating Model
#### Description
NZGB Gazetteer system is built from three main components:

* **NZGB Gazetteer Database:** Gazetteer storage
* **NZGB Gazetteer QGIS Plugin:** data editing and maintenance interface
* [NZGB Place Names Web Application: ](http://www.linz.govt.nz/regulatory/place-names/find-name/new-zealand-gazetteer-official-geographic-names/new-zealand-gazetteer-search-place-names) public user interface

TODO: add description of all Gazetteer system components

TODO: Current state Gazetteer diagram containing all components, data flow,
      connections, protocols and network configuration

#### NZGB Gazetteer Database
The NZGB Gazetteer Database is currently operating on shared Windows 2003 server
with PostgreSQL 8.4 installed.

Every Gazetteer Database update requires a lot of manual steps executed by the
administrator. There is high risk whereby migration steps may not be performed
in correct order resulting in a failed update and broken system.

There is no automated deployment of required underlying operating system and
software dependencies. This greatly extends required time for potential disaster
recovery and prevents reliable maintenance, support and development.

![current-state-database-deployment](images/Migration_Curr_state.png)
Diagram: Current state of NZGB Database deployment

#### NZGB Gazetteer QGIS Plugin
The NZGB Gazetteer QGIS Plugin is installed on NZGB staff desktop machines.

#### NZGB Gazetteer Place Names Web Application
TODO: description of NZGB Place Names Web Application


### Target Operating Model
#### Description
The future state is to follow modern DevOps practices including the employment
of orchestration tools for automated deployment and testing. This will mean Data
Service can be far more confident in the product, recover from disaster rapidly
and perform future migrations with ease and without ambiguity.  

Automated testing will be applied where possible. Automated testing will verify
the state of the database, completeness and quality of migrated data. Automated
tests will be run at high frequency through out the development of the product
via Continuous Integration tools.  

The final product will see a process that will run an entire migration with a
minimal user input commands (ideally one, but no more than three) and report on
the state of the migrated product.

#### Roles and Responsibilities
List of roles and responsibilities in logical order using RACI Matrix:

TODO: add QGIS Plugin and Web Application

| Activity                                           | DC | DS | NZGB |
|----------------------------------------------------|----|----|------|
| LINZ networking                                    | R  | C  |      |
| Gazetteer Database VM, Linux kernel and basic OS   | R  | C  |      |
| Gazetteer Database                                 | I  | R  | I    |
| Gazetteer Database monitoring                      | R  | I  | I    |
| Gazetteer Database backup and restore              | R  | A  | I    |

#### Availability, Backup and Disaster Recovery
Gazetteer Database service high availability is not implemented.

Full Gazetteer Database backup is performed weekly and database write-ahead log
(WAL) is continuously archived between full backups. Both, full backup and WAL
files are archived to off-site backup storage.

Point-in-time disaster recovery process (PITR) is fully automated and can be
executed manually to restore data to any time between last full backup and time
of disaster event. PITR functionality is implemented using WAL archives.

#### Supporting Future Development
While this project is to only develop a process to migrate the NZGB Gazetteer
database and data, the product will have the benefit of making future
development more straight forward and robust. This is as the new process for
development will allow for quick, simple deployment and the integration with
modern DevOps tools such as (CI)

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
| TODO        | TODO                                         |

#### Cost Estimate
**??? I Am UNSURE What is required here**
A statement about DS contuing  to cover costs?
As JP has recently outlined - there are currently no funds provided by the NZGB to support such services.
