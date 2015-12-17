# Introduction

**ATAG One API** is a Java library and command line tool to easily get diagnostic data from or set the target temperature at your ATAG One thermostat. 

It has two modes of operation; i.e. _Local_ and _Remote_. When in local mode, it finds the thermostat in the local network automatically. When in remote mode, it connects to the ATAG One portal.

## Features
* Get diagnostic data (Local and Remote)
* Set target temperature (Local and Remote)

# Languages

The ATAG One API library is written in Java and can run on any device where a JVM is available. It requires Java version 6 or above. 

Within a Java application, use it as a .jar library. Within any other languages, access is as command line tool. See the examples below.

## PHP
A brief example how to get diagnostics and insert some values from it into the database.

* [Connect from PHP](https://github.com/kozmoz/atag-one-api/wiki/Connect-from-PHP) - Get diagnostics, insert in MySQL database

## Java
Some examples. From simple to more advanced.

Link to repository: https://github.com/kozmoz/atag-one-api-examples 

* [Java Local Simple 1](https://github.com/kozmoz/atag-one-api-examples/blob/master/src/main/java/ReadAtagOneLocalSimple.java) - Get diagnostics, local network
* [Java Local Simple 2](https://github.com/kozmoz/atag-one-api-examples/blob/master/src/main/java/ReadAtagOneLocalSimple2.java) - Set target temperature, local network
* [Java Remote Simple](https://github.com/kozmoz/atag-one-api-examples/blob/master/src/main/java/ReadAtagOneRemoteSimple.java) - Get diagnostics, remote thermostat
* [Java Local Advanced 1](https://github.com/kozmoz/atag-one-api-examples/blob/master/src/main/java/ReadAtagOneLocalAdvanced1.java) - Find thermostat, show IP address and device ID, local network
* [Java Remote Advanced 2](https://github.com/kozmoz/atag-one-api-examples/blob/master/src/main/java/ReadAtagOneLocalAdvanced2.java) - Connect to manually configured thermostat, get diagnostics

# Thermostat Protocol

How the thermostat communicates. For discovery, it uses UDP. With an regular interval it sends UDP messages to port 11,000. To get info and control the thermostat, it has a REST interface at port 10,000.

For details see
https://github.com/kozmoz/atag-one-api/wiki/Thermostat-Protocol
