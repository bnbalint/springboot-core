---
# Overview

This project contains the common code for all springboot based projects, including the BOM (dependency management), several starters as well as useful modules that provide standard configuration.

---
## Dependency Management

The `bnbalint-bom` inherits from the `spring-boot-starter-parent` to take advantange of the dependency management set by a specific version of SpringBoot. <br>
In this bom we also set specific versions of other dependencies that are not managed by the SpringBoot bom. <br>
When necessary, overrides are made here (to select a version other than what is set by SpringBoot) to address CVEs. <br>
This file is the base for all dependency versioning of SpringBoot projects. <br>

---
## Starters

Several starters are created that inherit from the `bnbalint-bom` and include a particular set of dependencies, depending on the purpose of the starter. <br>
The starters set much of the pom configuration to promote consistency across the code base.

### springboot-kotlin-lib-starter
Inherits from `bnbalint-bom`. <br>
Contains the basic set of kotlin dependencies for building and testing kotlin code. <br>
Designed to build a kotlin jar. <br>
Common uses: The api module of a service


### springboot-service-starter
Inherits from `springboot-kotlin-lib-starter` <br>.
Adds dependencies for:
  - Actuator
  - config-server and ParameterStore setup
  - springboot-rest
  - springboot-metrics
  - Postgres
  - swagger annotations
Expands the build block to process resources and build the shaded jar. <br>
Designed to build a service jar. <br>
Common uses: The service module for a service <br>

### springboot-cli-starter
Inherits from `springboot-kotlin-lib-starter` <br>.
Adds dependencies for:
   - Clikt
   - kotlin-logging
Expands the build block to process resources and build the shaded jar. <br>
Designed to build a stand alone CLI.

---
## Modules

Modules will be added later.<br><br>
The remaining modules in the project are modules designed to hold common configuration and code related to specific technologies or functionalities. <br>
Some of the modules are required for the starters, others are expected to be included when building specific services that require them. <br>
For example, `springboot-hibernate` would be included in a service that makes use of Hibernate, while `springboot-jdbi` would be included in a service that chooses to use JDBI. 



## Release Notes

NOTE: Versions of all modules in the reactor remain in sync

### 3.5.6_0-SNAPSHOT
- Date = 2026-05-07
- Changes
  - initial commit


### Version
- Date = YYYY-MM-DD
- Changes
    - change