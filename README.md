# Awesome Microservices [![Awesome](https://cdn.rawgit.com/sindresorhus/awesome/d7305f38d29fed78fa85652e3a63e154dd8e8829/media/badge.svg)](https://github.com/sindresorhus/awesome)

A curated list of Microservice Architecture related principles and technologies.

## Table of Contents

- [Infrastructure](#infrastructure)
- [Frameworks / Runtimes](#frameworks--runtimes)
- [Service Toolkits](#service-toolkits)
  - [Polyglot](#polyglot)
  - [C](#c)
  - [C++](#c-1)
  - [C#](#c-2)
  - [Erlang VM](#erlang-vm)
  - [Go](#go)
  - [Haskell](#haskell)
  - [Java VM](#java-vm)
  - [Node.js](#nodejs)
  - [PHP](#php)
  - [Python](#python)
  - [Ruby](#ruby)
  - [Rust](#rust)
- [Frontend / UI](#frontend--ui)
- [Capabilities](#capabilities)
  - [API Gateways / Edge Services](#api-gateways--edge-services)
  - [Configuration & Discovery](#configuration--discovery)
  - [Workflow Orchestration](#workflow-orchestration)
  - [Elasticity](#elasticity)
  - [Job Schedulers / Workload Automation](#job-schedulers--workload-automation)
  - [Local Development](#local-development)
  - [Logging](#logging)
  - [Messaging](#messaging)
  - [Monitoring & Debugging](#monitoring--debugging)
  - [Reactivity](#reactivity)
  - [Resilience](#resilience)
  - [Security](#security)
  - [Serialization](#serialization)
  - [Storage](#storage)
  - [Testing](#testing)
- [Continuous Integration & Delivery](#continuous-integration--delivery)
- [Web API Modeling & Documentation](#web-api-modeling--documentation)
  - [Async](#async)
  - [GraphQL](#graphql)
  - [JSON](#json)
  - [REST](#rest)
- [Standards / Recommendations](#standards--recommendations)
- [Organization Design / Team Dynamics](#organization-design--team-dynamics)
- [Enterprise & Verticals](#enterprise--verticals)
- [Theory](#theory)
- [Articles & Papers](#articles--papers)
- [Sites & Organizations](#sites--organizations)
- [License](#license)
- [Contributing](#contributing)

---

## Infrastructure

* [Pulumi](https://www.pulumi.com/) - SDK for cloud native infrastructure as code. Use your favorite language to preview and manage updates to your apps and infrastructure, and continuously deploy to any cloud (no YAML required).

## Frameworks / Runtimes

* [Akka](https://akka.io/) - Toolkit and runtime for building highly concurrent, distributed, and resilient message-driven applications on the JVM.
* [Axon](https://www.axoniq.io/) `(c)` - End-to-end development and infrastructure platform for building and running DDD, CQRS and Event Sourcing applications on JVM.
* [Bun](https://bun.sh/) - Fast all-in-one JavaScript runtime.
* [Dapr](https://dapr.io/) - Open source runtime for writing highly performant microservices using any programming language.
* [Deno](https://deno.com/) - JavaScript, TypeScript, and WebAssembly runtime with secure defaults and a great developer experience.
* [Eclipse MicroProfile](https://microprofile.io/) - Open forum to optimize Enterprise Java for a microservices architecture.
* [Erlang/OTP](https://github.com/erlang/otp) - Programming language used to build massively scalable soft real-time systems with requirements on high availability.
* [Gleam](https://gleam.run/) - Friendly, type-safe functional language for building scalable systems.
* [GraalVM](https://www.graalvm.org/) - High-performance runtime that provides significant improvements in application performance and efficiency.
* [Helidon](https://helidon.io/) - Collection of Java libraries for writing microservices that run on a fast web core powered by Netty.
* [Micronaut](https://micronaut.io/) - Modern, JVM-based, full-stack framework for building modular, easily testable microservice applications.
* [Open Liberty](https://openliberty.io/) - Lightweight open framework for building fast and efficient cloud-native Java microservices.
* [SmallRye](https://smallrye.io/) - APIs and implementations tailored for cloud development, including Eclipse MicroProfile.
* [Spin](https://developer.fermyon.com/spin) - Open source framework for building and running fast, secure, and composable cloud microservices with WebAssembly.
* [Vert.X](https://vertx.io/) - Toolkit for building reactive applications on the JVM.

## Service Toolkits

### Polyglot

* [GRPC](https://grpc.io/) - High performance, open source, general RPC framework that puts mobile and HTTP/2 first.

### C

* [uSockets](https://github.com/uNetworking/uSockets) - Miniscule cross-platform eventing, networking & crypto for async applications.

### C++

* [Cap'n Proto RPC](https://capnproto.org/rpc.html) - Cap'n Proto C++ RPC implementation.
* [Poco](https://pocoproject.org/) - C++ class libraries for building network-based applications and servers.
* [uWebSockets](https://github.com/uNetworking/uWebSockets) - Simple, secure & standards compliant web server for demanding applications.

### C#

* [Awesome Microservices .NET Core](https://github.com/thangchung/awesome-dotnet-core) - Curated resources and tools for microservices in .NET.

### Erlang VM

#### Elixir

* [Phoenix](https://www.phoenixframework.org/) - Framework for building HTML5 apps, API backends and distributed systems.
* [Plug](https://github.com/elixir-plug/plug) - Specification and conveniences for composable modules between web applications.

#### Erlang

* [Cowboy](https://ninenines.eu/) - Small, fast, modular HTTP server written in Erlang.

### Go

* [Chi](https://github.com/go-chi/chi) - Lightweight, idiomatic and composable router for building Go HTTP services.
* [Echo](https://echo.labstack.com/) - Fast and unfancy HTTP server framework for Go.
* [Fiber](https://gofiber.io/) - Express inspired web framework built on top of Fasthttp.
* [Gin](https://gin-gonic.com/) - HTTP web framework written in Go.
* [Goa](https://goa.design/) - Design-based HTTP microservices in Go.
* [Go-zero](https://go-zero.dev/) - Web and rpc distributed system development framework.

### Haskell

* [Servant](https://www.servant.dev/) - Type-level web DSL.
* [Yesod](https://www.yesodweb.com/) - Haskell RESTful web framework.

### Java VM

#### Java

* [Armeria](https://armeria.dev/) - Open-source asynchronous HTTP/2 RPC/REST client and server library built on Netty, Thrift and gRPC.
* [Disruptor](https://lmax-exchange.github.io/disruptor/) - High-performance inter-thread messaging library.
* [Dropwizard](https://www.dropwizard.io/) - Java framework for developing ops-friendly, high-performance, RESTful web services.
* [Dubbo](https://dubbo.apache.org/) - High-performance, Java based RPC framework.
* [Quarkus](https://quarkus.io/) - Kubernetes Native Java stack tailored for OpenJDK HotSpot and GraalVM.
* [Spring Boot](https://spring.io/projects/spring-boot) - Framework for creating stand-alone, production-grade Spring based applications.

#### Kotlin

* [Http4k](https://www.http4k.org/) - Lightweight, functional HTTP toolkit written in pure Kotlin.
* [Ktor](https://ktor.io/) - Framework for building asynchronous servers and clients in connected systems using Kotlin.

#### Scala

* [Http4s](https://http4s.org/) - Minimal, idiomatic Scala interface for HTTP.
* [Play](https://www.playframework.com/) - High velocity web framework for Java and Scala.

### Node.js

* [Express](https://expressjs.com/) - Fast, unopinionated, minimalist web framework for Node.js.
* [Fastify](https://fastify.dev/) - Fast and low overhead web framework for Node.js.
* [Hono](https://hono.dev/) - Small, simple, and ultrafast web framework for the edge and multiple runtimes.
* [NestJS](https://nestjs.com/) - Progressive TypeScript framework for building efficient and scalable server-side applications with built-in microservices support.
* [tRPC](https://trpc.io/) - End-to-end typesafe APIs.

### PHP

* [API Platform](https://api-platform.com/) - API-first web framework on top of Symfony.
* [Hyperf](https://hyperf.io/) - Coroutine-based PHP microservices framework.

### Python

* [FastAPI](https://fastapi.tiangolo.com/) - Modern, high-performance web framework for building APIs with Python based on standard type hints.
* [Litestar](https://litestar.dev/) - Powerful, lightweight, and flexible ASGI framework for building APIs.

### Ruby

* [Hanami](https://hanamirb.org/) - Modern web framework for Ruby.
* [Ruby on Rails](https://rubyonrails.org/) - Web application framework in Ruby.

### Rust

* [Actix Web](https://actix.rs/) - Powerful, pragmatic, and extremely fast web framework for Rust.
* [Axum](https://github.com/tokio-rs/axum) - Ergonomic and modular web framework built with Tokio, Tower, and Hyper.
* [Tonic](https://github.com/hyperium/tonic) - Native Rust gRPC implementation over HTTP/2.

## Frontend / UI

* [htmx](https://htmx.org) - Library for composing hypermedia UIs from HTML fragments served by independent backend microservices.
* [Module Federation](https://module-federation.io/) - Architectural pattern and runtime for sharing code and micro-frontends.
* [Single-SPA](https://single-spa.js.org/) - JavaScript router for front-end microservices.

## Capabilities

### API Gateways / Edge Services

* [APISIX](https://apisix.apache.org/) - Dynamic, real-time, high-performance open-source cloud-native API gateway.
* [Emissary-ingress](https://www.getambassador.io/products/api-gateway) - Kubernetes-native API gateway built on Envoy Proxy.
* [Envoy](https://www.envoyproxy.io/) - Cloud-native high-performance edge and service proxy.
* [Kong](https://konghq.com/) - Open-source, cloud-native API gateway.
* [KrakenD](https://www.krakend.io/) - Stateless, high-performance API gateway.
* [Traefik](https://traefik.io/traefik/) - Cloud-native HTTP reverse proxy and load balancer.

### Configuration & Discovery

* [Consul](https://www.consul.io/) - Distributed service networking, discovery, and configuration.
* [CoreDNS](https://coredns.io/) - Flexible, plugin-driven DNS server for service discovery.
* [etcd](https://etcd.io/) - Distributed, reliable key-value store.
* [Nacos](https://nacos.io/) - Dynamic service discovery, configuration, and service management platform.
* [Spring Cloud Config](https://spring.io/projects/spring-cloud-config) - Server and client-side support for externalized configuration in a distributed system.
* [ZooKeeper](https://zookeeper.apache.org/) - Centralized service for configuration, naming, and distributed synchronization.

### Workflow Orchestration

* [Camunda](https://camunda.com/) - Process orchestration platform supporting BPMN and DMN workflows.
* [Inngest](https://www.inngest.com/) - Event-driven durable execution engine for background jobs and workflows.
* [Kestra](https://kestra.io/) - Open source event-driven, language-agnostic orchestration and scheduling platform.
* [Temporal](https://temporal.io/) - Durable execution platform for orchestrating fault-tolerant microservices.

### Elasticity

* [Hazelcast](https://hazelcast.com/) - Open source in-memory data-grid for distributing data and computation across servers, clusters, and geographies.
* [Ignite](https://ignite.apache.org/) - High-performance, integrated and distributed in-memory platform for computing and transacting on large-scale data sets in real-time.
* [Libp2p](https://libp2p.io/) - Framework and suite of protocols for building peer-to-peer network applications.
* [Valkey](https://valkey.io/) - High-performance open-source in-memory key-value datastore.

### Job Schedulers / Workload Automation

* [Apache Airflow](https://airflow.apache.org/) - Platform to programmatically author, schedule, and monitor workflows.
* [Celery](https://docs.celeryq.dev/) - Asynchronous task queue based on distributed message passing with scheduling support.
* [Nomad](https://www.nomadproject.io/) - Workload orchestrator to deploy and manage containers and non-containerized applications.

### Local Development

* [DevContainers](https://containers.dev/) - Open specification for containerized development environments.
* [Skaffold](https://skaffold.dev/) - Command-line tool for continuous development of Kubernetes applications.
* [Testcontainers](https://testcontainers.com/) - Lightweight instances of databases, message brokers, and services for local dev and testing.
* [Tilt](https://tilt.dev/) - Local development environment manager for multi-service Kubernetes apps.

### Logging

* [Fluent Bit](https://fluentbit.io/) - Fast and lightweight telemetry agent for logs, metrics, and traces.
* [Fluentd](https://www.fluentd.org/) - Open-source data collector for unified logging layers.
* [Grafana Loki](https://grafana.com/oss/loki/) - Horizontally scalable log aggregation system inspired by Prometheus.
* [Vector](https://vector.dev/) - High-performance observability data pipeline for logs and metrics.

### Messaging

* [Apache Kafka](https://kafka.apache.org/) - Distributed event streaming platform.
* [Apache Pulsar](https://pulsar.apache.org/) - Cloud-native, distributed messaging and streaming platform.
* [NATS](https://nats.io/) - High-performance, cloud-native messaging system.
* [RabbitMQ](https://www.rabbitmq.com/) - Open-source message broker.
* [Zenoh](https://zenoh.io/) - Pub/sub/query protocol unifying data in motion, data at rest, and computations.

### Monitoring & Debugging

* [Grafana](https://grafana.com/) - Open-source observability platform for metrics, logs, and traces.
* [Jaeger](https://www.jaegertracing.io/) - Open-source, end-to-end distributed tracing platform.
* [OpenTelemetry](https://opentelemetry.io/) - Observability framework for traces, metrics, and logs.
* [Prometheus](https://prometheus.io/) - Systems monitoring and alerting toolkit.

### Reactivity
* [Feldera](https://feldera.com) - Incremental view maintenance (IVM) engine built on DBSP that continuously computes SQL queries over changing data streams without full recomputation.
* [Project Reactor](https://projectreactor.io/) - Non-blocking reactive foundation for the JVM.
* [ReactiveX](https://reactivex.io/) - Cross-language API for asynchronous programming with observable streams.
* [RisingWave](https://risingwave.com) - Open-source, PostgreSQL-compatible distributed SQL streaming database for processing real-time event streams and maintaining incremental views.

### Resilience

* [Chaos Mesh](https://chaos-mesh.org/) - Cloud-native chaos engineering platform for Kubernetes.
* [LitmusChaos](https://litmuschaos.io/) - Cloud-native chaos engineering framework for Kubernetes.
* [Resilience4j](https://resilience4j.readme.io/) - Fault-tolerance library for Java providing circuit breakers, rate limiters, retries, and bulkheads.
* [Toxiproxy](https://github.com/Shopify/toxiproxy) - TCP proxy to simulate network and system conditions.

### Security

* [Cerbos](https://cerbos.dev/) - Authorization management system for authoring, testing, and deploying access policies.
* [Dex](https://dexidp.io/) - OpenID Connect provider and third-party OAuth 2.0 delegation service.
* [Keycloak](https://www.keycloak.org/) - Open-source identity and access management.
* [Open Policy Agent (OPA)](https://www.openpolicyagent.org/) - General-purpose policy engine.
* [ORY](https://www.ory.sh/) - Open source identity infrastructure and services.
* [SPIFFE / SPIRE](https://spiffe.io/) - Cloud-native workload identity framework.
* [Vault](https://www.vaultproject.io/) - Secrets management and encryption as a service.

### Serialization

* [Apache Avro](https://avro.apache.org/) - Data serialization system with schema evolution support.
* [CBOR](https://cbor.io/) - Concise Binary Object Representation.
* [Jackson](https://github.com/FasterXML/jackson) - High-performance JSON and data-processing suite for the JVM.
* [MessagePack](https://msgpack.org/) - Efficient binary serialization format.
* [Protocol Buffers](https://protobuf.dev/) - Language-neutral, platform-neutral mechanism for serializing structured data.

### Storage

* [Aerospike](https://aerospike.com/) - Real-time distributed NoSQL database.
* [CockroachDB](https://www.cockroachlabs.com/) - Cloud-native, distributed SQL database.
* [Couchbase](https://www.couchbase.com/) - Distributed NoSQL cloud database.
* [CrateDB](https://cratedb.com/) - Distributed SQL database for real-time analytics.
* [DuckDB](https://duckdb.org) - High-performance, in-process analytical SQL database system designed for fast local and embedded OLAP workloads.
* [Infinispan](https://infinispan.org/) - Concurrent distributed key/value datastore used for caching.
* [InfluxDB](https://www.influxdata.com/) - Scalable datastore for metrics, events, and real-time analytics.
* [TiDB](https://www.pingcap.com/tidb/) - Distributed, MySQL-compatible HTAP database.

### Testing

* [k6](https://k6.io/) - Open-source load testing tool.
* [Pact](https://pact.io/) - Consumer-driven contract testing framework.
* [WireMock](https://wiremock.org/) - API mocking and service virtualization tool.

## Continuous Integration & Delivery

* [Argo CD](https://argo-cd.readthedocs.io/) - Declarative, GitOps continuous delivery tool for Kubernetes.
* [Flux](https://fluxcd.io/) - Open and extensible continuous delivery solution for Kubernetes.
* [Tekton](https://tekton.dev/) - Cloud-native framework for creating CI/CD pipelines.

## Web API Modeling & Documentation

### Async

* [AsyncAPI](https://www.asyncapi.com/) - Specification for defining and documenting event-driven and asynchronous APIs.
* [CloudEvents](https://cloudevents.io/) - Specification for describing event data.

### GraphQL

* [Apollo Federation](https://www.apollographql.com/docs/federation/) - Architecture for composing multiple GraphQL microservices into a unified graph.
* [GraphQL](https://graphql.org/) - Query language for APIs.

### JSON

* [JSON Schema](https://json-schema.org/) - Vocabulary to annotate and validate JSON documents.

### REST

* [OpenAPI Specification](https://www.openapis.org/) - Standard, language-agnostic interface description for HTTP APIs.

## Standards / Recommendations

* [HTTP/2](https://www.rfc-editor.org/rfc/rfc9113) & [HTTP/3 (QUIC)](https://www.rfc-editor.org/rfc/rfc9114) - Transport and framing standards for service communication.
* [OAuth 2.0](https://www.rfc-editor.org/rfc/rfc6749) & [OpenID Connect](https://openid.net/specs/openid-connect-core-1_0.html) - Authorization and identity standards.
* [JSON Web Token (RFC 7519)](https://www.rfc-editor.org/rfc/rfc7519) - Compact claims representation format.
* [W3C Trace Context](https://www.w3.org/TR/trace-context/) - Standard headers for propagating distributed tracing context.

## Organization Design / Team Dynamics

* [Conway's Law](https://www.melconway.com/Home/Conways_Law.html) - Organizations design systems that mirror their communication structures.
* [Team Topologies](https://teamtopologies.com/) - Organizing teams and interaction modes to reduce cognitive load and enable flow.

## Enterprise & Verticals

* [microservices.io - Microservice Architecture Patterns](https://microservices.io/patterns/) - Practical patterns for decomposition, data, and deployment in enterprise systems.

## Theory

* [The Twelve-Factor App](https://12factor.net/) - Methodology for building portable, cloud-ready services.
* [CQRS](https://martinfowler.com/bliki/CQRS.html) & [Event Sourcing](https://martinfowler.com/eaaDev/EventSourcing.html) - Separating read/write models and persisting state changes as events.
* [CAP Theorem](https://en.wikipedia.org/wiki/CAP_theorem) - Trade-offs among consistency, availability, and partition tolerance.

## Articles & Papers

* [Microservices](https://martinfowler.com/articles/microservices.html) - Architectural overview by Martin Fowler and James Lewis.
* [Fallacies of Distributed Computing](https://en.wikipedia.org/wiki/Fallacies_of_distributed_computing) - Common false assumptions in distributed systems design.
* [Time, Clocks, and the Ordering of Events in a Distributed System](https://lamport.azurewebsites.net/pubs/time-clocks.pdf) - Foundational paper on logical clocks and event ordering.

## Sites & Organizations

* [Cloud Native Computing Foundation (CNCF)](https://www.cncf.io/) - Open-source software foundation for cloud-native computing.
* [microservices.io](https://microservices.io/) - Patterns catalog and architectural resources by Chris Richardson.

## License

[![CC0](https://mirrors.creativecommons.org/presskit/buttons/88x31/svg/cc-zero.svg)](https://creativecommons.org/publicdomain/zero/1.0/)

## Contributing

Contributions follow standard [Awesome](https://github.com/sindresorhus/awesome) curation guidelines.
