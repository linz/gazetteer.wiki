# !!! IN EARLY DRAFT !!! #

## Terminology ##

## Overview ##

The New Zealand Geographic Board Ngā Pou Taunaha o Aotearoa (NZGB) PostgreSQL database is a key component that allows the NZGB to manage official and unofficial place names. It keeps a record of decisions about names, events that have affected their status, identifies the physical locations associated with those names, and includes their story where available or known.

The NZGB Gazetteer database must be migrated from the old production server as this server is to be decommissioned. The server (Windows 2003) and PostgreSQL (8.4) instance on this server are well past end of life for vendor support. This can cause both operational and security support problems. 

The database has two main interfaces. 1) NZGB Gazetteer QGIS Plugin for maintaining the database base, 2) a [web application](http://www.linz.govt.nz/regulatory/place-names/find-name/new-zealand-gazetteer-official-geographic-names/new-zealand-gazetteer-search-place-names#zoom=0&lat=-41.14127&lon=172.5&layers=BTTT) where the data is published, displayed and made available to the public. This project concerns the migration of the NZGB Gazetteer Database to a new operating environment and the configuration of the interfaces. The migration will focus on DevOps methodology such as automated deployment and testing to ensure the robustness in the process.

## Roles ##

## Requirements ##

## Constraints ##


## Assumptions ##


## Risks ##

## Architectural View ##
### Current Operating Model ###

The database is currently deployed via a [bash script](https://github.com/linz/gazetteer/blob/master/src/sql/install.sh). This script runs a series of .sql files that builds the database objects and sets permissions within a target PostgreSQL host. 

At some stage the gazetteer database was extended to support the web map application. This web app layer is installed via another bash script that adds new database objects and updates permissions. 

 for [dev notes](https://github.com/linz/gazetteer/blob/master/src/NZGBplugin/help/devnotes.html)
* There are two shell scripts, install.sh for the main (admin) database, and install_web.sh for the web database components. They take command line options that are passed to the postgres command line utilities (-h for host, -d for database, -U for userid), and an optional argument "drop". If the drop argument is specified, then the entire schema is dropped and reinstalled. This will lose all data that was in the database!!!

current-state
[[https://github.com/linz/gazetteer/tree/1-deployment/deployment/doc/Migration_Curr_state.png]]
_Diagram: Current state of NZGB Database Deployment_


### Interface Configuration ###

- as per [INSTALLATION](https://github.com/linz/gazetteer/blob/master/INSTALLATION)

The installation requires that the sqlalchemy and geoalchemy modules are installed into 
python.  

The install.sh and similar scripts in the src/sql folder assist installing the 
PostGresql database.

Several files need updating to include database strings etc.  These include:

src/NZGBplugin/Plugin.py <server> is url of the web server from which the plugin is delivered
src/gazetteer/gazetteer_roles.sql  '*******' is a password by the "web application" 
   (not part of this repository)
src/setenv.sh Install the credentials for dev, uat, and prod databases




currently there is no prescribed method for data migration. 

* interface configuration

Any current database deploy would involve running the bash script to install the database and then performing a manual dump and restore into the new database.


*** Future Operating Model ***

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



## Requirements ##
*  The LINZ’s Spatial Solution Development Lifecycle will be followed to ensure modern DevOps practises are employed. The rationale of this chosen method of implementation is focused on handing the NZGB team a quality, maintainable, database while using Data Services time most efficiently
*  The data migration must be lossless and non-corrupting. The data being migrated is of great national significance and it is of the upmost importance all migrated data is verified by automated tests to be complete and without any corruption. 
* The newly built database must be complete. This must be verified by automated tests and confirm all objects in the old database have been built (e.g. table, columns, sequences, indices, etc.). 
* Once the new system is stood up, data must be backed up at intervals agreed with the business owner (TBC) 
*The entire system is recoverable (Disaster Recovery) within a time as agree with the business owner. 
* The migration must be of minimal disruption to the NZGB Secretariat team and users
* Establishment of development and test environments must be straight forward to support future development 
* The entire provisioning, deployment and testing of the NZGB database must be documented 
* ZGB QGIS plugin and web app must have the same level of access to the database as granted on the current server. Data Services will support the configuration of these applications.
* CSV files downloads from the webapp and LDS extracts will continue to operate as they did pre-migration  
* Migrate current users
## Target Minimal Viable Product ##


## Cost Estimate ##