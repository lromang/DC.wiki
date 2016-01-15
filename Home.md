# DC
This repository provides several scripts which enable users to mine the different data sources of the *Estratégia Digital Nacional*.

## DGM

This folder contains two scripts which mine all the relevant info regarding data sets from Ckan. In order to execute the scripts, execution permissions must be granted to both of them, this is accomplished by typing `chmod u+x name_of_script.R` in the terminal. After doing this  type `./webservice.R` in the terminal. A file named MAT.csv containing all the relevant information will be created.

## ADELA

## Zendesk

This folder contains two scripts which mine users, organizations, tickets and satisfaction from ckan. In order to execute the scripts, execution permissions must be granted to both of them, this is accomplished by typing `chmod u+x name_of_script.sh/R` in the terminal. After doing this, edit all the fields in mine_zendesk.sh containing tucorreo@gmail.com:password replacing that string with your own email and Zendesk's password. Once you have done this,  type `./mine_zendesk.sh -k` (where k is the number of pages that you want to mine. k=25+ gets all the info) and immediatly afterwards `./mine_zendesk.R`. This will create the following files: usr.csv, sat.csv, tic.csv, org.csv, zendesk.csv. Each file contains the info regarding users, satisfaction ratings, tickets, organizations and general information respectively.