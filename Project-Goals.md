# QCluster Goals

This page is intended to outline the goals of QCluster. These goals should be considered with every code commit. 

## Should...

* Be easy to configure and implement vi SDK
* Be Lightweight
* Allow masterless configuration
* Support stateless services
* Support stateful services
* Register with a service registry if provided, default to individual service communication
* Language agnostic
* Multi-service (distinct) clustering
* Protocol Driven 
* Implement leader election among nodes (using raft protocol?)
* Provide metrics and telemetry out of the box

## Should not ...

* Be expensive or complicated to setup up or maintain
* Be heavy configuration of master 
* Detailed algorithms with partitioning
