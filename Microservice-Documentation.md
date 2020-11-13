Upon inheriting the project from the first iteration, the backend was a single service, however one of the main goals of this iteration was to split that backend into a microservice. The backend was then split into three services:

## User Service
#### Purpose:
1. provide access to user related endpoints
2. host a local h2 database for the user table
3. handle connection to the RSS and deal with accessed user data

#### Notes:
* Unlike the other services no messaging queue is required.  This is because there is no updating to the database in the user service.


## Question Service
#### Purpose:
1. provide access to question related endpoints
2. host a local h2 database for the question table

#### Notes:
* messaging queues are used to update any copies of the h2 database hosted by other duplicates of this service.
* a specific endpoint is available exclusively for OpenFeign. OpenFeign doesn't like page and pageable, so data is passed a list instead for that endpoint.
* filtering retrieved questions is done through URL queries 


## Answer Service
#### Purpose:
1. provide access to answer related endpoints
2. host a local h2 database for the answer table

#### Notes:
* messaging queues are used to update any copies of the h2 database hosted by other duplicates of this service.
* filtering retrieved questions is done through URL queries, and requires access to question service 


***
## H2 Database Setup
Since the original database setup was an h2, the new setup for the h2 databases requires splitting up the RDBMS into basic tables, each hosted by their respective service.  This removes the Relational in RDBMS.  So in certain cases when join tables are needed, instead data needs to be fetched, then manually joined to get proper data.
