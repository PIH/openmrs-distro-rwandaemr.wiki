### Layout of distribution project codebase

The openmrs-distro-rwandaemr project contains the docker files, scripts, and other tools responsible for creating a versioned distribution package out of component artifacts.  These artifacts include the OpenMRS core  web application, OpenMRS modules, OWAs, configurations, and other components.  The distribution project includes specifications for each of these and how they are packaged together for deployment.  This project also contains various scripts and tools that enable deployment of the distribution into development, test, and production environments and which enable development, testing, and continuous integration workflows.

Because the RwandaEMR distribution contains several related but distinct variations that are deployed and in use across the country, this project aims to enable support for each of these via Maven submodules.  The convention is that each submodule folder should be named to match the distribution "artifactId" that identifies it within the Maven ecosystem.

For the RwandaEMR, our convention is for each of these distribution packages to start with a "rwandaemr-" prefix, followed by a suffix that uniquely identifies this particular package.  For example, at IMB, there is are slight variations between the packages deployed at Rwinkwavu and Butaro hospitals.  These are represented by distinct packages in the project structure and produce two related by distinct distribution packages:

* rwandaemr-imb-rwinkwavu
* rwandaemr-imb-butaro 

As additional distribution variations are added to this project, they should follow a similar model.

The following is a summary of the project layout:

### .github/workflows
Continuous integration configuration files. See [CI processes](./CI-Processes)

### rwandaemr-imb-butaro
Maven sub-module, responsible for building package containing Butaro distribution package

### rwandaemr-imb-rwinkwavu
Maven sub-module, responsible for building package containing Rwinkwavu distribution package|

### tools
Includes sub-directories for various tools - docker, vagrant, shell scripts, etc for dev / admin tasks

### tests
TBD.  This is where the refapp places their UI / Smoke tests written in Selenium.

### pom.xml
Parent pom for distributions.  Also intended for use as a parent pom for RwandaEMR-specific modules

---
This is an adaptation based on:
* https://github.com/openmrs/openmrs-distro-referenceapplication

