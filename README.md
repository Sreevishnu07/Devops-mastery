# Mastering the Intricacies of DevOps 
**Update: Many Advanced Practicals for Puppet,Ansible,Nagios,Terraform are being added,scroll through to find the additions** 

A structured, hands-on journey into Docker, CI/CD, and production-grade DevOps workflows.

This repository documents practical implementations and internal understanding of:

- Docker and Dockerfiles
- Docker Compose
- Docker Swarm
- Container Networking
- CI/CD Pipelines
- GitHub Actions
- Jenkins
- Maven Workflows
- Puppet's Configuration Management

The focus is not just on using tools, but understanding how they operate internally and how they integrate into real-world deployment pipelines.

**Concept → Practical Implementation → Internal Breakdown → Documentation**

Every topic is studied, executed, analyzed, and recorded with intent.

---

## A Very Special Note

A special thanks to **Dr. Harpreet Kaur** mam for being the sole source of inspiration behind this journey.

What started as learning Docker gradually turned into more than 3 months of deep exploration, consistent practice, and countless hours of building and experimenting. From beginner-level concepts to advanced DevOps workflows, this repository represents a structured hands-on journey through real implementation and internal understanding.And **starting with a deep dive into Configuration Management and IaC**,manifesting that this journey to be even more fruitful.

**This journey includes:**

- A very large collection of practicals ranging from foundational to advanced concepts
- 14 special practicals built with dedicated repositories
- CI/CD integration included across repositories wherever applicable
- Architecture-level understanding alongside implementation

This **INT-332 course** has genuinely been one of the most special and impactful learning experiences throughout this process and my college life.
Thereby **INT-333 course** and its documentation would be done in the days to come.
This README is designed to provide the complete structure, navigation flow, and step-by-step organization of the repository so that every section can be explored systematically.

> **Make sure to check out the 12 Special Practicals section in the README.**

# DevOps / CI-CD / Docker / Microservices Practical Repository Collection

These 14 repositories are fully CI-CD enabled practical projects.  
Each project teaches a new real-world DevOps, Docker, Jenkins, GitHub Actions, deployment, scaling, microservices, or infrastructure concept through hands-on implementation.

---

## Special Practical Repositories

1. [Docker Compose Microservices Scaling](https://github.com/Sreevishnu07/docker-compose-microservices-scaling)

2. [Spring Boot + PostgreSQL DevOps Stack](https://github.com/Sreevishnu07/springboot-postgres-devops-stack)

3. [Docker WordPress + Nginx + MySQL](https://github.com/Sreevishnu07/docker-wordpress-nginx-mysql)

4. [React + Nginx Docker Deployment](https://github.com/Sreevishnu07/react-nginx-docker-deployment)

5. [Node + Mongo Microservices Docker](https://github.com/Sreevishnu07/node-mongo-microservices-docker)

6. [Docker Compose Service Dependency Healthcheck](https://github.com/Sreevishnu07/docker-compose-service-dependency-healthcheck)

7. [Microservices Docker CI-CD](https://github.com/Sreevishnu07/Microservices-Docker-CI-CD)

8. [Microservices API Gateway](https://github.com/Sreevishnu07/microservices-api-gateway)

9. [Fullstack CI-CD Pipeline](https://github.com/Sreevishnu07/fullstack-cicd-pipeline)

10. [Flask GHCR Pipeline](https://github.com/Sreevishnu07/flask-ghcr-pipeline)

11. [Maven CI Workflow](https://github.com/Sreevishnu07/maven-ci-workflow)

12. [Jenkins Practice 2](https://github.com/Sreevishnu07/jenkins-practice2)

13. [Jenkins Practice 3](https://github.com/Sreevishnu07/jenkins-practice3)

14. [Jenkins Practice 4](https://github.com/Sreevishnu07/Jenkins-practice4)

---

# Special Highlight Project — XAI Threat Detection System

A complete end-to-end Explainable AI threat detection project with:
- CI/CD pipeline integration
- EC2 cloud deployment
- Dockerized infrastructure
- Real-world deployment workflow
- Explainable AI based threat analysis(Gradcam++,Scorecam,Integrated Gradients)
- Production-style architecture(FastAPI,Streamlit and much more)

🔗 [XAI Threat Detection](https://github.com/Sreevishnu07/XAI-Threat-Detection)

---

## Unit 1: Docker Foundations and Advanced Practice

### Repository Learning Modules

**1.1** [Basics of Docker](./basicsdocker.pdf)

**1.2** [Continuation on My Progress on Docker](./Continuation%20on%20my%20progress%20on%20docker.pdf)

**1.3** [Docker Intermediates](./Docker%20intermediates.pdf)

**1.4** [Docker Practice and Advanced Work – Part 1](./Docker%20Practice%20and%20Advanced%20work-part%201.pdf)

**1.5** [Advanced Docker and Complete Practice – Part 2](./Advanced%20Docker%20and%20complete%20practice%20Part-2.pdf)

**1.6** [Advanced Docker and Final Practice](./Advanced%20Docker%20and%20final%20practice.pdf)

**1.7** [Mistakes Done and Learnings Made](./Mistakes%20done%20and%20learnings%20made.pdf)

**1.8** [Complete Practice of Docker with many scenarios (Part 1)](Complete%20Practice%20of%20Docker%20with%20many%20scenarios%20part1.pdf)

**1.9** [Docker Scenario Based Questions (Part 2)](./Docker%20Scenario%20Based%20questions%20part-2.pdf)

---

### Core Technical Domains Covered

#### Image Engineering

- Layer architecture and overlay filesystem
- Copy-on-write mechanism
- Build cache invalidation
- Tag mutability vs digest immutability
- Multi-stage builds

#### Networking

- Default vs user-defined bridge networks
- Docker embedded DNS
- Port publishing internals
- Host to Container communication
- Container to Container communication

#### Storage

- Named volumes
- Bind mounts
- Mount masking behavior
- Persistent data lifecycle
- Separation of image, container layer, and volume

#### Registry & Distribution

- Docker Hub vs GHCR
- Registry namespaces
- Token-based authentication
- Versioned image publishing
- Semantic versioning strategy

---

### Internal Understanding Developed

- How the Docker daemon handles image pulls and layer caching
- How namespaces and cgroups isolate container processes
- How overlay filesystems stack read-only layers with a writable layer
- How port binding routes traffic from host to container
- How volumes persist data independently of container lifecycle
- How multi-stage builds reduce final image size

---

### Practical Systems Built

- Custom image construction using multi-stage Dockerfiles
- MySQL container deployment with named volume persistence
- User-defined bridge network with inter-container DNS resolution
- Bind mount setup for live source code reflection
- Image tagging, versioning, and publishing to GHCR
- Final Armageddon deployment combining ENV, VOLUME, EXPOSE, semantic tagging, and registry push
- Debugging and iterating on broken builds — documented in the Mistakes and Learnings module

---

## Unit 2: Orchestration with Docker Compose, Networking and Swarm

### Introduction

With a solid understanding of individual containers, the next step is orchestration — managing multiple interconnected services as a single system.

This unit covers two layers of orchestration:

- **Docker Compose** — declarative multi-container management for local and single-host environments
- **Docker Swarm** — native clustering and distributed service orchestration across multiple nodes

Together, these tools bridge the gap between single-container execution and production-scale distributed systems.

---

### Repository Learning Modules

**2.1** [Complete Docker Compose Practice](./completeDockerComposePractice.pdf)

**2.2** [Docker Networking + Swarm Practicals](./Docker%20Networking%2BSwarm%20practicals.pdf)

**2.3** [Ultimate Docker Compose Practice: Extensive Multi-Service Interaction Scenarios](./Docker%20Scenario%20Based%20Questions-3.pdf)

---

### Core Technical Domains Covered

#### Multi-Container Architecture (Compose)

- Service abstraction
- Container dependency management
- Application-level structuring

#### Networking (Compose and Swarm)

- Default Compose network
- Embedded DNS-based service discovery
- Container to Container communication
- Host to Service exposure
- Overlay networks for cross-node communication in Swarm
- Ingress routing mesh

#### Storage

- Named volumes in Compose
- Data persistence across services
- Volume lifecycle independence
- Volume behavior in Swarm services

#### Configuration Management

- Environment variables
- YAML-based infrastructure definition
- Build vs Image strategies

#### Docker Swarm Orchestration

- Swarm initialization on a single node (manager setup)  
- Understanding service abstraction over containers  
- Creation of services using `docker service create`  
- Attaching services to overlay networks  
- Inter-service communication using service names (DNS)  
- Scaling services using replicas  
- Verification of load balancing across replicas  
- Understanding routing mesh through published ports  

---

### Internal Understanding Developed

- How Docker Compose translates YAML into container runtime instructions  
- How Docker automatically provisions networks for services  
- How DNS resolution replaces manual linking  
- How volumes decouple storage from containers  
- How multi-service systems behave during startup and shutdown  

- How Swarm uses service abstraction instead of direct container management  
- How routing mesh forwards incoming requests to available replicas  
- How load balancing distributes traffic across containers  
- How overlay networks enable communication between services  
- Difference between container-level and service-level networking  

---

### Practical Systems Built

- Node.js + MongoDB multi-container setup using Compose
- Service communication via internal DNS
- Persistent database using named volumes
- Port exposure and request routing
- Swarm cluster with manager and worker nodes
- Multi-replica service deployment with load balancing
- Rolling update with zero-downtime strategy
- Stack deployment from a Compose file into Swarm mode

---

### Compose and Swarm in the Bigger Picture

Docker Compose and Swarm together act as a bridge between:

- Single-container execution → Distributed multi-node systems
- Manual setup → Declarative infrastructure
- Local development → Production-ready architecture
- Single-host orchestration → Clustered service management

---

## Unit 3: Build Systems with Maven

### Introduction

After mastering containerization and orchestration, the next critical layer is build automation and dependency management.

Apache Maven plays a key role in:

- Structuring Java-based projects
- Managing dependencies efficiently
- Automating builds and packaging
- Integrating seamlessly with Docker-based workflows

---

### Repository Learning Modules

**3.1** [Complete Maven Mastery](./Complete%20Maven%20Mastery.pdf)

**3.2** [Maven Plugin and Packaging Practice](./Maven%20Final%20Armageddon-for%20pom%20practice.pdf)

**3.3** [Maven Final Practice](./Maven-final-armageddon.pdf)

---

### Core Technical Domains Covered

#### Project Structure & Lifecycle

- Standard directory layout
- Build lifecycle phases (validate → compile → test → package → install → deploy)
- Maven conventions over configuration

#### Dependency Management

- Transitive dependencies
- Dependency scopes (compile, provided, runtime, test)
- Conflict resolution (nearest definition strategy)

#### Build & Packaging

- JAR vs WAR packaging
- Plugins and goals
- Custom build configurations

#### POM (Project Object Model)

- XML structure and hierarchy
- GroupId, ArtifactId, Version
- Dependency declarations
- Plugin configuration

#### Integration with Docker

- Building artifacts for containerization
- WAR deployment into Tomcat containers
- Clean separation of build and runtime environments

---

### Internal Understanding Developed

- How Maven resolves dependencies from repositories
- How lifecycle phases map to actual build steps
- How plugins extend Maven functionality
- How builds become reproducible and consistent
- How Maven integrates into CI/CD pipelines

---

### Practical Systems Built

- Java Web Application (WAR packaging)
- Deployment on Tomcat using Docker
- Maven-based automated build pipeline
- Clean separation of source → artifact → container

---

### Maven in the Bigger Picture

Maven acts as a bridge between:

- Source code → Deployable artifact
- Manual compilation → Automated builds
- Local development → CI/CD pipelines

---

## Unit 4: CI/CD Pipelines (Automation & Deployment)

### Introduction

After mastering containerization, orchestration, and build systems, the final layer is automation — CI/CD.

CI/CD (Continuous Integration & Continuous Deployment) enables:

- Automated building, testing, and deployment
- Elimination of manual errors
- Faster and consistent delivery pipelines
- Production-grade DevOps workflows

---

### Repository Learning Modules

**4.1** [Complete CI/CD Mastery](./Complete-CI-CD-Mastery.pdf)

**4.2** [CI/CD Pipeline Implementation](./ci-cd-pipeline.pdf)

---

### Core Technical Domains Covered

#### Continuous Integration (CI)

- Automated build triggers on code push
- Maven-based build automation
- Dependency resolution in pipelines
- Artifact generation (JAR/WAR)

#### Continuous Deployment (CD)

- Automated Docker image creation
- Image tagging and versioning
- Push to container registry (GHCR/Docker Hub)
- Deployment-ready artifacts

#### Pipeline Architecture

- Workflow definition (GitHub Actions YAML)
- Job and Step execution model
- Event-based triggers (push, pull_request)
- Environment isolation (runners)

#### Docker + CI/CD Integration

- Build Docker images inside pipelines
- Multi-stage builds for optimization
- Registry authentication (tokens)
- Image publishing and version control

#### Automation & Reliability

- Eliminating manual build steps
- Reproducible deployments
- Version-controlled infrastructure
- Failure handling in pipelines

---

### Internal Understanding Developed

- How CI/CD pipelines execute step-by-step on remote runners
- How GitHub Actions converts YAML into executable workflows
- How build → test → package → dockerize → deploy flows work
- How artifacts move across stages
- How authentication enables secure registry access
- How pipelines ensure consistency across environments

---

### Practical Systems Built

- Maven-based automated build pipeline
- Docker image creation inside CI pipeline
- Image push to GitHub Container Registry (GHCR)
- Fully automated CI → CD workflow
- Version-controlled deployment process

---

### CI/CD in the Bigger Picture

CI/CD acts as the bridge between:

- Code → Automated Build → Deployment
- Manual execution → Fully automated pipelines
- Development → Production systems

---

## Unit 5: Jenkins Mastery (CI/CD Orchestration Engine)

### Introduction

After building a strong foundation in CI/CD pipelines, the next step is mastering Jenkins — a powerful automation server used to orchestrate complete DevOps workflows.

This unit focuses on:

- Understanding Jenkins architecture (Controller → Agent model)
- Building and managing CI/CD pipelines
- Integrating Maven and Docker into Jenkins workflows
- Executing distributed builds using agent nodes
- Understanding real-world pipeline execution and debugging

---

### Repository Learning Modules

**5.1** [Complete Jenkins Mastery (CI/CD)](./Complete%20Jenkins%20Mastery%28CI-CD%29.pdf)

---

### Core Technical Domains Covered

#### Jenkins Architecture

- Controller (master) vs Agent (node) model
- Distributed build execution
- Label-based node selection
- Workspace allocation per node

#### Pipeline Development

- Declarative pipeline syntax
- Stages and steps
- Post actions (success, failure, always)
- Pipeline structuring and readability

#### Maven Integration

- Tool configuration in Jenkins
- Automated build lifecycle execution
- Artifact generation (JAR/WAR)
- Build reproducibility

#### Docker Integration

- Running Docker commands inside pipelines
- Image build and container execution
- Container lifecycle management via Jenkins
- Debugging containerized applications

#### Distributed Builds (Nodes)

- Creating and configuring Jenkins agents
- Connecting agents using `agent.jar`
- Running pipelines on remote nodes
- Understanding node workspaces and execution flow

---

### Internal Understanding Developed

- How Jenkins schedules and distributes jobs
- How pipelines are executed step-by-step
- How tools like Maven and Docker integrate into CI/CD workflows
- How agent nodes handle execution independently
- How workspace isolation works across nodes
- How failures propagate through pipeline stages

---

### Practical Systems Built

- Jenkins pipeline for Docker command execution
- Maven-based build pipeline
- Maven + Docker integrated pipeline
- Fully automated CI/CD workflow
- Distributed pipeline execution using agent node

---

### Jenkins in the Bigger Picture

Jenkins acts as the bridge between:

- Source Code → Build → Containerization → Deployment
- Individual tools → Unified automation system
- Manual processes → Fully automated DevOps pipelines

---
## UNIT-6 Special Practicals(Final Armageddon preparation)

### Microservices Docker CI/CD-1

- [Design and Implementation of Docker Microservices with CI-CD](./Design%20and%20Implementation%20of%20Docker%20Microservices%20with%20CI-CD.pdf)

A hands-on implementation of a containerized microservices system using Docker Compose, consisting of NGINX (frontend), Node.js (backend), and MySQL (database). 

Includes a complete CI/CD pipeline using GitHub Actions with:
- MySQL integration testing (service readiness + API validation)
- Automated Docker image build and push to Docker Hub

Focus: service communication, reverse proxy, container networking, and real CI/CD workflow.

### Microservices Docker CI/CD-2

- [Production-Ready Dockerized Microservices with Nginx, Node.js, MongoDB & CI/CD Pipeline](./End_to_End_Docker_Nginx_Node_Mongo_CI_CD.pdf)

A hands-on implementation of a containerized microservices system using **Docker Compose**, consisting of **NGINX (frontend), Node.js (backend), and MongoDB (database)**.

Includes a complete **CI/CD pipeline using GitHub Actions** with automated service-level and integration testing, along with Docker image build and push.

Focus: reverse proxy routing, container networking, environment-based configuration, and real-world CI/CD workflow.

### WordPress Docker Deployment

- [WordPress Deployment with Nginx Reverse Proxy and MySQL](./WordPress%20Deployment%20with%20Nginx%20Reverse%20Proxy%20and%20MySQL.pdf)

A hands-on implementation of a **containerized WordPress application** using Docker Compose, consisting of **Nginx (reverse proxy)**, **WordPress (PHP-FPM backend)**, and **MySQL (database)**.

Includes practical setup of **service orchestration**, **reverse proxy configuration**, and **database connectivity**, along with persistent storage using Docker volumes.

Focus: reverse proxy routing, multi-container architecture, environment-based configuration, Docker networking, and real-world debugging of database connectivity issues.

### Multi-Node Docker Swarm Cluster

- [Multi-Node Docker Swarm Cluster with Distributed Service Orchestration](./Multi-Node%20Docker%20Swarm%20Cluster%20with%20Distributed%20Service%20Orchestration.pdf)

A hands-on implementation of a **distributed container orchestration system** using **Docker Swarm**, consisting of a **Manager node** and multiple **Worker nodes** simulated via Docker-in-Docker (dind).

Includes **service creation with replicas**, **dynamic scheduling**, **self-healing**, and **load balancing** using the ingress routing mesh.

Focus: cluster setup, service orchestration, task scheduling, routing mesh networking, and fault-tolerant distributed systems.

### Special Practicals – Jenkins CI/CD-1

- [Design and Implementation of a CI Pipeline using Jenkins, Maven, and Docker for Java Applications (done via both Pipeline script and Jenkinsfile)](Special%20practicals-Jenkins%20part%201.pdf)

A hands-on implementation of real-world CI/CD workflows using Jenkins, covering both UI-based Pipeline scripts and Jenkinsfile (Pipeline as Code) approaches.

Includes automated build, testing, Docker-based containerization, webhook-triggered execution, and email notifications for failure handling.

#### Special Practicals Covered:
**1.** Jenkins-Based Python CI Pipeline with Webhook Automation and Email Notifications  
**2.** Design and Implementation of a CI Pipeline using Jenkins, Maven, and Docker for Java Applications  

Focus: CI automation, pipeline design, containerized builds, GitHub integration, and production-style DevOps workflows.

### Special Practicals – Jenkins Distributed CI/CD-2

- [Jenkins Controller-Agent Architecture on AWS EC2](./Special%20Practicals%20Jenkins-2.pdf)

A hands-on implementation of a distributed Jenkins CI/CD architecture using a local Jenkins Controller and an AWS EC2 Ubuntu instance configured as a remote Agent node via SSH communication.

Includes secure SSH-based agent connectivity, remote build execution, Jenkins node configuration, environment variable management, Linux permission handling, and distributed job scheduling using node labels.

Focus: controller–agent architecture, Jenkins remoting, SSH authentication, distributed build execution, temporary directory management, Linux permissions, resource monitoring, and CI/CD fundamentals.

### Special Practicals - Dockerized React Vite application

- [Multi-Stage Dockerized React Vite Deployment using Nginx and CI Pipeline](./Multi-Stage%20Dockerized%20React%20Vite%20Deployment%20using%20Nginx%20and%20CI%20Pipeline.pdf)

A hands-on implementation of a containerized React Vite frontend application using a multi-stage Docker build and Nginx production server.

Includes Docker-based frontend build optimization, static asset serving, automated CI pipeline using GitHub Actions, and Docker Hub image publishing.

Focus: React Vite production builds, Nginx frontend hosting, Docker image optimization, containerized frontend deployment, and CI workflow automation.

### Dockerized Java Web Application Deployment

- [Dockerized Java Web Application Deployment Using Maven WAR and Apache-Tomcat](./Dockerized%20Java%20Web%20Application%20Deployment%20Using%20Maven%20WAR%20and%20Apache-Tomcat.pdf)

A hands-on implementation of a containerized Java web application using Maven, JSP, Apache Tomcat, and Docker, demonstrating the complete workflow from WAR generation to Tomcat-based deployment.

Includes practical setup of Maven project structure, WAR packaging, JSP rendering, Tomcat auto-deployment, Docker image creation, and containerized web hosting with port mapping.

Focus: Java web architecture, JSP and Servlets fundamentals, Apache Tomcat deployment lifecycle, Docker-based application containerization, WAR deployment mechanics, and real-world Java DevOps workflow understanding.

### Multi-Container Spring Boot + PostgreSQL Deployment

- [Multi-Container Orchestration of Spring Boot and PostgreSQL Using Docker Compose](Springboot-postgres-devops.pdf)

A hands-on implementation of a **containerized backend infrastructure** using Docker Compose, consisting of **Spring Boot (backend application)** and **PostgreSQL (database)**.

Includes practical setup of **Docker image building**, **service orchestration**, **healthchecks**, **persistent storage using Docker volumes**, and **environment-based configuration**.

Focus: multi-container architecture, Docker networking, containerized Java deployment, PostgreSQL integration, health monitoring, restart policies, and real-world backend infrastructure orchestration.

### Multi-Container Microservices Scaling Using Docker Compose and Nginx

- [Scaling Microservices for High Traffic Using Docker Compose and Nginx](Scaling%20Microservices%20for%20High%20Traffic%20Using%20Docker%20Compose%20and%20Nginx.pdf)

A hands-on implementation of a scalable containerized microservices infrastructure using Docker Compose, consisting of multiple Flask backend containers and an Nginx reverse proxy/load balancer.

Includes practical setup of Docker image building, horizontal container scaling, reverse proxy configuration, load balancing, Docker networking, healthchecks, restart policies, and service orchestration using Docker Compose.

Focus: microservices scalability, Docker bridge networking, Nginx load balancing, container orchestration, health monitoring, reverse proxy architecture, stateless backend deployment, and real-world high-traffic backend infrastructure design.

### Microservices API Gateway using Docker and Nginx

- [Implementation of a Microservices API Gateway using Docker Compose](./Implementation%20of%20a%20Microservices%20API%20Gateway%20using%20Docker%20Compose.pdf)

A hands-on implementation of a **containerized microservices infrastructure** using Docker Compose, consisting of an **Nginx API Gateway** and multiple backend microservices.

Includes practical setup of **reverse proxy architecture**, **container orchestration**, **Docker networking**, **service discovery**, **path-based routing**, and **multi-container communication** using Docker Compose.

Focus: API Gateway pattern, Nginx reverse proxy, Docker Compose orchestration, microservices communication, internal container networking, restart policies, and real-world DevOps-based backend infrastructure deployment.

### Docker Compose Based Multi-Container Web Application with Redis Persistence

- [Docker Compose Based Multi-Container Web Application with Redis Persistence](./Docker%20Compose%20Based%20Multi-Container%20Web%20Application%20with%20Redis%20Persistence.pdf)

A hands-on implementation of a containerized web infrastructure using Docker Compose, consisting of an Nginx frontend container, a Node.js backend service, and a Redis persistence layer.

Includes practical setup of container orchestration, Docker networking, Redis data persistence, inter-container communication, environment variable configuration, restart policies, and persistent storage management using Docker volumes.

Focus: Docker Compose orchestration, Redis persistence with AOF, multi-container communication, internal container networking, frontend-backend integration, persistent Docker volumes, restart policies, and real-world DevOps-oriented infrastructure deployment.

## Final Armageddon Deployment

A full production-style integration combining:

- Custom Dockerfile
- ENV configuration
- VOLUME declaration
- EXPOSE instruction
- Semantic tagging (1.0.0, latest)
- Publishing to GHCR
- Persistent storage
- Versioned deployment flow

Demonstrates:

- Image immutability
- Volume persistence across rebuilds
- Registry boundary control
- Deployment reproducibility

---

## Tools and Environment

- Docker Engine
- Dockerfiles
- Docker Compose
- Docker Swarm
- Alpine, Ubuntu, and other lightweight base images
- Multi-container application deployment and container networking
- MySQL
- PostgreSQL
- MongoDB
- Redis
- Containerized database deployments
- Git
- GitHub
- GitHub Container Registry (GHCR)
- Windows + Git Bash workflow
- Jenkins
- Maven
- GitHub Actions
- Amazon EC2 deployments
- CI/CD pipeline setup and automation
- DevOps Mastery project implementation involving Dockerized applications, Swarm orchestration, automated builds, container registries, database integration, and cloud deployments

---
# Start of INT333

## Unit 1: Puppet Configuration Management and Infrastructure Automation

### Introduction

After mastering containerization, orchestration, build automation, and CI/CD pipelines, the next critical layer is **Configuration Management**.

Puppet enables infrastructure to be managed declaratively, allowing servers to be configured, monitored, and maintained consistently across development, testing, and production environments.

This unit focuses not only on writing Puppet manifests but also on understanding how Puppet internally compiles catalogs, manages system state, structures reusable modules, and scales infrastructure automation.

---

## Repository Learning Modules

**1. Puppet Mastery Part-1**

- [Complete Puppet Mastery Part-1.pdf](Complete%20Puppet%20Mastery%20Part-1.pdf)

**Topics Covered**
- **1.1** Puppet Installation and Development Environment
- **1.2** Puppet Development in Isolation
- **1.3** Advanced Puppet Configuration
- **1.4** Managing Software Packages with Puppet
- **1.5** Designing and Deploying Custom Puppet Modules
- **1.6** Production-Style Puppet Modules
- **1.7** Parameterized and Reusable Puppet Modules
- **1.8** EPP Templates and Dynamic Configuration Generation

**2. Puppet Mastery Part-2**

- [Complete Puppet Mastery Part 2.pdf](Complete%20Puppet%20Mastery%20Part%202.pdf)

**Topics Covered**
- **2.1** Monitoring and Managing Apache Web Server Using Puppet
- **2.2** Deploying and Configuring a Secure Puppet Master-Agent Infrastructure
- **2.3** Centralized Configuration Management Using Puppet Master Catalogs

**3. Puppet Mastery Part-3 (Flagship Standalone Practical-1)**

- [Complete Puppet Mastery Part-3 (Flagship Standalone Practical).pdf](Complete%20Puppet%20Mastery%20Part-3%28Flagship%20standalone%20practical%29.pdf)

**Topics Covered**

- **3.1** Enterprise Dynamic Configuration Management Using Puppet Facts, EPP Templates, Parameterized Classes, and Centralized Modules
- **3.2** Dynamic Resource Management Using Facter and Structured Facts
- **3.3** Multi-Node Configuration with Parameterized Modules and Resource Relationships

4. **Puppet Mastery Part-4 (Standalone Flagship Practical-2)**

- [Complete Puppet Mastery Part-4 (Standalone Flagship Practical-2).pdf](./Complete%20Puppet%20Mastery%20Part-4%28Standalone%20Flagship%20practical-2%29.pdf)

**Topics Covered**

- **4.1** Enterprise Multi-Environment Configuration Management Using Puppet Production and Development Environments
- **4.2** Environment Isolation, Catalog Compilation, and Environment-Specific Module Deployment
- **4.3** Managing Multiple Puppet Agents with Independent Environments, Dynamic Templates, and Centralized Puppet Server

5. **Puppet Mastery Part-5 (Standalone Flagship Practical-3)**

- [Complete Puppet Mastery Part-5 (Standalone Flagship Practical-3).pdf](./Complete%20Puppet%20Mastery%20Part-5%28Standalone%20Flagship%20Practical-3%29.pdf)

**Topics Covered**

- **5.1** Enterprise Data-Driven Configuration Management with Hiera, Automatic Parameter Lookup (APL), and Multi-Environment Puppet

- **5.2** Hierarchical Data Management Using Node, Environment, and Common YAML Files with Automatic Parameter Lookup and Explicit Hiera Lookups

- **5.3** Centralized Multi-Environment Puppet Deployments with Data-Driven Modules, Environment Isolation, EPP Templates, and Dynamic Package Management

6. **Puppet Mastery Part-6 (Practical 15) (Flagship Practical-4)**

- [Puppet Mastery Part-6,Practical 15(Flaghsip Practical-4).pdf](<https://github.com/Sreevishnu07/Devops-mastery/blob/main/Puppet%20Mastery%20Part-6%2CPractical%2015(Flaghsip%20Practical-4).pdf>)

**Topics Covered**

- **6.1** Enterprise Data-Driven Puppet Automation Using Hiera, Automatic Parameter Lookup (APL), Facts, Parameterized Classes, and Multi-Layer Configuration Management
- **6.2** Advanced Custom Puppet Functions with Typed Parameters, Default Values, Validation, Conditional Logic, Structured Return Types, and True Function Composition
- **6.3** Production-Style Dynamic Configuration Using EPP Templates, OS-Aware Package and Service Management, Resource Relationships, Notifications, and End-to-End Catalog Deployment

7. **Puppet Mastery Part-7 (Flagship Practical-5)**

- [Puppet Mastery Part-7 (Flagship Practical-5).pdf](./Puppet%20Mastery%20Part-7%28Flagship%20practical-5%29.pdf)

**Topics Covered**

- **7.1** Enterprise Load Balancing Using HAProxy, Puppet-Managed Web Server Clusters, and Round-Robin Traffic Distribution
- **7.2** High-Availability Load Balancing with Backend Health Checks, Automatic Failover, Recovery, and Puppet-Enforced Service State
- **7.3** Data-Driven Horizontal Scaling Using Hiera, APL, Puppet Hashes, EPP Iteration, and Multi-Node HAProxy Backend Management

8. **Puppet Mastery Part-8 (Practical 17) — Ruby Foundations for Puppet, Puppet DSL, and Custom Function Integration**

- [Puppet Mastery Part-8(Ruby essentials).pdf](./Puppet%20Mastery%20Part-8%28Ruby%20essentials%29.pdf)

**Topics Covered**

- **8.1** Ruby Fundamentals for Puppet — Variables, Arrays, Hashes, Conditions, Methods, Blocks, and Iteration
- **8.2** Ruby Methods vs Puppet Custom Functions, Typed Parameters, Return Values, and Function-Based Configuration Logic
- **8.3** Understanding Puppet DSL, Ruby Influence, Catalog Compilation, and Integration of Custom Functions with Puppet Manifests

9. **Puppet Mastery Part-9 Extensive Practice-1: Production-Grade Puppet Infrastructure Orchestration: Dynamic Multi-Environment Configuration, Fact-Driven Automation and HAProxy Load Balancing**

- [Production-Grade Puppet Infrastructure Orchestration: Puppet-Mastery Part-9.pdf](https://github.com/Sreevishnu07/Devops-mastery/blob/main/Puppet%20Mastery%20Part-9.pdf)

**Topics Covered**

- **9.1** Dynamic Multi-Environment Puppet Configuration
- **9.2** Fact-Driven Automation with Facter and Custom Facts
- **9.3** HAProxy Load Balancing, Failover and extensive practice of modules,functions,hiera,epps.

10. **Puppet Mastery Part-10: Practical Scenarios — Puppet Infrastructure Management:**

- [Puppet Mastery Part-10 (Practical scenarios part-1).pdf](https://github.com/Sreevishnu07/Devops-mastery/blob/main/Puppet%20Mastery%20Part-10%28Practical%20scenarios%20part-1%29.pdf)

**Topics Covered**

- **10.1 Nginx & Apache Webpage Deployment:** Production-oriented web-server management using Puppet, including package/service management, VirtualHost configuration, EPP templates, default-site handling, and Puppet-managed symlinks.

- **10.2 Centralized User, Group, SSH Key & Sudo Management:** Data-driven Linux access management using Puppet modules, classes, Hiera/APL, SSH authorized keys, restricted sudo policies, EPP templates, resource relationships, and idempotency.

- **10.3 Cross-Platform Apache Virtual Host & Website Deployment:** Cross-platform Apache management using Puppet facts, Hiera/APL, EPP-generated VirtualHosts, OS-specific configuration paths, document-root deployment, Debian site enabling, service management, and Host-header-based website verification.

11. **Puppet Mastery Part-11 — Advanced Puppet Configuration Management, Automation, DSL Programming, and Web Application Deployment**

- [Puppet Mastery Part-11 (Practical scenarios part-2).pdf](https://github.com/Sreevishnu07/Devops-mastery/blob/main/Puppet%20Mastery%20Part-11.pdf)

**Topics Covered**

- **11.1 PostgreSQL Server Configuration, EPP Drop-In Management & Idempotent Database Provisioning**  
  Configured PostgreSQL through Puppet using package, service, file, `file_line`, EPP-based drop-in configuration, dependency management, and idempotent database creation.

- **11.2 Production-Grade Scheduled System Maintenance & Cron Job Automation**  
  Built a Puppet-managed maintenance workflow using scripts, file resources, cron scheduling, permissions, and Hiera-driven configuration to automate recurring system maintenance.

- **11.3 Puppet DSL Programming, Iteration and Functional Data Manipulation**  
  Practiced core Puppet DSL constructs including variables, typed parameters, conditionals, `case`, `unless`, `each`, `map`, `filter`, `reduce`, `with`, ranges, arrays, hashes, and lambda-based iteration.

- **11.4 End-to-End Web Application Deployment, User Management and Nginx Configuration Using Hiera and EPP**  
  Built a complete Puppet-managed web application deployment covering dedicated user creation, Nginx installation, directory and permission management, EPP-generated configuration and HTML, Hiera parameterization, service dependencies, `notify`-based refresh, stale-site removal, and public-IP verification.
  

12. **Special Armageddon Practicals**

- **12.1 Configuration-Driven Web Server Deployment with Puppet, Hiera, Facter, EPP Templates and Apache VirtualHosts**

   - [Final Armageddon Practical-1 (Puppet)](https://github.com/Sreevishnu07/Devops-mastery/blob/main/Final%20Armageddon%20Practical-1%28Puppet%29.pdf)

- **12.2 Master Practical on Configuration-Driven Infrastructure and Web Application Deployment**

   - [Puppet Mastery Part-12 (Special Practical-2)](https://github.com/Sreevishnu07/Devops-mastery/blob/main/Puppet%20Mastery%20Part-12(Special%20Practical-2).pdf)

    - **User, Group, SSH and Sudo Management**  
        Managed users, groups, SSH authorized keys, and Hiera-driven Sudo configurations with secure permissions and `visudo` validation.

    - **Automated System Maintenance and Cron Management**  
        Configured application log directories and Puppet-managed Cron jobs for automated cleanup of logs older than 7 days.

    - **Nginx Web Application Deployment and Advanced Puppet Automation**  
        Deployed an Nginx web application using Hiera, Facts, EPP templates, custom functions, resource relationships, service management, and configuration-             driven deployment.

## Core Technical Domains Covered

### Puppet Fundamentals

- Declarative Infrastructure as Code
- Resources and Resource Types
- Desired State Configuration
- Idempotency
- Puppet Manifests
- Catalog Compilation
- Puppet Language Fundamentals

### Puppet Configuration

- `puppet.conf`
- Main, Agent and Master configuration sections
- Environment management
- Module path configuration
- Configuration precedence
- Puppet CLI utilities
- Manifest validation and debugging

### Package Management

- Package resources
- Package providers
- APT provider abstraction
- Package installation, removal and updates
- Version management
- Provider architecture

### Module Development

- Standard Puppet module structure
- `init.pp`
- Multiple manifest organization
- Namespaces
- Production-style module architecture
- Separation of responsibilities

### Parameterized Modules

- Typed parameters
- String, Integer and Boolean data types
- Default parameter values
- Class declarations
- Parameter forwarding
- Variable interpolation

### EPP Templates

- Embedded Puppet (EPP)
- Dynamic configuration generation
- Template rendering
- Passing variables into templates
- Separation of logic and configuration
- Production configuration management

### Service Management

- Package-Service relationships
- Service lifecycle management
- Automatic startup configuration
- Configuration enforcement
- Idempotent service management

---

## Internal Understanding Developed

- How Puppet compiles manifests into catalogs.
- How resources are evaluated against the current system state.
- How providers abstract operating-system-specific implementations.
- How Puppet enforces idempotency through desired state reconciliation.
- How Puppet discovers modules using `modulepath`.
- How `include` automatically loads `manifests/init.pp`.
- How namespaces organize enterprise-scale Puppet modules.
- How parameterized classes enable reusable infrastructure code.
- How parameters are forwarded between multiple classes.
- How EPP templates generate dynamic configuration files.
- Difference between static files and dynamically rendered templates.
- Production practices followed by official Puppet Forge modules.
- Difference between declarative configuration management and imperative system administration.

---

## Practical Systems Built

- Puppet standalone development environment
- Custom Puppet module from scratch
- Production-style multi-class Puppet module
- Automated package management
- File and configuration management
- Parameterized reusable modules
- Dynamic configuration generation using EPP templates
- Service management automation
- Idempotent infrastructure validation
- Enterprise-style module architecture

---

## Puppet in the Bigger Picture

Puppet acts as the bridge between:

```
    Manual Server Administration
                ↓
    Infrastructure as Code
                ↓
Individual Server Configuration
                ↓
Enterprise Configuration Management
                ↓ 
      Imperative Administration
                ↓
Declarative Desired State Management
                ↓
      Static Configuration
                ↓
Reusable Parameterized Infrastructure
                ↓
        Manual Changes
                ↓
Consistent Automated Infrastructure
```

---

## Unit 2: Nagios Monitoring, Observability and Production Alerting

### Introduction

After mastering configuration management and infrastructure automation with Puppet, the next critical layer is **Infrastructure Monitoring and Observability**.

Nagios enables infrastructure and services to be continuously monitored, allowing administrators to detect failures, track service health, manage state transitions, and receive automated alerts before issues impact production systems.

This unit goes beyond basic monitoring configuration and focuses on **production-oriented monitoring practices, custom plugin development, service reliability, alerting workflows, troubleshooting, and real-world infrastructure scenarios**.

The practicals progressively move from **Nagios fundamentals to advanced monitoring architecture, integrations, automation, observability, and production-grade operational scenarios**, building the skills required to design and manage reliable monitoring systems.

---

1. **Nagios Monitoring, Service Management and Custom Plugin Development**

- [Nagios Mastery Part-1: Complete Monitoring, Alerting and Custom Plugin Practical Documentation](https://github.com/Sreevishnu07/Devops-mastery/blob/main/Nagios%20Mastery%20Part-1.pdf)

**Topics Covered**

- **1.1 Nagios Monitoring Infrastructure Deployment:** Installation and configuration of Nagios Core, prerequisite setup, compilation and deployment, web interface configuration, host and service definitions, monitoring concepts, plugins, checks, scheduling, and Nagios architecture.

- **1.2 Advanced Service Monitoring, State Management and Web Interface:** Production-oriented service monitoring using Nagios, including service templates, command definitions, plugin arguments, check/retry intervals, SOFT and HARD states, recovery handling, flapping detection, acknowledgements, downtime, and service management through the Nagios Web Interface.

- **1.3 Custom Nagios Plugins and End-to-End Email Alerting:** Development and integration of Bash-based custom plugins for Apache2 and Nginx monitoring, Nagios exit codes and argument handling, response-time thresholds, meaningful plugin output, and production-style **PROBLEM/RECOVERY notifications using Postfix and Amazon SES**, including Nagios notification macros and email delivery validation.

2. **Custom Nagios Plugin Development and Threshold-Based Monitoring**

- [Nagios Mastery Part-2: Custom Plugin Development, Threshold Monitoring and Nagios Integration](https://github.com/Sreevishnu07/Devops-mastery/blob/main/Nagios%20Mastery%20Part-2.pdf)

**Topics Covered**

- **2.1 Production-Grade Custom Python HTTP Monitoring Plugin with `requests`, Response-Time Thresholds and Nagios Integration:** Development of a Python-based Nagios plugin using `requests` for HTTP health checks, response-time measurement, configurable WARNING/CRITICAL thresholds, exception handling, HTTP status validation, and Nagios-compatible exit codes.

- **2.2 Production-Style Custom Bash Disk Usage Monitoring Plugin with Dynamic Filesystem Thresholds and Nagios Integration:** Development of a Bash plugin for filesystem utilization monitoring using `df`, with configurable filesystem paths and WARNING/CRITICAL thresholds, explicit Nagios exit-code handling, meaningful plugin output, and integration through Nagios command and service definitions.

- **2.3 Custom Bash Load Monitoring Plugin with `getopts`, Threshold-Based Alerting and Nagios `$ARG$` Integration:** Development of a Bash load-average monitoring plugin using `getopts` for `-w` and `-c` threshold arguments, `/proc/loadavg` for system load data, Nagios state mapping, and end-to-end argument passing from `localhost.cfg` through `commands.cfg` using `$ARG1$`–`$ARG4$`.

3. **Production-Grade Distributed and Web Application Monitoring with Nagios Core**

- [Nagios Mastery Part-3:Production-Grade Distributed and Web Application Monitoring with Nagios Core and NCPA](https://github.com/Sreevishnu07/Devops-mastery/blob/main/Nagios%20Mastery%20Part-3.pdf)

**Topics Covered**

**Distributed Nagios Monitoring with Remote Host Checks and Custom Plugin Execution**

- **3.1.1 NCPA-Based Remote Host Monitoring:** Installed and configured NCPA on a remote Ubuntu host and established secure Nagios Master-to-agent communication over TCP 5693.
- **3.1.2 Remote Metrics and Service Monitoring:** Monitored CPU, memory, disk and Nginx service state using `check_ncpa.py`, NCPA APIs and reusable `$ARG1$` command configuration.
- **3.1.3 Remote Custom Plugin Execution:** Executed a custom Bash monitoring plugin remotely through NCPA, including permissions, `nagios` execution user and log-access configuration.

**Production-Grade Web Server Monitoring with Nagios: Service Health, HTTP Availability, Application Validation and Log-Based Failure Detection**

- **3.2.1 Web Server & HTTP Monitoring:** Monitored remote Nginx service health through NCPA and implemented a Python HTTP availability plugin for status, connectivity, timeout and response-time monitoring.
- **3.2.2 Application Validation:** Deployed a JSON health endpoint and developed a Python plugin to validate application and database health beyond a simple HTTP 200 response.
- **3.2.3 Log-Based Failure Detection:** Developed a Bash Nginx log-monitoring plugin and executed it remotely through NCPA, including log permissions, threshold-based alerting, failure injection, recovery and notification validation.

4. **Production-Grade End-to-End Observability of a Distributed Web Application Stack: Nginx Reverse Proxy, Flask Application, PostgreSQL Database and Two-Server Infrastructure**

- [Nagios Mastery Part-4: End-to-End Monitoring of a Live Two-Server Nginx, Flask, PostgreSQL Stack](https://github.com/Sreevishnu07/Devops-mastery/blob/main/Nagios%20Mastery%20Part-4-End%20to%20End%20Monitoring%20of%20a%20Live%20Two-Server%20Nginx%2CFlask%2CPostgreSQL%20Stack.pdf)

**Topics Covered**

**Production-Grade Two-Server Infrastructure Monitoring with NCPA**

- **4.1 Module 1 — Initial NCPA Discovery and WEB-01 Infrastructure Monitoring:** Performed NCPA discovery and manual checks on WEB-01 and configured production-style monitoring for CPU, memory, root-disk usage and Nginx service health through Nagios Core.

- **4.2 Module 2 — Initial NCPA Discovery and DB-01 Infrastructure Monitoring:** Deployed and validated NCPA monitoring on DB-01 and configured centralized Nagios monitoring for database-server CPU, memory, root-disk usage and PostgreSQL service state.

**PostgreSQL Database Monitoring and Application Health**

- **4.3 Module 3 — PostgreSQL Setup in DB-01:** Deployed PostgreSQL on DB-01, configured the `vish_db` database and monitoring credentials, established remote PostgreSQL connectivity from Nagios Master and validated database availability using standard Nagios PostgreSQL checks.

- **4.4 Module 4 — Custom Python PostgreSQL Application-Health Monitoring:** Developed a custom Python Nagios plugin to perform real PostgreSQL connectivity and application-level database validation by executing queries against `vish_db`, measuring query response time and implementing Nagios OK/WARNING/CRITICAL/UNKNOWN states.

**End-to-End WEB-01 ↔ DB-01 Application Integration**

- **4.5 Module 5 — WEB-01 ↔ DB-01 Application Integration:** Built and integrated a live Flask web application on WEB-01 with PostgreSQL on DB-01 through a production-style Nginx reverse-proxy architecture, implemented `/`, `/health` and `/api/status` endpoints and established end-to-end application-to-database communication.

- **4.6 Module 6 — End-to-End Web Application Monitoring:** Developed application-specific Python Nagios plugins for HTML content validation, application health validation and API-level validation, monitoring the complete path from HTTP request through Nginx and Flask to PostgreSQL-backed application data.

- **4.7 Module 7 — Production Failure Detection, SOFT/HARD States and Recovery:** Performed controlled failure injection and recovery testing across the web application and infrastructure stack, validated Nagios SOFT/HARD state transitions, threshold-based alerting, recovery detection and notification behaviour.

**Flagship Architecture**

```text
                         Nagios Master
                        /             \
                       /               \
                 NCPA Monitoring    NCPA + DB Checks
                     /                   \
                  WEB-01               DB-01
                    |                     |
              Nginx :80             PostgreSQL :5432
                    |                     |
              Flask Application       vish_db
                    |                     |
                    └────── Database ─────┘
                         Communication

             HTTP → Nginx → Flask → PostgreSQL
                      ↓
                 Nagios Monitoring

```
---

## Unit 3: Infrastructure as Code with Terraform

### Introduction

Terraform is an Infrastructure as Code (IaC) tool used to define, provision, and manage infrastructure through declarative configuration(**This and Ansible would be the most important set of tools that i would be studying in depths for INT333**)

It enables infrastructure to be managed consistently as code, supporting repeatable deployments, controlled changes, and reliable infrastructure lifecycle management across cloud environments.

The overall Terraform mastery roadmap will progress toward **production-grade cloud architecture, reusable infrastructure modules, multi-environment deployments, networking, security, and scalable infrastructure design**.

Further topics will include **remote state and state locking, advanced AWS architectures, VPCs and subnet design, load balancing, high availability, databases, and infrastructure lifecycle operations**.

The roadmap will then integrate Terraform with **Ansible, Puppet, and Nagios**, followed by CI/CD pipelines, automated provisioning and configuration, monitoring, drift detection, failure recovery, and end-to-end production scenarios.

---

1. **Terraform Local Resource Lifecycle and State Management, AWS EC2 Provisioning, and Parameterized AWS Infrastructure**

- [Terraform Mastery Part-1: Complete Terraform Infrastructure Provisioning and Automation Documentation](https://github.com/Sreevishnu07/Devops-mastery/blob/main/Terraform%20Mastery%20Part-1.pdf)

**Topics Covered**

- **1.1 Terraform Local Resource Lifecycle and State Management:** Created and managed a local file resource using Terraform, and practiced the `init`, `plan`, `apply`, and `destroy` workflow. Examined how Terraform state records the managed resource and how Terraform identifies that no changes are required when configuration and state are in sync.

- **1.2 Terraform AWS EC2 Provisioning:** Set up local AWS CLI authentication and verified the active AWS identity, configured the AWS provider, and used Terraform to discover an Ubuntu AMI and provision an EC2 instance. Applied and verified the deployment in AWS, inspected the instance details, and destroyed the instance through Terraform.

- **1.3 Parameterized AWS Infrastructure Using Terraform Variables, Outputs, Locals and Data Sources:** Organized the configuration into separate Terraform files and used variables and `terraform.tfvars`, locals and common tags, an Ubuntu AMI data source, and outputs for instance details. Provisioned an EC2 instance with a locally generated SSH key pair and AWS key-pair resource, configured a security group for SSH access, applied the infrastructure, and successfully connected to the Ubuntu instance over SSH.

2. **Flagship Practical-1 (Terraform Mastery Part-2): Production-Grade AWS VPC Networking with Terraform: Multi-AZ Architecture, Public and Private Subnet Segmentation, Internet Gateway Routing, Secure SSH-Enabled EC2 Provisioning, and Infrastructure-as-Code Lifecycle Management**

- [Flagship Practical-1 (Terraform Mastery Part-2): Production-Grade AWS VPC Networking with Terraform](https://github.com/Sreevishnu07/Devops-mastery/blob/main/Flagship%20Practical-1(Terraform%20Mastery%20Part-2).pdf)

**Topics Covered**

- **2.1 Production-Grade Multi-AZ VPC Design and Subnet Segmentation:** Designed and provisioned a custom AWS VPC using the `10.0.0.0/16` CIDR block, then divided its address space into four non-overlapping `/24` subnets—two public and two private—across `ap-south-1a` and `ap-south-1b`. Configured subnet-level settings and associations to establish a structured, multi-AZ network foundation with clear separation between internet-facing and internal resources.

- **2.2 Internet Gateway Connectivity, Route Tables, and Network Security:** Created and attached an Internet Gateway, configured dedicated public and private route tables, and associated the appropriate subnets with each table. Established the public default route (`0.0.0.0/0`) through the Internet Gateway while keeping the private route table without a direct internet default route. Provisioned a VPC security group with SSH access restricted to the administrator's public IPv4 address using a `/32` CIDR rule.

- **2.3 Terraform-Based EC2 Provisioning, SSH Access, and Infrastructure Verification:** Organized the deployment using Terraform variables, `terraform.tfvars`, locals and common tags, an Ubuntu AMI data source, an AWS key-pair resource, and outputs. Provisioned an Ubuntu EC2 instance in the public subnet with a public IPv4 address, inspected the resulting VPC resource map and AWS resource configuration, and used Terraform plan, apply, state, and output commands to review and validate the infrastructure deployment.


3. **Flagship Practical-2 (Terraform Mastery): End-to-End AWS Infrastructure Automation and Enterprise-Style Nagios Monitoring with Terraform: VPC Networking, Subnet Design, Internet Gateway Routing, Custom Security Groups, SSH-Enabled EC2 Provisioning, Automated Bootstrap Configuration, Nagios Core Deployment, NRPE-Based Remote Monitoring, Apache Dashboard, and Live Infrastructure Health Checks**

- [Flagship Practical-2 (Terraform Mastery): End-to-End AWS Infrastructure Automation and Enterprise-Style Nagios Monitoring with Terraform](https://github.com/Sreevishnu07/Devops-mastery/blob/main/Flagship-Practical-2(Terraform%20Mastery)%20Terraform-AWS-VPC-EC2-Nagios-NRPE-Monitoring-Automation.pdf)

**Topics Covered**

- **3.1 AWS VPC Networking, Subnet Architecture, Internet Gateway Routing, and Custom Security Groups:** Designed and provisioned a custom AWS VPC using the `10.20.0.0/16` CIDR block and a dedicated `10.20.1.0/24` subnet in `ap-south-1a`. Configured an Internet Gateway, public route table, `0.0.0.0/0` default route, and subnet-route-table association to establish internet connectivity. Implemented custom security groups for the Nagios master and monitored target, configuring SSH (TCP 22), HTTP (TCP 80), NRPE (TCP 5666), ICMP Echo Request (Type 8), and outbound traffic rules with appropriate source restrictions. Established private communication between the monitoring server and target using stable private IPv4 addresses (`10.20.1.10` and `10.20.1.20`) while enabling controlled public access to the Nagios dashboard and administrative SSH connections.

- **3.2 Terraform-Based EC2 Provisioning, SSH Access, Automated Bootstrap Configuration, and Infrastructure Lifecycle Management:** Structured the infrastructure using Terraform configuration files, including provider configuration, variables, `terraform.tfvars`, local values, common resource tags, data sources, compute resources, and outputs. Provisioned Ubuntu 22.04 EC2 instances for the Nagios monitoring master and target, configured AWS key-pair resources, SSH authentication, instance networking, security group associations, and EBS root volumes. Automated software installation and server configuration using EC2 `user_data` bootstrap scripts, installing and configuring Apache, Nagios Core, monitoring plugins, and NRPE without manually provisioning the monitoring stack. Utilized `terraform init`, `terraform validate`, `terraform plan`, `terraform apply`, Terraform state and output commands, and resource replacement workflows to manage infrastructure, inspect configuration drift, understand replacement-triggering attributes, and verify deployed AWS resource IDs, private IPs, and dynamically assigned public IPs.

- **3.3 End-to-End Nagios Core Deployment, NRPE-Based Remote Monitoring, Apache Dashboard, and Live Host and Service Health Checks:** Deployed and configured a functional Nagios master-agent monitoring architecture, defining the monitored host and service objects, Nagios command definitions, configuration file inclusion, and remote monitoring checks. Configured the NRPE server on the target with `allowed_hosts`, TCP port `5666`, and fixed command aliases for remote load-average and disk-space monitoring, including `check_load` and `check_disk` with configured warning and critical thresholds. Integrated direct master-side `check_ping` and `check_http` checks using ICMP and HTTP, alongside NRPE-based remote checks, and configured Apache-hosted Nagios CGI dashboard access with appropriate network and web-server access restrictions. Validated Nagios configuration, verified NRPE connectivity and service execution, troubleshot ICMP access, HTTP reachability, NRPE command-definition and argument-parsing issues, and confirmed successful end-to-end monitoring of target1 with UP host status and operational PING, HTTP, NRPE Load, and NRPE Disk checks through the live Nagios web dashboard.

4. **Flagship Practical-3 (Terraform + Puppet + Nagios): End-to-End AWS Infrastructure Orchestration, Configuration Management, and Enterprise-Grade Monitoring with Terraform, Puppet, and Nagios: Multi-AZ VPC Architecture, Public Subnet Segmentation, Internet Gateway Routing, Secure EC2 Provisioning, Automated Infrastructure Bootstrap, Puppet Master–Agent TLS Authentication, Restricted Certificate Autosigning, Declarative Apache and NRPE Configuration Management, Remote Plugin Execution, Automated Service Enforcement, Nagios Core Integration, Real-Time Host and Service Health Monitoring, Failure Detection, and Infrastructure Recovery**

- [Flagship Practical-3 (Terraform + Puppet + Nagios): End-to-End AWS Infrastructure Orchestration, Configuration Management, and Enterprise-Grade Monitoring with Terraform, Puppet, and Nagios](https://github.com/Sreevishnu07/Devops-mastery/blob/main/Flagship-Practical-3\(Terraform%2BPuppet%2BNagios\)-AWS-Infrastructure-Configuration-Monitoring-Automation.pdf)

**Topics Covered**

- **4.1 AWS VPC Networking, Multi-AZ Subnet Architecture, Internet Gateway Routing, and Custom Security Groups:** Designed and provisioned a custom AWS VPC using the `10.30.0.0/16` CIDR block with dedicated `10.30.1.0/24` and `10.30.2.0/24` public subnets across `ap-south-1a` and `ap-south-1b`. Configured an Internet Gateway, shared public route table, `0.0.0.0/0` default route, and subnet-route-table associations to establish internet connectivity for both the Puppet-Nagios master and monitored Puppet agent. Implemented custom security groups for the master and agent, configuring SSH (TCP 22), HTTP (TCP 80), Puppet Server (TCP 8140), NRPE (TCP 5666), ICMP Echo Request, and outbound traffic rules with appropriate source restrictions. Established private communication between the master and agent using stable private IPv4 addresses (`10.30.1.10` and `10.30.2.10`) while enabling controlled public access for administrative SSH connections and the Nagios web dashboard.

- **4.2 Terraform-Based EC2 Provisioning, SSH Access, Automated Infrastructure Bootstrap, and Infrastructure Lifecycle Management:** Structured the infrastructure using Terraform configuration files, including provider configuration, variables, `terraform.tfvars`, local values, common resource tags, data sources, compute resources, security groups, SSH key-pair resources, and outputs. Provisioned Ubuntu EC2 instances for the Puppet-Nagios master and Puppet agent, configured AWS key-pair resources, SSH authentication, fixed private IP addresses, public networking, security group associations, and gp3 EBS root volumes. Automated infrastructure initialization using EC2 `user_data` bootstrap scripts, installing and configuring Nagios Core, Apache, Puppet Server, Puppet Agent, NRPE, and required monitoring plugins without manually provisioning the base infrastructure. Utilized `terraform init`, `terraform validate`, `terraform plan`, `terraform apply`, Terraform state and output commands, resource replacement workflows, and bootstrap logging to manage infrastructure, verify resource creation, inspect deployed AWS resource IDs and network addresses, and troubleshoot automated provisioning failures.

- **4.3 Puppet Master–Agent Configuration Management, TLS Authentication, Restricted Certificate Autosigning, Declarative Service Enforcement, and Automated Configuration:** Deployed a Puppet Master–Agent architecture with Puppet Server on the monitoring master and Puppet Agent on the monitored EC2 instance. Configured Puppet master and agent hostnames, private network resolution, Puppet configuration files, production environment settings, certificate identities, and TLS-based Master–Agent authentication. Implemented restricted certificate autosigning for the `puppet-agent` node instead of unrestricted certificate approval. Created Puppet manifests to declaratively manage Apache, Nagios NRPE, monitoring plugins, `/etc/nagios/nrpe.cfg`, and the Apache web content, including package installation, service enablement, service state enforcement, NRPE command definitions, `allowed_hosts`, TCP port `5666`, and load and disk monitoring thresholds. Validated successful Puppet catalog application and verified that Puppet enforced the required Apache and NRPE service configuration on the monitored agent.

- **4.4 End-to-End Nagios Core, NRPE, Puppet Integration, and Live Infrastructure Health Monitoring:** Integrated the Puppet-managed agent with Nagios Core on the master, defining the monitored host and service objects for PING, HTTP, NRPE Load, and NRPE Disk checks. Configured Nagios command execution for direct ICMP and HTTP checks alongside NRPE-based remote plugin execution through TCP port `5666`. Verified Puppet-managed NRPE configuration, NRPE service availability, remote command execution, Apache availability, and master-to-agent connectivity. Validated the complete infrastructure monitoring pipeline from Nagios Core to NRPE on the Puppet-managed agent while confirming that Puppet remained responsible for the declarative configuration and service state. Troubleshot Puppet certificate and hostname resolution issues, NRPE connectivity and configuration problems, Apache/Nagios web-server access restrictions, and bootstrap execution failures, ultimately confirming successful end-to-end monitoring with the Puppet-managed agent reporting healthy PING, HTTP, NRPE Load, and NRPE Disk services through the live Nagios web dashboard.

### AWS Infrastructure Engineering and Terraform Practicals

A collection of hands-on AWS infrastructure projects built with Terraform, exploring network architecture, infrastructure provisioning, configuration management, monitoring, and secure communication between distributed environments.

**1. Production VPC Infrastructure**
[terraform-vpc-production](https://github.com/Sreevishnu07/terraform-vpc-production)

Designed an AWS VPC foundation with public and private subnets across availability zones, Internet Gateway routing, separate route-table configurations, and secured EC2 provisioning.

**2. Centralized Nagios Monitoring Infrastructure**
[terraform-nagios-monitoring](https://github.com/Sreevishnu07/terraform-nagios-monitoring)

Provisioned a Nagios Core monitoring server and a separate Linux monitoring target on AWS, integrating NRPE-based checks, host monitoring, security-group isolation, and automated instance bootstrapping.

**3. Puppet Configuration Management & Nagios Integration**
[terraform-puppet-nagios](https://github.com/Sreevishnu07/terraform-puppet-nagios)

Built a multi-AZ AWS environment integrating Puppet Server-Agent configuration management with Nagios Core monitoring, demonstrating certificate-based agent registration, configuration enforcement, and centralized infrastructure monitoring.

**4. AWS VPC Peering for Ansible Infrastructure**
[terraform-ansible-vpc-peering](https://github.com/Sreevishnu07/terraform-ansible-vpc-peering)

Designed two independent AWS VPCs connected through VPC Peering, with non-overlapping CIDR ranges, bidirectional route-table entries, security-group referencing, and private-IP-based Ansible management connectivity.


---

## Unit 4: Configuration Management and Automation with Ansible

### Introduction

Ansible is an IT automation and configuration management tool used to configure systems, deploy applications, orchestrate infrastructure, and automate operational tasks through declarative playbooks and reusable automation components(**This and Terraform would be the most important set of tools that i would be studying in depths for INT333**)

It enables systems to be managed consistently through repeatable automation, supporting configuration enforcement, remote execution, controlled changes, and reliable infrastructure operations across managed nodes.

The overall Ansible mastery roadmap will progress toward **production-grade configuration management, reusable infrastructure modules, multi-environment deployments, secure remote access, and scalable automation design**.

Further topics will include **playbooks, roles, variables, facts, handlers, templates, loops, conditionals, tags, error handling, Ansible Vault, and environment-specific configuration**.

The roadmap will then integrate Ansible with **Terraform, Puppet, and Nagios**, followed by automated provisioning and configuration, monitoring, drift detection, failure recovery, and end-to-end production scenarios.

---

1. **Ansible Installation, Control Node Configuration, Remote Node Management, and Ad-Hoc Command Execution**

   - [Ansible Mastery Part-1: Complete Ansible Automation and Configuration Management Documentation](https://github.com/Sreevishnu07/Devops-mastery/blob/main/Ansible%20Mastery%20Part-1.pdf)

   **Topics Covered**

   - **1.1 Ansible Installation and Control Node Configuration:** Installed Ansible Core in an isolated Python virtual environment using `uv`, configured `ansible.cfg`, created an INI inventory, and verified local execution using the `ansible.builtin.ping` module.

   - **1.2 Remote Node Management and SSH Authentication:** Provisioned an Ubuntu EC2 managed node, configured Ed25519 key-based authentication, SSH host-key verification, `known_hosts`, and `ssh-agent`, and validated remote connectivity through inventory configuration and ad-hoc commands.

   - **1.3 Remote Command Execution, System Facts, and Privilege Escalation:** Executed remote `ping`, `hostname`, and `uptime` commands, gathered system information using `ansible.builtin.setup`, and verified privilege escalation using `-b` (`become`) by executing `whoami` as `root`.
  
2. **Ansible Playbook Fundamentals: Idempotent Configuration Management, Nginx Service Deployment, and Error Handling**

   - [Ansible Mastery Part-2: Ansible Playbook Fundamentals and Configuration Management](https://github.com/Sreevishnu07/Devops-mastery/blob/main/Ansible%20Mastery%20Part-2%20Ansible-Playbook-Fundamentals-and-Configuration-Management.pdf)

   **Topics Covered**

   - **2.1 Playbook Fundamentals and Idempotency:** Created and executed Ansible playbooks, explored YAML structure and tasks, and verified idempotency and configuration drift correction.

   - **2.2 Nginx Deployment, Handlers, and File Management:** Automated Nginx installation and service management, deployed web content using handlers, and managed files, directories, Linux users, and groups.

   - **2.3 Error Handling and Recovery:** Practiced Ansible's `block`, `rescue`, and `always` directives by simulating a task failure and verifying successful error handling.
  
3. **Vagrant-Based Ubuntu VM Provisioning with VMware Workstation, Ansible Local Configuration, and Nginx Service Management**

   - [Ansible Mastery Part-3: Vagrant Fundamentals and Ansible Integration](https://github.com/Sreevishnu07/Devops-mastery/blob/main/Ansible-Mastery-Part-3-Vagrant-Fundamentals-and-Ansible-Integration.pdf)

   **Topics Covered**

   - **3.1 Vagrant Setup and VMware Integration:** Installed Vagrant, configured the VMware Workstation provider and Vagrant VMware Utility, and provisioned an Ubuntu 22.04 virtual machine using a `Vagrantfile`.

   - **3.2 VM Lifecycle Management and Access:** Started and accessed the Vagrant-managed VM using `vagrant up`, `vagrant status`, and `vagrant ssh`, and verified its configured hostname.

   - **3.3 Ansible Local Provisioning and Nginx Management:** Configured Ansible Local provisioning through a playbook to install Nginx, ensure the service was running and enabled, and verify the successful configuration.
  
4. **Advanced Ansible Playbook Development and Dynamic Configuration Management**

   - [Ansible Mastery Part-4: Advanced Playbooks and Dynamic Configuration Management](https://github.com/Sreevishnu07/Devops-mastery/blob/main/Ansible-Mastery-Part-4-Advanced-Playbooks-and-Dynamic-Configuration-Management.pdf)

   **Topics Covered**

   - **4.1 Variable Organization and System Facts:** Organized configuration using `group_vars` and `host_vars`, gathered system information using Ansible facts, and accessed command results through registered variables.

   - **4.2 Conditional Execution and Loop-Based Automation:** Implemented conditional task execution using `when`, iterated over lists and dictionaries, and automated idempotent directory creation on managed nodes using loops.

   - **4.3 Jinja2 Templating and Dynamic Configuration Generation:** Deployed configuration files using Jinja2 templates, incorporated Ansible variables and system facts, and implemented conditional logic and loops within templates to generate dynamic configuration content.
  
5. **Enterprise-Grade Role-Based Web Application Deployment and Configuration Management**

   - [Ansible Mastery Part-5(Flagship Practical-1: Enterprise Nginx Deployment and Configuration Management)](https://github.com/Sreevishnu07/Devops-mastery/blob/main/Ansible_Mastery_Part-5_Flagship_Practical-1_Enterprise_Nginx_Deployment_and_Configuration_Management.pdf)

   **Topics Covered**

   - **5.1 Modular Role-Based Architecture and Task Organization:** Structured the web application deployment using reusable Ansible roles, separated installation, configuration, and service management into dedicated task files, and organized the deployment through a main playbook.

   - **5.2 Jinja2 Templating and Dynamic Web Server Configuration:** Deployed a dynamically generated HTML page and Nginx site configuration using Jinja2 templates, incorporated Ansible variables and system facts, and configured environment-specific application details.

   - **5.3 Idempotent Configuration Management and Event-Driven Handlers:** Automated web root creation, Nginx site configuration, default-site removal, and site enablement using symbolic links, and implemented handlers to validate Nginx configuration and reload the service when configuration changes occur.

   - **5.4 Service Management and End-to-End Deployment Verification:** Ensured Nginx was installed, enabled, and running, validated the deployed web application using HTTP requests, and verified application availability through automated health checks.
  
6. **Enterprise-Grade Multi-Node Infrastructure Orchestration and Configuration Management**

   - [Ansible Mastery Part-6 (Flagship Practical-2: Enterprise Multi-Node Orchestration with Reusable Roles, Shared Baselines, and Nginx–Apache Automation)](https://github.com/Sreevishnu07/Devops-mastery/blob/main/Ansible%20Mastery%20Part-6%20%E2%80%93%20Enterprise%20Multi-Node%20Orchestration%20with%20Reusable%20Roles%2C%20Shared%20Baselines%2C%20and%20Nginx%E2%80%93Apache%20Automation.pdf)

**Topics Covered**

- **6.1 Multi-Node Inventory Architecture and Shared System Baselines:** Organized multiple Ubuntu managed nodes into logical inventory groups for Nginx and Apache deployments, established parent-child group relationships, and applied a shared baseline for APT cache updates, common package installation, and chrony service management.

- **6.2 Reusable Role-Based Architecture and Heterogeneous Web Server Deployment:** Designed a modular Ansible architecture with dedicated `common`, `nginx`, and `apache` roles, separated shared configuration from server-specific tasks, and orchestrated the complete multi-node deployment through a centralized playbook.

- **6.3 Jinja2 Templating, Declarative Configuration, and Service Lifecycle Management:** Used Jinja2 templates and Ansible variables and system facts to generate server-specific HTML pages and virtual host configurations, automated document root creation, site enablement, default-site management, and ensured the respective web services were enabled and running.

- **6.4 Configuration Validation, Idempotent Execution, and Automated Health Verification:** Applied configuration changes through Ansible tasks and handlers, validated deployment success using automated HTTP health checks, verified Nginx and Apache responses independently, and examined task execution results to assess configuration consistency and repeatability across both managed nodes.

7. **Advanced Configuration Automation Across Managed Nodes**

   - [Ansible Mastery Part-7 (Advanced Configuration Automation: Loop-Driven User Provisioning, Conditional Execution, Environment Variable Management, and Templated Nginx Deployment)](https://github.com/Sreevishnu07/Devops-mastery/blob/main/Ansible-Mastery-Part-7-Advanced-Configuration-Automation.pdf)

**Topics Covered**

- **7.1 Role-Based System Administration and Declarative Resource Management:** Organized system administration tasks into a reusable Ansible role, automated group creation and user provisioning through configurable variables, and managed directory ownership, permissions, and shared-group access using declarative modules.

- **7.2 Loop-Driven Automation, Conditional Execution, and Variable Precedence:** Used Ansible loops to provision multiple users from structured variable definitions, applied conditional task execution based on the target environment, and practiced centralized configuration through shared variables, host-specific variables, and role parameters.

- **7.3 Environment Variable Handling and Dynamic Nginx Web Deployment:** Distinguished controller-side environment variable lookups from environment variables supplied to remote task processes, deployed a dynamically generated HTML page using Jinja2 templates, and configured Nginx to serve the application from a dedicated document root through an explicitly managed site configuration.

- **7.4 Event-Driven Handlers, Service Lifecycle Management, and Automated HTTP Verification:** Automated Nginx site enablement and default-site removal, validated configuration before reloading the service through handlers, ensured Nginx was enabled and running, and verified successful deployment using automated HTTP requests and response-status checks.

8. **End-to-End AWS Infrastructure Provisioning and Configuration Management with Terraform and Ansible**  
   - [Ansible Mastery Part-8 (End-to-End AWS Infrastructure Provisioning and Configuration Management with Terraform and Ansible: Cross-VPC Peering and Bidirectional Routing, Dual-VPC Architecture, CIDR Planning and Subnet Segmentation, Public Subnet Deployment, Internet Gateway Integration, Custom Route Tables and Associations, Secure Security Group Design, SSH Agent Forwarding, Automated EC2 Provisioning, Python Virtual Environment Isolation, Ansible Inventory and Connectivity, Idempotent Configuration Management, Jinja2 Templating, Nginx Deployment, Event-Driven Handler, Service Lifecycle Management, and Dynamic Web Page Delivery)](https://github.com/Sreevishnu07/Devops-mastery/blob/main/Ansible%20Mastery%20Part-8-Terraform-Ansible-Integration-with-AWS-VPC-Peering.pdf)

   **Topics Covered**

   - **8.1 Dual-VPC Architecture, CIDR Planning, and AWS Network Provisioning:** Designed two independent AWS VPCs in `ap-south-1` with non-overlapping CIDR ranges for the Ansible control and managed nodes. Created public subnets, Internet Gateways, custom route tables, default internet routes, and explicit subnet associations using Terraform. Organized the infrastructure into reusable configuration files with variables, data sources, shared tags, resource dependencies, and outputs.

   - **8.2 VPC Peering, Bidirectional Routing, and Secure Network Access:** Established same-Region VPC peering and configured routes in both VPC route tables for private cross-VPC communication. Applied longest-prefix routing to understand peer-CIDR route selection while retaining each VPC's independent Internet Gateway. Designed separate security groups with administrator-only SSH access to the control node and control-security-group-based SSH, HTTP, and ICMP access to the managed node.

   - **8.3 Automated EC2 Provisioning, SSH Agent Forwarding, and Private Connectivity:** Provisioned two Ubuntu 22.04 `t3.micro` EC2 instances with encrypted GP3 root volumes and IMDSv2 requirements. Connected from the Windows workstation to the control node using SSH and agent forwarding, then accessed the managed node through its private IP across VPC peering without exposing its SSH service to the public internet.

   - **8.4 Ansible Environment Setup, Inventory, and Automated Configuration Management:** Prepared an isolated Python virtual environment on the control node, configured Ansible inventory, and validated remote connectivity. Used Ansible playbooks and declarative modules for idempotent configuration management, Jinja2 templating, and dynamic generation of the managed node's custom HTML page using host-specific information.

   - **8.5 Event-Driven Nginx Deployment, Service Management, and HTTP Verification:** Deployed and managed Nginx on the remote node, using an event-driven handler to reload the service when notified by configuration changes. Verified the generated page using `curl http://localhost` and confirmed successful playbook execution with `ok=8`, `changed=4`, `unreachable=0`, and `failed=0`.

   **Final Outcome**

   Successfully provisioned a two-VPC AWS environment using Terraform, established private cross-VPC communication through VPC peering, and configured the remote Ubuntu managed node through Ansible over its private IP using SSH agent forwarding. Automated Nginx configuration and deployment with Jinja2 templates and event-driven handlers, then verified successful HTTP delivery of a dynamically generated web page—completing an end-to-end Infrastructure-as-Code and configuration-management workflow.


## Final Armageddon Practicals for INT333

  - [Nagios Final Armageddon Preparation – Part-1 (Extensive Practice: NRPE Monitoring, Puppet-Nagios Integration, Failure Simulation, and Automated Recovery)](https://github.com/Sreevishnu07/Devops-mastery/blob/main/Nagios%20Final%20Armageddon%20Preparation%20Part-1(Puppet-nagios%20integration%20included).pdf)

**Topics Covered**

- **1.1 Nagios Service-State Simulation and Custom Monitoring Commands:** Configured custom Nagios command definitions and service objects to simulate critical service states, validate state transitions, and verify problem notifications through the Nagios dashboard and email notification system.

- **1.2 NRPE Installation, Configuration, and Remote Plugin Execution:** Installed and configured NRPE on remote Ubuntu agents, defined permitted monitoring commands in `nrpe.cfg`, configured `allowed_hosts`, established communication over TCP port 5666, and executed standard Nagios plugins remotely through `check_nrpe`.

- **1.3 Remote Infrastructure Monitoring and Custom HTTP Health Checks:** Registered remote hosts and service definitions in Nagios, integrated remote checks for disk usage, load, processes, users, and SSH, and developed a custom Python HTTP monitoring plugin using `requests` to verify Nginx availability, HTTP response status, and response-time thresholds.

- **1.4 Enterprise-Grade Puppet-Nagios Integration, Failure Simulation, and Automated Recovery:** Developed a reusable Puppet `webapp` module with separate install, configuration, website, and service classes, managed Nginx packages, site configurations, EPP templates, website files, ownership, permissions, and service states, and integrated NRPE-based HTTP monitoring with Nagios. Simulated an Nginx failure, verified Nagios CRITICAL detection and email notification, enforced the desired running state through Puppet, and confirmed successful service recovery through Nagios OK status and recovery email notifications.

 - [Puppet Master Practical 1 – Configuration-Driven System Configuration and User Management Using Modules, Hiera, Facter, and Custom Functions](https://github.com/Sreevishnu07/Devops-mastery/blob/main/Final_Armageddon_Part_2_Puppet_Master_Practical_1.pdf)

**Topics Covered**

- **2.1 Module-Based Puppet Architecture and Centralized Configuration Management:** Designed a reusable Puppet module with `site.pp`, `init.pp`, multiple manifests, and class containment using `contain`. Implemented Hiera 5 hierarchy with node-specific and common YAML data, Automatic Parameter Lookup (APL), explicit Hiera lookups, and parameterized classes.

- **2.2 Dynamic User, Group, and Filesystem Management Using Puppet:** Automated Linux group and multiple user creation, home directory management, directory provisioning, file creation, ownership, permissions, and dynamic configuration generation. Practised Hash iteration using `each`, conditional logic (`if/else`), `case` statements, and Facter-based OS and system information retrieval. Implemented custom Puppet functions for username normalization and home directory generation, including function composition.

- **2.3 Configuration-Driven Sudo Management and Resource Orchestration:** Implemented Hiera-driven sudoers configuration with restricted command-level privileges, secure file ownership and permissions, conditional resource management, resource dependencies, class ordering, and `visudo` configuration validation.

- [Puppet Master Practical 2 – Nginx Web Server Deployment and System Automation](https://github.com/Sreevishnu07/Devops-mastery/blob/main/Final-Armageddon-Part-3-Puppet-Master-Practical-2-Puppet_Nginx_Deployment_and_System_Automation.pdf)

**Topics Covered**

 - **3.1 Puppet-Based Nginx Deployment and Package Management:** Developed a reusable Puppet `webserver` module with separate installation, configuration, service, firewall, and Cron manifests. Automated Nginx package installation, service management, class containment using `contain`, resource dependencies, and automatic service refresh using resource notifications.

- **3.2 Dynamic Web Application Deployment Using Hiera and EPP Templates:** Implemented Hiera-driven Nginx configuration using Automatic Parameter Lookup (APL), dynamically generated Nginx virtual host configurations and website pages using EPP templates, and integrated Facter system information such as hostname, IP address, and operating system. Configured `sites-available` and `sites-enabled` using symbolic links.

- **3.3 Firewall Configuration and Automated System Maintenance Using Puppet:** Automated UFW installation, SSH and Nginx firewall rule configuration, and firewall activation using Puppet `exec` resources and conditional execution. Configured Puppet-managed Cron jobs for scheduled cleanup of rotated Nginx logs older than seven days, demonstrating automated system maintenance and resource dependencies.

- [Terraform Master Practical 1 – Custom VPC, EC2 Provisioning, IAM Role Integration and S3 Remote Backend](https://github.com/Sreevishnu07/Devops-mastery/blob/main/Armageddon-4-Terraform_Custom_VPC_EC2_IAM_S3_Remote_Backend_Practical.pdf)

**Topics Covered**

- **4.1 Terraform Configuration and Infrastructure Provisioning:** Configured Terraform version constraints, AWS provider dependencies, input variables, `terraform.tfvars`, local values, data sources, and outputs. Implemented reusable resource naming and common tagging using Terraform locals, and used AMI data sources to dynamically discover the latest Canonical Ubuntu 22.04 image.

- **4.2 Custom VPC, Public Subnet and Network Connectivity:** Provisioned a custom AWS VPC with DNS support and DNS hostnames, a public subnet, Internet Gateway, public route table, default internet route (`0.0.0.0/0`), and route table association. Established public network connectivity for EC2 deployment using an Internet Gateway and public IPv4 addressing.

- **4.3 EC2 Provisioning, SSH Key Management and Security Groups:** Automated Ubuntu EC2 instance provisioning using Terraform, registered an existing Ed25519 public SSH key through the `aws_key_pair` resource, and configured a dedicated security group with restricted SSH ingress from a trusted public IP (`/32`) and outbound traffic rules. Enabled IMDSv2 enforcement, encrypted root EBS storage using GP3 volumes, and verified remote SSH connectivity to the deployed instance.

- **4.4 IAM Role, Trust Policy and Instance Profile Integration:** Created an EC2-specific IAM role using a JSON-encoded trust policy that permits the EC2 service to assume the role. Attached the AWS-managed `AmazonSSMManagedInstanceCore` policy, created an IAM instance profile, and associated it with the EC2 instance. Verified IAM role creation, attached permissions, trust relationships, and EC2 role association through the AWS Management Console.

- **4.5 S3 Remote Backend Configuration and Terraform State Management:** Implemented a separate backend bootstrap configuration to provision an S3 bucket dedicated to Terraform state storage. Enabled S3 bucket versioning, server-side encryption, and public access blocking. Configured the main Terraform project to use the S3 remote backend with a dedicated state object key and S3-based state locking using `use_lockfile`, and initialized the backend using `terraform init -backend-config`, demonstrating remote state management and backend bootstrapping.

- **4.6 Terraform Execution Workflow and Infrastructure Verification:** Executed the complete Terraform workflow using `terraform fmt`, `terraform init`, `terraform validate`, `terraform plan`, and `terraform apply`. Verified provisioned infrastructure through Terraform outputs and the AWS Management Console, tested SSH connectivity, and examined the relationships between Terraform resources, data sources, IAM roles, instance profiles, networking components, and remote state storage.

- [Terraform Master Practical 2 – Local File Management, S3 Bucket Provisioning and Object Upload/Retrieval](https://github.com/Sreevishnu07/Devops-mastery/blob/main/Armageddon-Part-5-Terraform_Local_File_S3_Upload_Get_Practical.pdf)

**Topics Covered**

- **5.1 Local Filesystem Management Using Terraform:** Implemented local file creation using the HashiCorp Local provider and `local_file` resource. Automated directory creation through Terraform's automatic parent-directory handling, wrote static and dynamically generated content using heredoc syntax, and exposed generated file paths and contents through Terraform outputs.

- **5.2 Amazon S3 Bucket Provisioning and Secure Configuration:** Provisioned an Amazon S3 bucket using the AWS provider, configured public access blocking and server-side encryption, and implemented local file uploads using the `aws_s3_object` resource. Used `path.module`, `filemd5()` and `source_hash` to reference local files and detect content changes for object updates.

- **5.3 S3 Object Retrieval and Access Verification:** Retrieved uploaded S3 object contents using the `aws_s3_object` data source and exposed the retrieved content through Terraform outputs. Verified object upload and retrieval permissions through the configured AWS IAM identity, explored presigned URLs for temporary browser access to private S3 objects, and practised Terraform formatting, initialization, validation, planning, application and cleanup workflows.

- [Nagios Master Practical 1 – Nagios Core Installation, NRPE Agent Configuration and Remote Host and Website Monitoring](https://github.com/Sreevishnu07/Devops-mastery/blob/main/Armageddon-Part-6-Nagios-Master-Practical-1-NRPE.pdf)

**Topics Covered**

- **6.1 Nagios Core Installation and Plugin Configuration:** Installed Nagios Core 4.5.10 from source, configured Apache integration and web authentication, installed Nagios Plugins 2.4.12, and verified the installation through configuration validation and direct plugin execution.

- **6.2 NRPE Installation and Remote Agent Configuration:** Installed the NRPE client on the Nagios control node and NRPE server on the remote Ubuntu target. Configured `nrpe.cfg`, allowed-host restrictions, TCP port 5666, remote monitoring commands, and AWS Security Group access. Verified connectivity and remote command execution using `check_nrpe`.

- **6.3 Remote Host, Website and Service Monitoring:** Defined reusable monitoring commands in `commands.cfg`, registered the remote Linux server through `remote-host.cfg`, and configured services for CPU load, disk usage, logged-in users and process count using NRPE. Also configured direct HTTP website checks using `check_http` and validated the Nagios configuration before restarting the service.

- [Nagios Master Practical 2 – Custom Python-Based Website Monitoring, Bash Event-Handler Automation, NRPE-Based Remote Host Monitoring, Email Notifications and Automatic Service Recovery](https://github.com/Sreevishnu07/Devops-mastery/blob/main/Armageddon-7-Nagios-2-Event-Handler-Automation-and-Automatic-Recovery-Python-Monitoring-NRPE-Email-Notifications.pdf)

**Topics Covered**

- **7.1 Custom Python-Based Website Monitoring:** Developed a custom Python monitoring plugin using the `requests` library to check remote website availability, handle connection failures and HTTP responses, and return appropriate Nagios plugin exit codes (`OK` and `CRITICAL`). Integrated the script into Nagios through a reusable command definition and service configuration.

- **7.2 Bash Event-Handler Automation and Remote Service Recovery:** Configured a custom Bash event-handler script to respond to Nagios service-state changes. Integrated the event handler through `commands.cfg` and the service definition, configured SSH key-based authentication for the Nagios user, and enabled non-interactive remote execution to restart Apache2 on the target Ubuntu server when a critical failure was detected.

- **7.3 NRPE-Based Remote Host Monitoring:** Integrated NRPE-based checks for remote system monitoring, configured remote monitoring commands and connected them to Nagios service definitions using `check_nrpe`. Verified remote monitoring and distinguished infrastructure-level checks from direct website availability monitoring.

- **7.4 Email Notifications and Complete Automatic Recovery Loop:** Configured and verified Nagios email notifications for service-state changes. Simulated an Apache2 failure and demonstrated the complete recovery workflow: Nagios detected the website failure, transitioned the service into a CRITICAL state, triggered the Bash event handler, remotely restarted Apache2, and detected the subsequent recovery to an OK state.


- [Armageddon Practical 8 – Ansible-Based System Administration, Configuration Management and Web Server Automation](https://github.com/Sreevishnu07/Devops-mastery/blob/main/Armageddon-8-Ansible-Based-System-Administration-Configuration-Management-and-Web-Server-Automation.pdf)

**Topics Covered**

- **8.1 Ansible Playbook Fundamentals and Declarative System Administration:** Developed and executed an Ansible playbook using `ansible-playbook`, configured inventory, privilege escalation, variables, and automatic fact gathering, and performed system administration tasks through declarative modules. Automated group and user creation, directory provisioning, file creation, ownership and permission management, and package installation while understanding Ansible's idempotent configuration-management approach.

- **8.2 Firewall Configuration, Nginx Service Management, and Jinja2-Based Dynamic Web Deployment:** Installed and configured UFW and Nginx on the managed Ubuntu node, automated SSH and HTTP firewall rules using the Ansible command module, and ensured the Nginx service was started and enabled at boot. Created a dynamic HTML page using a Jinja2 template, combining playbook variables, inventory information, and gathered system facts to display the managed node's hostname, operating system, private IP address, and system architecture.

- **8.3 Event-Driven Handlers, Service Reload Automation, and End-to-End Verification:** Configured an Ansible handler to reload Nginx whenever changes were made to the deployed HTML template, integrating task notifications with service lifecycle management. Verified successful web-page delivery through HTTP requests, inspected playbook execution results and handler invocation, and demonstrated idempotency by executing the playbook repeatedly without unnecessary configuration changes.


- [Armageddon Practical 9 – Role-Based Multi-Node Configuration Management and Automation with Ansible](https://github.com/Sreevishnu07/Devops-mastery/blob/main/Armageddon-9-Ansible-Role-Based-Multi-Node-Automation%28Ending%20practical%20to%20the%20INT333%20course%29.pdf)

**Topics Covered**

- **9.1 Role-Based Multi-Node Configuration Management and Variable Organization:** Designed a multi-node Ansible project using two managed Ubuntu servers, organized automation into separate reusable roles for Apache web-server deployment and utility-server maintenance, and configured the main playbook to target individual host groups. Practiced the standard Ansible role directory structure and centralized configuration through minimal `group_vars` and `host_vars` files, using inventory groups, host-specific variables, gathered system facts, and role-level tags.

- **9.2 Apache Virtual-Host Deployment, Jinja2 Templating, and Symbolic Link Management:** Created a dedicated Apache role to install and manage the Apache service, deployed a dynamically generated HTML webpage using Jinja2 templates and host-specific variables, and configured a custom virtual host under `/etc/apache2/sites-available`. Disabled the default Apache website and enabled the custom site by creating a symbolic link under `/etc/apache2/sites-enabled`. Validated the Apache configuration and used an event-driven handler to reload Apache whenever the webpage or virtual-host configuration changed, followed by HTTP-based deployment verification.

- **9.3 Utility Server Automation Using Cron, File Management, and Environment Variables:** Developed a separate utility-maintenance role to install and enable the cron service, schedule a recurring timestamp-logging task using the Ansible cron module, and manage a custom configuration file using `lineinfile`. Practiced task-level environment variable handling by supplying an environment variable to a remote command, capturing its output using `register`, and displaying the result through Ansible debug tasks.

- **9.4 Conditional Execution, Tags, and Structured Error Handling:** Implemented operating-system validation using gathered facts and Ansible assertions, applied tags for selective execution of individual roles and tasks, and demonstrated structured error handling using `block`, `rescue`, and `always`. Triggered an intentional command failure to verify rescue execution and guaranteed execution of cleanup or reporting tasks through the always section. Validated inventory, playbook syntax, managed-node connectivity, role execution, service states, symbolic links, cron configuration, HTTP responses, and idempotent configuration management.


---

## Philosophy

This repository is not about memorizing commands or collecting tools.

It is about understanding:

- How Linux, networking, processes, containers, and storage work beneath their abstractions
- How applications move from source code through builds, images, registries, and deployments
- How infrastructure is provisioned reproducibly and its desired state maintained across servers
- How distributed services communicate, scale, and respond to failures
- How CI/CD automates software delivery and monitoring makes system health observable
- How different automation and infrastructure tools work together to build reliable systems

Understanding DevOps deeply is not about mastering isolated tools.

It is about understanding how they work together to build, deploy, monitor, and recover real systems.

---

## Long-Term Direction

This foundation directly supports:

- CI/CD automation
- Microservices architecture
- Image optimization
- Secure software supply chains
- Kubernetes orchestration

---

## Maintained by

**Sreevishnu07**

A disciplined journey toward mastering systems, infrastructure, and production-grade software engineering.
