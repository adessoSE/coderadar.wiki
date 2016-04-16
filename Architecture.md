# Overview
The following diagram shows the target architecture of coderadar.
![Architecture Diagram](https://raw.githubusercontent.com/thombergs/coderadar/master/docs/coderadar-architecture.png)

# Analyzer
The analyzer components are client-side components that perform analyses on a code base. 

## coderadar-cli
Command line interface for performing analyses on a code base.

## coderadar-maven-plugin
Plugin for Maven that allows performing analyses from within a Maven build.

## coderadar-gradle-plugin
Plugin for Gradle that allows performing analyses from within a Gradle build.

## analyzer
Central component that combines multiple analyzer plugins to perform an analyses on a code base within a VCS (Subversion, Git). 

## reporter
Webservice client that sends analysis results to the server application for storage.

# server
The server components are server-side components within the coderadar server application. 

## receptor
Counterpart to the reporter component. Webservice that receives analysis results to store them in a database. Implemented with Apache CXF.

## appservice
Spring Web application that provides services for the coderadar-app user interface via REST. This web application also serves the coderadar-app Angular application.

## coderadar-app
Angular application that provides a user interface for browsing analysis results.

## persistence
Provides database storage and retrieval of analysis results. Implemented with Spring Data.

# plugins
The plugin components provide a mechanism for extending code base analysis.

## analyzer-plugin-api
Provides base classes and interfaces needed for implementing an analyzer-plugin
