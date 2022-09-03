## Introduction

This is a companion document to the [Template Developer's Guide](https://github.com/cbmarcum/skeletal/wiki/Template-Developers-Guide) help describe a template developer's workflow 
when creating templates as there will be many iterations of changes and testing.

The main purpose is to keep these instructions out of the guide as they would be 
used multiple times throughout.

The examples will follow the projects used in the guide.

## Basic Steps

1. Install the template to the Skeletal template cache.
2. Create a test project from the template.
3. Review the project files.
4. Run tests.
5. Build a distribution.
6. Run the application.

## Installing a Template in Cache
When templates are first used from a repository they are copied to the Skeletal 
cache `$HOME/./skeletal/templates` but you can install them directly with the 
`installTemplate<template name>` task from `my-lzb-templates`

    $ ./gradlew installTemplateSimpleJavaSpockGradle

## Creating a Test Project
Use the installed `simple-java-spock-gradle` version `0.1.0` template to create 
a `my-java-app` project with group `net.codebuilders`, archiveId `java-app`, and 
version `1.0-SNAPSHOT`. We used the script binding variable `artifactId` for 
the project name in `lazybones.groovy` and used that for the archive name and 
application command in the template. From a directory to create a test project in:

    $ skeletal create simple-java-spock-gradle 0.1.0 my-java-app -Pgroup=net.codebuilders -ParchiveId=java-app -Pversion=1.0-SNAPSHOT

Note that you have to specify the version of the template to install, otherwise
Skeletal will look up the latest version online and either say the template
doesn't exist, or use whatever the latest version is (not your development version).

## Running Tests
Change to application directory and run tests:

    $ cd my-java-app/

    $ ./gradlew check

You can see the test report in `app/build/reports/tests/test/index.html`

## Building and Running the Distribution
The `instalDist` task will create an "installed" unpacked distribution within the 
build.

    $ ./gradlew installDist

Change directory into the distribution:

    $ cd app/build/install/java-app

Run the application using the `java-app` script.

    $ bin/java-app
    Hello World!

## Cleaning Up
To prepare for more development and testing you can delete the test application 
and the template from the Skeletal cache.
