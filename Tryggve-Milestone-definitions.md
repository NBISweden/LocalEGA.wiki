### M4 Deployment of _core functionality_ code base in a _production-like environment_ demonstrated - 2018-12

Demonstrating automated deployment of microservices that enables the core processes of **submitter access and upload**, **data ingestion**, and **data access**, in at least one type of hosting environment that is to be used in any of the production instances. Also demonstrating **data upload**, **data ingestion**, and **data access** functionality of the deployment(s).

**Core functionality** 

* Microservices
  - From _"LocalEGA"_
    - MQ, Inbox, Ingest, Mapper, Verify
  - From _EGA Data API_
    - DB, Key server, FileDatabase, Edge, RES

**Production-like environment**

* In at least one of Kubernetes, Openshift or Docker Swarm
* [_Security set-up definition?_]

### M7 At least one sensitive data archiving instance technically ready to join the Federated EGA - 2019-05

There exists a deployment that is ready to receive submission datasets, and upon messaging through the interfaces between Central EGA and the local instance, ingest uploaded datasets, and message back to Central EGA through the interfaces, to support the full data and metadata submission process of EGA.


