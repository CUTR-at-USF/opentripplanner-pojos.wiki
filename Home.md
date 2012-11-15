Plain Old Java Objects (POJOs) used for deserializing OpenTripPlanner server responses on Android devices.

### Use of this project

This project is used by [OpenTripPlanner for Android mobile app](https://github.com/CUTR-at-USF/OpenTripPlanner-for-Android/wiki), as well as the test project [OTP Java Client](https://github.com/CUTR-at-USF/OTP-Java-Client/wiki/).

While it's mainly designed for Android, with some modifications other Java-based client platforms can use it as well.

### Server versioning
This repository holds objects for multiple versions of OTP server deployments. 

For OTP servers version 0.9.0 and higher, OTP Server versions can be determined via the [serverInfo() REST API method](http://www.opentripplanner.org/apidoc/el_ns0_serverInfo.html) of your server.

For example, the HTTP request:
~~~
http://rtp.trimet.org/opentripplanner-api-webapp/ws/serverinfo
~~~

...will return a response that looks like:

~~~
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<serverInfo>
    <serverVersion>
        <version>0.9.1-SNAPSHOT</version>
        <major>0</major>
        <minor>9</minor>
        <incremental>1</incremental>
        <qualifier>SNAPSHOT</qualifier>
        <commit>de91d05ef4bff7d22ef0b3bec8991625b3b2c797</commit>
    </serverVersion>
    <cpuName>Intel(R) Xeon(R) CPU X5660  @ 2.80GHz</cpuName>
    <nCores>24</nCores>
</serverInfo>
~~~

This project supports the following OTP server versions, so far:

* v0.8.0 and lower - Legacy OTP servers that don't have a [serverInfo() REST API method](http://www.opentripplanner.org/apidoc/el_ns0_serverInfo.html). Support will be spotty, since there may have been changes in the REST API over multiple versions, and we have no way to programmatically determine this.
* v0.9.2-SNAPSHOT - As of ~Nov. 10, 2012.

### Building project

All dependencies are managed via Maven.

Note that this project uses [Lombak](http://projectlombok.org/features/index.html) to auto-generate getter and setter methods, so you'll need to follow the process defined [here](http://projectlombok.org/features/index.html) to install Lombak into your Eclipse instance.

### CUTR Release Process

We've set up a repository to hold the artifacts from this project as a Gihub project - [cutr-mvn-repo](https://github.com/CUTR-at-USF/cutr-mvn-repo).

At CUTR, we should run the following at the command-line to create a new artifact:
~~~
mvn -DaltDeploymentRepository=cutr-snapshots::default::file:"/Git Projects/cutr-mvn-repo/snapshots" clean deploy
~~~

Then commit using Git and push new artifacts to Github.

Note that the "snapshots" in the command-line should be replaced with "releases" for release versions.