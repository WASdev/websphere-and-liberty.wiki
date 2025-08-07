Welcome to the websphere-and-liberty wiki!


# Request
We are assembling **all** content on Liberty and migrating from WebSphere to Liberty. Please add **any** resources you are aware of. If there are any topics not covered here, please add them to the bottom of the table.
_If you are aware of any resources that aren't listed, please add them, even if the topic is covered by another resource_


## Liberty Overview
| Topic |  Resources available (description, link, and type)| Sources to create missing resources |
| --- | --- | -- |
| Liberty overview - Architecture  | [Liberty features overview](https://openliberty.io/docs/latest/reference/feature/feature-overview.html); [Liberty periodic table of features](https://ibm.box.com/v/LibertyPeriodicTable); [Liberty server config overview](https://openliberty.io/docs/latest/reference/config/server-configuration-overview.html); [Liberty directories and properties](https://openliberty.io/docs/latest/reference/directory-locations-properties.html); [Liberty architecture](https://www.ibm.com/docs/en/was-liberty/base?topic=overview-architecture);  [Liberty architecture (admin redbook p8-20)](https://www.redbooks.ibm.com/redbooks/pdfs/sg248170.pdf);  |
| Liberty and deployment solutions   | [add] | Need overview of various platforms and when to choose them. |
| Liberty and deployment solutions: Open Liberty   | [Open Liberty cloud deployment guides](https://openliberty.io/guides/#cloud_deployment); [Kubernetes guides](https://openliberty.io/guides/#kubernetes) |
| Liberty and deployment solutions: Liberty on containers   | [Best Practices running WebSphere Liberty in containers in production](https://community.ibm.com/community/user/viewdocument/best-practices-running-websphere-li?CommunityKey=1348d157-c61b-417f-928a-179c3d0ffccb&tab=librarydocuments); [Running WebSphere Liberty in a container](https://www.ibm.com/docs/en/was-liberty/base?topic=running-websphere-liberty-in-container) |
| Liberty and deployment solutions: Liberty on VMs   | [add] |
| Liberty and deployment solutions: EaseJ   |  [EASeJ update and demo](https://community.ibm.com/community/user/viewdocument/wasliberty-cab-spontaneous-ease?CommunityKey=1348d157-c61b-417f-928a-179c3d0ffccb&tab=librarydocuments) |
| Liberty and deployment solutions: MoRE   | [add] |
| Liberty and deployment solutions: EAR   | [Enterprise Application Runtimes - announcement and demo!](https://community.ibm.com/community/user/viewdocument/enterprise-application-runtimes-a?CommunityKey=1348d157-c61b-417f-928a-179c3d0ffccb&tab=librarydocuments); [EAR and AMA: Cost-effective options for your Java strategy](https://community.ibm.com/community/user/viewdocument/ear-and-ama-cost-effective-options?CommunityKey=1348d157-c61b-417f-928a-179c3d0ffccb&tab=librarydocuments) |
| Economics of Liberty   |  | Being worked on by Mac and Seongwook |
| Why Liberty | [6 Reasons for WebSphere Liberty (IBM Developer)](https://developer.ibm.com/articles/6-reasons-why-open-liberty-is-an-ideal-choice-for-developing-and-deploying-microservices/); [Why cloud-native developers love Liberty (IBM Developer)](https://developer.ibm.com/articles/why-cloud-native-java-developers-love-liberty/) |
| Why Liberty - operations | [Effortless updates require a zero-migration policy (Foojay.io)](https://foojay.io/today/effortless-updates-zero-migration/); [Zero migration](https://openliberty.io/docs/latest/zero-migration-architecture.html) |
| Why Liberty - performance | [Five Java Developer Must-Haves for Ultra-Fast Startup Solutions (DZone.com)](https://dzone.com/articles/five-java-developer-must-haves-for-ultra-fast-star); [Java Virtual Threads: A Case Study (InfoQ.com)](https://www.infoq.com/articles/java-virtual-threads-a-case-study/); Grace's performance article based on Vijay's TechXchange talk (in progress with Laura) |
| Why Liberty - developers | [Dev mode](https://openliberty.io/docs/latest/development-mode.html); [Dev mode video](https://youtu.be/QDLEr0mTwxM?si=hMhzBI6fIzi_Z751); [Easily enhance your modernized Java EE applications with Liberty and dev mode (video)](https://youtu.be/XBW7RUdwb-0?si=EqCs8DYz-a1D7kdM); [Liberty Tools in Visual Studio Code (Foojay.io)](https://foojay.io/today/effective-cloud-native-development-open-liberty-vs-code/); [Developer Deep Dive of Liberty Tools for Visual Studio Code](https://youtu.be/TOfQi-C8AEU?si=BPCi9OG3Ip6hDQPS) (we also have several short snippets of this video);[Liberty Tools in Eclipse IDE (Foojay.io)](https://foojay.io/today/effective-cloud-native-development-eclipse-ide-open-liberty/); [Liberty Tools in IntelliJ IDE (Foojay.io)](https://foojay.io/today/effective-cloud-native-java-app-development-with-open-liberty-in-intellij-idea/); [Developer Deep Dive of Liberty Tools for IntelliJ IDEA (video)](https://youtu.be/O-dN3yHSPdQ?si=3vB7YTgNlmlpDu2f); [Liberty developer guides](https://openliberty.io/guides/) |
| WebSphere Liberty and Open Liberty | [WebSphere Liberty built on Open Liberty (Liberty docs)](https://www.ibm.com/docs/en/was-liberty/base?topic=liberty-overview) |
| Liberty support for Java and frameworks | [Java SE support](https://openliberty.io/docs/latest/java-se.html); [Jakarta EE](https://openliberty.io/docs/latest/jakarta-ee.html); [MicroProfile](https://openliberty.io/docs/latest/microprofile.html) |
| How to run Liberty in containers | [Best practices running Liberty in containers (Kevin G talk)](https://ibm.box.com/s/s95184uv9uym2wdunz699ajsof2xh8vr) (internal) |  |


## Build a new app (to get to know Liberty)
| Topic | Resources available (description, link, and type)|
| --- | --- |
| Build a new app (to get to know Liberty)  | [Getting Started with Open Liberty](https://openliberty.io/guides/getting-started.html) (developer guide on openliberty.io); [Creating a RESTful web service guide](https://openliberty.io/guides/rest-intro.html) |
| Start with new app to learn Liberty. - bootcamp level, helloworld app.  | [Open Liberty persistence guides](https://openliberty.io/guides/#persistence); [Starter (generate starter project)](https://openliberty.io/start/); [Open Liberty security guides](https://openliberty.io/guides/#security); [Build tools guides](https://openliberty.io/guides/#build); [Test tools guides](https://openliberty.io/guides/#test); [Containerization guides](https://openliberty.io/guides/#containerize) |
| Values of Liberty (in action) | [How to package your cloud-native Java application for rapid startup (OpenLiberty.io)](https://openliberty.io/blog/2023/06/29/rapid-startup-instanton.html)  |
| Special cases: Springboot on Liberty   | [How to Containerize Your Spring Boot Application for Rapid Startup (DZone.com)](https://dzone.com/articles/containerize-spring-boot-app-for-rapid-startup); [Running a Spring Boot 3.x application WAR file on Liberty](https://openliberty.io/blog/2024/05/01/spring-boot-3.html); [all Spring Boot blog posts on openliberty.io](https://openliberty.io/blog/?search=spring); missing: "a complete demo/guide that connects our three flagship enterprise products (WebSphere, DB2, MQ) with a spring boot application using Liberty InstantOn to scale to zero on OpenShift and then also show how Semeru cloud compiler can be enabled with Liberty operators to reduce rampup time even more efficiently."; [Spring Boot performance](https://ibm-cloud.slack.com/archives/C30NGTBFS/p1753465423611499) (internal) |



## Differences between Liberty and WebSphere

(LC: Ultimately, I think this would be more useful to be framed in terms of goals, as "I do it this way on WebSphere; how should I do it on Liberty?", rather than highlighting the differences.)
| Topic | Resources available (description, link, and type)| Sources of info to create missing resources |
| --- | --- | --- |
| Differences between Liberty and WebSphere - Architecture  |  | [Liberty features overview](https://openliberty.io/docs/latest/reference/feature/feature-overview.html); [Liberty periodic table of features](https://ibm.box.com/v/LibertyPeriodicTable); [Liberty server config overview](https://openliberty.io/docs/latest/reference/config/server-configuration-overview.html); [Liberty directories and properties](https://openliberty.io/docs/latest/reference/directory-locations-properties.html); [Liberty architecture](https://www.ibm.com/docs/en/was-liberty/base?topic=overview-architecture);  [Liberty architecture (admin redbook p8-20)](https://www.redbooks.ibm.com/redbooks/pdfs/sg248170.pdf); [WebSphere architecture](https://www.ibm.com/docs/en/was/9.0.5?topic=websphere-application-server-overview); [WebSphere architecture (admin redbook p3-28)](https://www.redbooks.ibm.com/redbooks/pdfs/sg248056.pdf); [WebSphere architecture (migration redbook p8-17)](https://www.redbooks.ibm.com/redbooks/pdfs/sg248048.pdf) |
| Differences between Liberty and WebSphere - Operations |    | High-level overview/summary of the key points listed in the following rows of this table. |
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
| Hint to differences to look for (more below under "step by step migration") | [add resources here]|




## Resources available for migration
| Topic | Resources available (description, link, and type)|
| --- | --- |
| Resources available for migration | [WebSphere Migration Knowledge Collection](https://www.ibm.com/support/pages/node/318851) (needs reviewing); [Migrating WebSphere Traditional Versions](https://www.ibm.com/support/pages/websphere-migration-knowledge-collection-migrating-websphere-traditional-versions) (needs reviewing/updating); [Migrating to Liberty](https://www.ibm.com/support/pages/node/318851) (needs reviewing/updating); [Migration info in WebSphere docs](https://www.ibm.com/docs/en/was-liberty/base?topic=migrating-applications-liberty) |
| Resources available for migration: AMA | [AMA update and demo (Application Modernization Accelerator)](https://community.ibm.com/community/user/viewdocument/ama-update-and-demo-application-mo?CommunityKey=1348d157-c61b-417f-928a-179c3d0ffccb&tab=librarydocuments)|
| Resources available for migration: Dev Tools |[add resources here]|
| Resources available for migration: WCA4J |[add resources here]|
| Client Engineering for first app and complex apps  |[add resources here]|


## Step by step migration
| Topic | Resources available (description, link, and type)|
| --- | --- |
| Step by step for migration  | [Getting started with application modernization](https://developer.ibm.com/learningpaths/get-started-application-modernization/); [Modernizing applications to use WebSphere Liberty
](https://developer.ibm.com/learningpaths/app-mod-liberty/) (needs updating to not focus on only WHE) |
| Beginner steps on getting Liberty and deployment solutions (MoRE, EAR, EASeJ, Liberty on containers) |[add resources here] |
| Scanning estate and choosing an application for migration, create migration plan  |[add resources here] |
| Planning migration  |[What is application modernization? (concepts on ibm.com)](https://www.ibm.com/think/topics/application-modernization); [Java Application Modernization Playbook](https://ibm.github.io/app-mod-journey/tree/index.html); [Tour of App Mod Playbook (video)](https://www.youtube.com/watch?v=iyLrL-S0UjM) |
| Planning migration - **Follow migration plan in AMA** (show examples or what it provides) |[add resources here] |
| Planning migration - **Tips: sequence and “how” for known cases**  |[add resources here] |
| Planning migration -  Tips: sequence and “how” for known cases - **Migrate and then update Java version** |[add resources here] |
| Planning migration -  Tips: sequence and “how” for known cases - **Types of issues the report covers and doesn't cover** |[add resources here] |
| Planning migration -  Tips: sequence and “how” for known cases - **Where to start when you receive the report** |[add resources here] |
| "I've got the AMA bundle, what do I do with it?" | [add here] |
| Issues to look out for, differences between WebSphere and Liberty and how to handle them | (create post from Monica and Barbara's presentation) |
| Issues to look out for, differences between WebSphere and Liberty and how to handle them -  **Transaction management** |[add resources here] |
| Issues to look out for, differences between WebSphere and Liberty and how to handle them -  **Managing Deployment Scripts without WAS ND**    |[Alasdair's "demystified" presentation](https://ibm.box.com/s/j73mi4fa9yv58vsdp3dyywehd9z72028) (internal) | 
| Issues to look out for, differences between WebSphere and Liberty and how to handle them -  **Deploying Liberty on VM’s (Collectives or HTTP Proxy)**  | [Kevin's lab](https://techzone.ibm.com/collection/64073133d59dc60018783816) (internal) | 
| Planning migration: Issues to look out for, differences between WebSphere and Liberty and how to handle them - **Transaction Propagation between Remote EJB’s not supported**   |[add resources here] Laura is writing blog post. Will add when published. | 
| Issues to look out for, differences between WebSphere and Liberty and how to handle them -  **How to configure Hardware Security Module (HSM) on z/OS on IBM Java on Liberty**    |[add resources here] | 
| Hands-on demos/labs | [Tech Zone demos, VMs, presentations](https://techzone.ibm.com/collection/64073133d59dc60018783816); [Liberty to VMs](https://techzone.ibm.com/collection/64073133d59dc60018783816); [Liberty to OCP](https://techzone.ibm.com/collection/liberty-container-deployment-with-cp4apps-on-openshift-pot) (internal) |
| How to migrate SOAP endpoints using JAX-RPC? | [Automating JAX-RPC source code migration](https://community.ibm.com/community/user/viewdocument/20250109-cab-session-automating-j?CommunityKey=1348d157-c61b-417f-928a-179c3d0ffccb&tab=librarydocuments) |
| How to migrate authentication using DatabaseServerLoginModule? | |
| How to validate migrated Filenet connections? | |
| How to migrate WebSphere SIBus JMS messaging? | |
| How to migrate hardcoded `InitialContext` or `java:global` lookups? | Some relevant info: Liberty does not support looking up EJBs remotely using the `java:global` name.  Instead, remote lookups must use the corbaname, so the lookup string must look like this: ```corbaname::test.ibm.com:2809#ejb/global/ExampleApp/ExampleModule/ExampleHomeBean!com.ibm.example.ExampleEJBHome corbaname:rir:#ejb/global/ExampleApp/ExampleModule/ExampleHomeBean!com.ibm.example.ExampleEJBHome```. `providerUrl` needs to be of the format `corbaname::<hostname>:<hostport>`. Then, to convert from the `java:global` name to the corbaname, you replace `java:` with `ejb/`. Depending on your interface, if it only contains a single "." character, then you will also need to escape the ".". More details and examples of using the corbanmae, including escaping may be found here: [Using enterprise JavaBeans with remote interfaces on Liberty](https://www.ibm.com/docs/en/was-liberty/core?topic=liberty-using-enterprise-javabeans-remote-interfaces) |
| How to migrate legacy Spring and Hibernate frameworks that don't support Java 17? Are there common pitfalls? | |
| What are the differences in WAR structure and classloader locations between tWAS and Liberty? | |
| Does it matter if some apps use javax and others use jakarta? Is it necessary to migrate fully to Jakarta 10? | |
| How to migrate clusters, in particular session management and failover logic? | |
| How to validate integrations after migration? | |
| How to update deployment pipelines for Liberty? | |
| How to manage third-party dependencies (JARs) in Liberty? | |
| How to learn about and get started with Maven builds and Liberty's dev tools? | |
| How to transition existing dashboards and alerts from WebSphere and other inputs to Liberty's JSON logging, MicroProfile Metrics, and OpenTelemetry? | |
| How to migrate certificates from WebSphere to Liberty's TLS setups for keyStore and SSL? | |
| How to transition WARs/EARs to Liberty? | |
| How to configure AD, LDAP, SPNEGO, SAML, OIDC on Liberty? | |
| Any compatibility issues to watch for moving from Java 8 (Oracle or IBM) to Java 17 (OpenJDK distributions)? | |
| How to optimize routing setup for HTTP routing (eg F5, NGINX, Apache mod_rewrite)? | |
| How to design continuous integration builds with Liberty's Maven plugin? | |



## Other topics (not covered above regardless if there are existing resources)
| Topic | Resources available (description, link, and type)|
| --- | --- |
| OSS libraries |[add resources here] | 
| Liberty case studies | (these should be organised/presented according to what they demo and/or by industry, etc so they're easily retrieved) [Modernizing Software Architecture with MicroProfile and Open Liberty](https://www.ibm.com/case-studies/blog/modernizing-software-architecture-with-microprofile-and-open-liberty); [Open Liberty in Action - Primeur’s data integration platform](https://openliberty.io/blog/2023/09/20/Primeur.html); [PowerM](https://www.ibm.com/case-studies/govt-dept-in-morocco); [Blue Cross Blue Shield of South Carolina](https://www.ibm.com/case-studies/bluecross-blueshield-of-south-carolina); [Redbridge](https://www.ibm.com/case-studies/redbridge); [FlowFactor](https://www.ibm.com/case-studies/flowfactor); [FlowFactor re InstantOn](https://www.ibm.com/new/announcements/ibm-websphere-liberty-announces-instanton-for-cloud-native-java); [Hera Spa](https://www.ibm.com/case-studies/hera-spa); [IDC report of dev efficiency with Liberty](https://www.ibm.com/account/reg/us-en/signup?formid=urx-52553); [Bernhardt](https://www.ibm.com/case-studies/bernhardt-furniture); [Alinma Bank](https://www.ibm.com/case-studies/alinma-bank-websphere-liberty); [Financial institution in Saudia Arabia](https://thechalkboards.com/websphere-liberty-and-the-value-of-websphere-hybrid-edition/); [Carey International](https://www.ibm.com/case-studies/carey-international); [Discover](https://www.ibm.com/think/insights/application-modernization-at-discover-the-need-to-modernize); [IBM CIO org](https://www.ibm.com/think/insights/ibm-cio-a-client-zero-to-application-modernization); [IBM CIO org 2](https://www.linkedin.com/pulse/modernizing-legacy-applications-kathryn-guarini/); [Canon Europe](https://www.ibm.com/case-studies/canoneuropevideo4); [GBM](https://www.ibm.com/case-studies/gbm);  | 
| Training - developers | [Liberty Developer Essentials badge](https://www.credly.com/org/ibm/badge/liberty-developer-essentials) (free badge developers can earn through Credly); [IBM Certified Developer – Cloud Native Java with IBM Liberty](https://www.ibm.com/training/certification/ibm-certified-developer-cloud-native-java-with-ibm-liberty-2023-C9004800) (certification exam) |
| Training - operations | [Liberty: Installation and Multi-Server Management](https://www.ibm.com/training/course/liberty-installation-and-multi-server-management-ZA191G) |
| Documentation | [Liberty docs (apply to Open Liberty and WebSphere Liberty](https://openliberty.io/docs/latest/overview.html); [WebSphere Liberty docs (for features only available in WebSphere Liberty)](https://www.ibm.com/docs/en/was-liberty/base?topic=overview-where-find-liberty-documentation) |
| What's new in Liberty? | [Open Liberty release blog posts](https://openliberty.io/guides/); [Quarterly webinars](https://community.ibm.com/community/user/groups/community-home/recent-community-events?communitykey=5c4ba155-561a-4794-9883-bb0c6164e14e); [Open Liberty LinkedIn page](https://www.linkedin.com/company/openlibertyio) |
| Online forums | [WebSphere & Liberty TechXchange community](https://community.ibm.com/community/user/communities/community-home?CommunityKey=5c4ba155-561a-4794-9883-bb0c6164e14e); [WebSphere & Liberty Customer Advisory Board (CAB) TechXchange community](https://community.ibm.com/community/user/groups/community-home?CommunityKey=1348d157-c61b-417f-928a-179c3d0ffccb&tab=groupdetails) |
| Videos | [Laura's backups of ExpertTV etc](https://ibm.box.com/s/p5oiyeke5f46wqxwsw3y7ow157feb5i3) (internal); [Grace's video audit](https://ibm.box.com/s/fanhkrkddgz8fd8y0zaob9df4xv0k83a) (internal) Videos cover topics listed on this whole page but all videos probably need updating. |