(This page duplicates the content on the [[Home]] page while I'm reorganising the information.)


# Liberty overview

## Architecture

* [How Liberty capabilities (programming models and services) are modular](https://openliberty.io/docs/latest/reference/feature/feature-overview.html)

# Overview of differences between Liberty and WebSphere

## Architectural differences overview

## Operational differences overview

* Administrative interfaces (admin console, wsadmin scripting) 
* VM vs container deployment
* Scaling
* Failover
* Centralized management
* etc?

## Application architecture differences overview

Potential differences to look out for:

* Java SE versions
* Java EE / Jakarta EE versions
* Remote transaction propagation between remote EJBs
* ? Other things likely to be flagged by binary scanner?

# Getting to know Liberty

* Values/benefits of using Liberty.
* Build a new app. (selected guides; Database related guide, Transaction etc. - bootcamp level, helloworld app.)
* Resources list (eg openliberty.io/guides)

# Planning a migration

* Scanning estate and choosing an application for migration, create migration plan
* Follow migration plan in AMA (show examples or what it provides)
* AMA, Dev Tools, WCA4J...
* Hint to “issues to look out for” 

# Step-by-step migration of operations

What to do when, suggested sequence of steps

* Getting Liberty and deployment solutions (MoRE, EAR, EASeJ, Liberty on containers) 

# Step-by-step migration of applications

Tips: sequence and “how” for known cases
What to do when, suggested sequence of steps 

* Migrate and then update Java version 
* Issues to look out for, differences between WebSphere and Liberty and how to handle them 
* Transaction management
* Managing Deployment Scripts without WAS ND 
* Deploying Liberty on VM’s (Collectives or HTTP Proxy) 
* Remote transaction propagation between Remote EJB’s not supported 
 