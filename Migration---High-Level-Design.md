# !!! IN EARLY DRAFT !!! #


## Overview ##

The New Zealand Geographic Board Ngā Pou Taunaha o Aotearoa (NZGB) PostgreSQL database is a key component that allows the NZGB to manage official and unofficial place names. It keeps a record of decisions about names, events that have affected their status, identifies the physical locations associated with those names, and includes their story where available or known.

The NZGB Gazetteer database must be migrated from the old production server as this server is to be decommissioned. The server (Windows 2003) and PostgreSQL (8.4) instance on this server are well past end of life for vendor support. This can cause both operational and security support problems. 

The database has two main interfaces. 1) NZGB Gazetteer QGIS Plugin for maintaining the database base, 2) a [web application](http://www.linz.govt.nz/regulatory/place-names/find-name/new-zealand-gazetteer-official-geographic-names/new-zealand-gazetteer-search-place-names#zoom=0&lat=-41.14127&lon=172.5&layers=BTTT) where the data is published, displayed and made available to the public. This project concerns the migration of the NZGB Gazetteer Database to a new operating environment and the configuration of the interfaces. The migration will focus on DevOps methodology such as automated deployment and testing to ensure robustness in migration the process.

## Terminology ##
* DevOps: combination of cultural philosophies, practices, and tools that increases an organisation’s ability to deliver applications and services delivery at high velocity and quality
* Land Information New Zealand (LINZ): (Māori: Toitū Te Whenua) is the public service department of New Zealand charged with geographical information and surveying functions as well as handling land titles, and managing Crown land and property
* LINZ Data Service (LDS): LINZ web data publishing service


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
 * NO NZGB resources are available in March. However the NZGB resource are not expected to be required until April. 
 * The Primary NZGB user acceptance tester resource (the project will require ~2 days user testing) is not available in April. It has been communicated other NZGB staff can step in if user testing is required in the month of April. 


## Assumptions ##


## Risks ##

## Architectural View ##
### Current Operating Model ###

The database is currently deployed via a [bash script](https://github.com/linz/gazetteer/blob/master/src/sql/install.sh). This script runs a series of .sql files that builds the database objects and sets permissions within a target PostgreSQL host. 

At some stage the gazetteer database was extended to support the [web map application](http://www.linz.govt.nz/regulatory/place-names/find-name/new-zealand-gazetteer-official-geographic-names/new-zealand-gazetteer-search-place-names#zoom=0&lat=-41.14127&lon=172.5&layers=BTTT). This web app component is deployed via another bash script that adds new database objects and updates permissions. 

current-state
[[https://github.com/linz/gazetteer/blob/1-deployment/deployment/doc/Migration_Curr_state.png]]
_Diagram: Current state of NZGB Database Deployment_


#### Interface Configuration ####

- as per [INSTALLATION](https://github.com/linz/gazetteer/blob/master/INSTALLATION)
* The installation requires that the sqlalchemy and geoalchemy modules are installed into 
python.  

Several files need updating to include database strings etc.  These include:

src/NZGBplugin/Plugin.py <server> is url of the web server from which the plugin is delivered
src/gazetteer/gazetteer_roles.sql  '*******' is a password by the "web application" 
   (not part of this repository)
src/setenv.sh Install the credentials for dev, uat, and prod databases




currently there is no prescribed method for data migration. 

* interface configuration

Any current database deploy would involve running the bash script to install the database and then performing a manual dump and restore into the new database.


### Future Operating Model ###

(Why) rapid recovery, simple (one cmd) future install repeat-ability, verified db / data state

* Automated Deploy
 * Vagrant to provision environment to install database into
 * Ansible database deploy
 * Migrate current data to new database (extract and load data)
 * interface configuration 
 * Web front end firewalls and configuration
 * Automated test - verify new database completeness 
 * Automated test - verify migrated completeness and accuracy
* QGIS plugin config
* Web-app config




 * recovery

* Requirements
* Risk
* Security
* Roles and Responsibilities 






## Target Minimal Viable Product ##


## Cost Estimate ##