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

## Install a Template in Cache
When templates are first used from a repository they are copied to the Skeletal 
cache `$HOME/./skeletal/templates` but you can install them directly with the 
`installTemplate<template name>` task from `my-lzb-templates`

    $ ./gradlew installTemplateSimpleJavaSpockGradle

## Create a Test Project
From a directory to create a test project in:

    $ skeletal create simple-java-spock-gradle 0.1.0 my-java-app -Pgroup=net.codebuilders -ParchiveId=java-app -Pversion=1.0-SNAPSHOT

## Run Tests
Change to application directory and run tests:

    $ cd my-java-app/

    $ ./gradlew check

## Build and Run a Distribution

    $ ./gradlew installDist

    $ cd app/build/install/java-app

    $ bin/java-app
    Hello World!

