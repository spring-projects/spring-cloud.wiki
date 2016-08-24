Spring Cloud Brixton builds on Spring Boot 1.3.x. It adds the following new projects:

=== Spring Cloud Zookeeper
Service discovery and configuration management with Apache Zookeeper.

=== Spring Cloud Cloudfoundry
Integrates your application with Pivotal Cloudfoundry. Provides a service discovery implementation and also makes it easy to implement SSO and OAuth2 protected resources, and also to create a Cloudfoundry service broker.

=== Spring Cloud Cluster
Leadership election and common stateful patterns with an abstraction and implementation for Zookeeper, Redis, Hazelcast, Consul. (Now deprecated and superseded by Spring Integration.)

=== Spring Cloud Consul
Service discovery and configuration management with Hashicorp Consul.

=== Spring Cloud Sleuth
Distributed tracing for Spring Cloud applications, compatible with Zipkin, HTrace and log-based (e.g. ELK) tracing.

=== Spring Cloud Stream
Messaging microservices with Redis, Rabbit or Kafka. Simple declarative model to send and receive messages in a Spring Cloud app.

=== Spring Cloud Task
Short lived microservices. Simple declarative for adding both functional and non-functional features to Spring Boot apps.

=== Spring Cloud Zookeeper
Service discovery and configuration management with Apache Zookeeper.

Spring Cloud Brixton builds with Spring Boot 1.3.x but it should work with 1.4.x as well (we do compatibility tests and hope to be able to fix any issues that crop up).