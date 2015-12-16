# ATAG One API

## What can it do?

ATAG One API is a library and command line tool to get diagnostic data from your ATAG One thermostat or set the target temperature. 

It has two modes of operation; i.e. _Local_ and _Remote_. When in local mode, it finds the thermostat in the local network automatically. When in remote mode, it connects to the ATAG One portal.

## Features
* Get diagnostic data (Local and Remote)
* Set target temperature (Local and Remote)

# Protocol
todo

# Languages

The library is written in Java and can run on any device where a JVM is available. It requires Java version 6 or above. 

Within a Java application, use it as a .jar library. Within any other languages, access is as command line tool. See the example below.

## PHP
A brief example how to get diagnostics and insert some values from it into the database:

* [Connect from PHP](https://github.com/kozmoz/atag-one-api/wiki/Connect-from-PHP) - Read some diagnostic values and put them in a MySQL database

## Java
A brief example how to get diagnostics in Java. Either local or remote:

* [Java Local Simple](https://github.com/kozmoz/atag-one-api/wiki/Connect-from-Java)
* [Java Remote Simple](https://github.com/kozmoz/atag-one-api/wiki/Connect-from-Java-Remote)
* [Java Local Advanced](https://github.com/kozmoz/atag-one-api/wiki/Connect-from-Java-Local-Advanced)
* [Java Remote Advanced](https://github.com/kozmoz/atag-one-api/wiki/Connect-from-Java-Remote-Advanced)
