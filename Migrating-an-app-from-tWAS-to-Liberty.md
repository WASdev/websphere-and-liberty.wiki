(This page duplicates the content on the [[Home]] page while I'm reorganising the information.)

# Liberty overview

* [WebSphere Liberty built on Open Liberty](https://www.ibm.com/docs/en/was-liberty/base?topic=liberty-overview) (WL docs)
* Economics of Liberty (wip; see Mac and Seongwook)
* Maybe needs an intro to Liberty from a tWAS perspective? (based on the articles below and knowledge of what a tWAS admin knows already)
* Need overview of various target platforms for apps (eg MoRE (Liberty with tWAS operations), EASeJ (Liberty on SaaS), Liberty on VM, Liberty in containers, etc) and when to choose them.

## Why Liberty

* [6 Reasons for WebSphere Liberty](https://developer.ibm.com/articles/6-reasons-why-open-liberty-is-an-ideal-choice-for-developing-and-deploying-microservices/) (IBM Developer)
* [Why cloud-native developers love Liberty](https://developer.ibm.com/articles/why-cloud-native-java-developers-love-liberty/) (IBM Developer)
* Operations:
  * [Effortless updates require a zero-migration policy](https://foojay.io/today/effortless-updates-zero-migration/) (article)
  * [Zero migration](https://openliberty.io/docs/latest/zero-migration-architecture.html) (OL docs)
  * Grace's performance article based on Vijay's TechXchange talk (wip - see Laura)
* Developers:
  * [Five Java Developer Must-Haves for Ultra-Fast Startup Solutions](https://dzone.com/articles/five-java-developer-must-haves-for-ultra-fast-star) (article)
  * [Java Virtual Threads: A Case Study](https://www.infoq.com/articles/java-virtual-threads-a-case-study/) (article)
  * [Dev mode](https://openliberty.io/docs/latest/development-mode.html) (OL docs)
  * [Dev mode](https://youtu.be/QDLEr0mTwxM?si=hMhzBI6fIzi_Z751) (video)
  * [Easily enhance your modernized Java EE applications with Liberty and dev mode](https://youtu.be/XBW7RUdwb-0?si=EqCs8DYz-a1D7kdM) (video)
  * [Liberty Tools in Visual Studio Code](https://foojay.io/today/effective-cloud-native-development-open-liberty-vs-code/) (article)
  * [Developer Deep Dive of Liberty Tools for Visual Studio Code](https://youtu.be/TOfQi-C8AEU?si=BPCi9OG3Ip6hDQPS) (video; we also have several short snippets)
  * [Liberty Tools in Eclipse IDE (Foojay.io)](https://foojay.io/today/effective-cloud-native-development-eclipse-ide-open-liberty/) (article)
  * [Liberty Tools in IntelliJ IDE (Foojay.io)](https://foojay.io/today/effective-cloud-native-java-app-development-with-open-liberty-in-intellij-idea/) (article)
  * [Developer Deep Dive of Liberty Tools for IntelliJ IDEA](https://youtu.be/O-dN3yHSPdQ?si=3vB7YTgNlmlpDu2f) (video)
  * [Liberty developer guides](https://openliberty.io/guides/) (OL guides)


## Liberty architecture

* [Liberty capabilities (programming models and services) are organized into modular features](https://openliberty.io/docs/latest/reference/feature/feature-overview.html) (OL docs)
* [Liberty server configuration overview](https://openliberty.io/docs/latest/reference/config/server-configuration-overview.html) (OL docs)
* [Liberty directories and properties](https://openliberty.io/docs/latest/reference/directory-locations-properties.html) (OL docs)
* [Liberty architecture overview](https://www.ibm.com/docs/en/was-liberty/base?topic=overview-architecture) (WL docs)
* [Liberty architecture overview, p8-20](https://www.redbooks.ibm.com/redbooks/pdfs/sg248170.pdf) (RB Liberty admin)

## Liberty operations

* [Liberty "demystified"](https://ibm.box.com/s/j73mi4fa9yv58vsdp3dyywehd9z72028) (internal)

Deployment options:

* Deploying Liberty servers on traditional VMs:
  * [Deploying Liberty servers in a tWAS environment with MoRE](https://community.ibm.com/community/user/viewdocument/enterprise-application-runtimes-a?CommunityKey=1348d157-c61b-417f-928a-179c3d0ffccb&tab=librarydocuments) (video)
  * [Cost-effective options for Java modernization](https://community.ibm.com/community/user/viewdocument/ear-and-ama-cost-effective-options?CommunityKey=1348d157-c61b-417f-928a-179c3d0ffccb&tab=librarydocuments) (video)
* Deploying Liberty servers in containers
  * [Deploying to SaaS with EASeJ](https://community.ibm.com/community/user/viewdocument/wasliberty-cab-spontaneous-ease?CommunityKey=1348d157-c61b-417f-928a-179c3d0ffccb&tab=librarydocuments) (video)
  * [Cost-effective options for Java modernization](https://community.ibm.com/community/user/viewdocument/ear-and-ama-cost-effective-options?CommunityKey=1348d157-c61b-417f-928a-179c3d0ffccb&tab=librarydocuments) (video)


## Liberty application support

* [WebSphere Liberty and Open Liberty table of features](https://ibm.ent.box.com/file/257278582790?v=LibertyPeriodicTable) (slides)
* [MicroProfile](https://openliberty.io/docs/latest/microprofile.html) (OL docs)
  * [MicroProfile version support](https://www.ibm.com/docs/en/was-liberty/base?topic=architecture-microprofile-programming-model-support) (WL docs)
* [Jakarta EE and Java SE](https://openliberty.io/docs/latest/jakarta-ee.html) (OL docs)
  * [Java SE support](https://openliberty.io/docs/latest/java-se.html) (OL docs)
  * [Jakarta EE 10 support](https://www.ibm.com/docs/en/was-liberty/base?topic=architecture-jakarta-ee-10-programming-model-support) (WL docs)
  * [Jakarta EE 9.1 support](https://www.ibm.com/docs/en/was-liberty/base?topic=architecture-jakarta-ee-91-programming-model-support) (WL docs)
  * [Jakarta EE 8 and Java EE 8 support](https://www.ibm.com/docs/en/was-liberty/base?topic=architecture-jakarta-java-ee-8-in-liberty) (WL docs)
  * [Java EE 7 support](https://www.ibm.com/docs/en/was-liberty/base?topic=liberty-java-ee-7-programming-model-support) (WL docs)
  * [Java EE 6 support](https://www.ibm.com/docs/en/was-liberty/base?topic=architecture-java-ee-6-programming-model-support) (WL docs)
  * [Spring Boot support](https://www.ibm.com/docs/en/was-liberty/base?topic=architecture-spring-boot-programming-model-support) (WL docs)
* [Liberty externals support](https://www.ibm.com/docs/en/was-liberty/base?topic=architecture-liberty-externals-support) (WL docs)

* [Liberty Tools for IDEs](https://openliberty.io/docs/latest/develop-liberty-tools.html) (OL docs)

# Overview of differences between Liberty and WebSphere

## Architectural differences overview

* Article/video needed? Based on sources:
  * [Liberty architecture](#liberty-architecture)
  * [Liberty operations](#liberty-operations)
  * [Liberty applications support](#liberty-application-support)
  * [WebSphere architecture](https://www.ibm.com/docs/en/was/9.0.5?topic=websphere-application-server-overview)
  * [WebSphere architecture (admin redbook p3-28)](https://www.redbooks.ibm.com/redbooks/pdfs/sg248056.pdf)
  * [WebSphere architecture (migration redbook p8-17)](https://www.redbooks.ibm.com/redbooks/pdfs/sg248048.pdf)

## Operational differences overview

* Article/video needed. Cover the following topics at a high level:
  * Administrative interfaces (admin console, wsadmin scripting) 
  * VM vs container deployment
  * Scaling
  * Failover
  * Centralized management
  * etc? (see for list of topics [Liberty "demystified"](https://ibm.box.com/s/j73mi4fa9yv58vsdp3dyywehd9z72028) (internal))

(Provide links out to detailed instructions in later sections.)

## Application architecture differences overview

* Article/video needed. Cover the following topics at a high level:
  * Java SE versions
  * Java EE / Jakarta EE versions
  * Remote transaction propagation between remote EJBs
  * ? Other things likely to be flagged by binary scanner?

(Provide links out to detailed instructions in later sections.)

# Getting to know Liberty

While tWAS applications are largely compatible with running on Liberty, Liberty is not identical to tWAS. Before you start to migrate a tWAS application to run on Liberty, it is worth becoming familiar with writing and running apps on Liberty. WebSphere Liberty is built on Open Liberty; apart from [a small number of additional capabilities in WebSphere Liberty](https://www.ibm.com/docs/en/was-liberty/nd?topic=liberty-overview), the WebSphere Liberty and Open Liberty runtimes are the same.

* Build a new app
  * [Getting started with Open Liberty](https://openliberty.io/guides/getting-started.html) (OL guide)
  * [Creating RESTful web service](https://openliberty.io/guides/rest-intro.html)
  * [Securing a web application](https://openliberty.io/guides/security-intro.html)

 (selected guides; Database related guide, Transaction etc. - bootcamp level, helloworld app.)
* Resources list (eg openliberty.io/guides)

# Planning a migration

* Scanning estate and choosing an application for migration, create migration plan
* Follow migration plan in AMA (show examples or what it provides)
* AMA, Dev Tools, WCA4J...
* Hint to “issues to look out for” 

# Step-by-step migration of operations

What to do when, suggested sequence of steps

* Getting Liberty and deployment solutions (MoRE, EAR, EASeJ, Liberty on containers)
* Liberty on VMs
  * KevinP's labs (internal)
* Liberty in containers
  * [Best practices running Liberty in containers (Kevin G talk)](https://ibm.box.com/s/s95184uv9uym2wdunz699ajsof2xh8vr) (internal)
  * KevinP's labs (internal)
  * [cloud deployment guides](https://openliberty.io/guides/#cloud_deployment) (OL guides)
  * [Kubernetes guides](https://openliberty.io/guides/#kubernetes) (OL guides)
  * [Running WebSphere Liberty in a container](https://www.ibm.com/docs/en/was-liberty/base?topic=running-websphere-liberty-in-container) (WL docs)

(LC: Ultimately, I think this would be more useful to be framed in terms of goals, as "I do it this way on WebSphere; how should I do it on Liberty?", rather than highlighting the differences.)
| Topic | Resources available (description, link, and type)| Sources of info to create missing resources |
| --- | --- | --- |
| Operations: Moving from Admin Console to Liberty admin center, EAseJ, MoRE, etc. |  | [Alasdair's "demystified" presentation](https://ibm.box.com/s/j73mi4fa9yv58vsdp3dyywehd9z72028) (internal); [Liberty Admin Center](https://openliberty.io/docs/latest/admin-center.html); [WebSphere admin console](https://www.ibm.com/docs/en/was/9.0.5?topic=clients-using-administrative-console); [wsadmin scripting](https://www.ibm.com/docs/en/was/9.0.5?topic=clients-getting-started-wsadmin-scripting);|
| Operations: How to secure the server configuration on Liberty | [Security Configuration Hardening docs](https://openliberty.io/docs/latest/security-hardening.html) |  | 
| Operations: How to do centralised management in Liberty | [Alasdair's "demystified" presentation](https://ibm.box.com/s/j73mi4fa9yv58vsdp3dyywehd9z72028) (internal) |
| Operations: How to load-balance across Liberty servers | [Alasdair's "demystified" presentation](https://ibm.box.com/s/j73mi4fa9yv58vsdp3dyywehd9z72028) (internal) |
| Operations: How to manage plugin config of dynamic routing in Liberty | [Alasdair's "demystified" presentation](https://ibm.box.com/s/j73mi4fa9yv58vsdp3dyywehd9z72028) (internal) |
| Operations: Licences and entitlement to run Liberty | [Alasdair's "demystified" presentation](https://ibm.box.com/s/j73mi4fa9yv58vsdp3dyywehd9z72028) (internal) |
| Operations: Messaging engine compatibility between tWAS and Liberty |  |
| Operations: How to script deployments on Liberty|  [Alasdair's "demystified" presentation](https://ibm.box.com/s/j73mi4fa9yv58vsdp3dyywehd9z72028) (internal)|
| Operations: How to do HTTP session persistence on Liberty | [Alasdair's "demystified" presentation](https://ibm.box.com/s/j73mi4fa9yv58vsdp3dyywehd9z72028) (internal) |
| Operations: How to tune Liberty performance | [Threadpool tuning Liberty](https://openliberty.io/docs/latest/thread-pool-tuning.html); [Performance tuning Liberty](https://openliberty.io/docs/latest/performance-tuning.html); [Faster responses with HTTP response compression on Liberty](https://openliberty.io/blog/2020/04/22/http-response-compression.html); [Pre-populating database connections for better response times in the cloud](https://openliberty.io/blog/2020/09/09/pre-populating-db-connections.html); [Common performance tuning](https://publib.boulder.ibm.com/httpserv/cookbook/Recipes-WAS_Liberty_Recipes.html); [Some known migration issues mostly around performance](https://publib.boulder.ibm.com/httpserv/cookbook/Competition_and_Migration.html#Competition_and_Migration-WAS_Migration_Performance_Differences)(mostly tWAS to tWAS but some Java and Linux related points that would apply to going to Liberty on a newer Java); |
| Operations: Liberty on z/OS | Consider enabling SMF 120 records: HTTP requests may be monitored with [SMF 120 subtype 11 records](https://www.ibm.com/docs/en/was-liberty/nd?topic=erllz-smf-type-120-subtype-11-version-2-version-3-record-mapping). These records are enabled by adding the [zosRequestLogging-1.0](https://www.ibm.com/docs/en/was-liberty/nd?topic=zos-enabling-request-logging-liberty) feature to the server configuration and enabling SMF to capture those records.
Java batch jobs may be monitored with [SMF 120 subtype 12 records](https://www.ibm.com/docs/en/was-liberty/nd?topic=zos-smf-type-120-subtype-12-record-mapping). These records are enabled by adding the [batchSMFLogging-1.0](https://www.ibm.com/docs/en/was-liberty/nd?topic=liberty-enabling-java-batch-smf-logging-zos) feature to the server configuration and enabling SMF to capture those records. Consider WLM classification: [zosWlm-1.0](https://www.ibm.com/docs/en/was-liberty/nd?topic=zos-enabling-workload-management-liberty)
Enable hardware cryptography for [Java 8](https://www.ibm.com/support/pages/node/6209109), [Java 11](https://www.ibm.com/support/pages/node/6840291), [Java 17](https://www.ibm.com/support/pages/node/6840291), or [Java 21](https://www.ibm.com/support/pages/node/6840291)|
| Operations: How to run older programming models on Liberty | |
| Operations: How to do high availability (HA) on Liberty | [Alasdair's "demystified" presentation](https://ibm.box.com/s/j73mi4fa9yv58vsdp3dyywehd9z72028) (internal) |
| Operations: How to move to Liberty without going to the cloud | |
| Operations: Can I use Liberty in exactly the same way as tWAS? | |
| How to automate JAX-RPC source code migration | [20250109 CAB session - Automating JAX-RPC source code migration](https://community.ibm.com/community/user/viewdocument/20250109-cab-session-automating-j?CommunityKey=1348d157-c61b-417f-928a-179c3d0ffccb&tab=librarydocuments) |
| Technical    | [Alasdair's "demystified" presentation](https://ibm.box.com/s/j73mi4fa9yv58vsdp3dyywehd9z72028) (internal) (covers deploying on VMs, centralised mgment, admin console, scripting, IBM HTTP Server config, HA support, performance, licences, TA/AMA, cost) |
| Technical: Scaling, administration, clusters     | [add] |


# Step-by-step migration of applications

Tips: sequence and “how” for known cases
What to do when, suggested sequence of steps 

* Migrate and then update Java version 
* Issues to look out for, differences between WebSphere and Liberty and how to handle them 
* Transaction management
* Managing Deployment Scripts without WAS ND 
* Deploying Liberty on VM’s (Collectives or HTTP Proxy) 
* Remote transaction propagation between Remote EJB’s not supported


Suggested article/video ideas:
* I can do x on tWAS, how do I do x on Liberty?
* Liberty operations for a tWAS operator
* Code changes probably not needed...but if they are...
 
# Source formats

Each link is labelled to indicate its format:

* _OL docs_: [Open Liberty docs](https://openliberty.io/docs)
* _OL guides_: [Open Liberty developer guides](https://openliberty.io/guides)
* _WL docs_: WebSphere Liberty docs
* IBM Redbooks
  * _RB Liberty admin_: [IBM WebSphere Application Server V8.5 Administration and Configuration Guide for Liberty Profile](https://www.redbooks.ibm.com/redbooks/pdfs/sg248170.pdf)
* _IBM Developer_: article or tutorial on developer.ibm.com
* _slides_: various presentation slides
* _video_: video on YouTube or IBM site
* _article_: article on non-IBM website
* _internal_: currently IBM-internal only
* _wip_: work in progress
