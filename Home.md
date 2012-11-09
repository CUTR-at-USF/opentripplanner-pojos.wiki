Plain Old Java Objects (POJOs) used for deserializing OpenTripPlanner server responses on Android devices. This project is for legacy OTP servers that don't have a [serverInfo() REST API method](http://www.opentripplanner.org/apidoc/el_ns0_serverInfo.html), which is for OTP server tags 0.8.0 and lower. Versions 0.9.0 and higher should use the versioned OTP POJO projects - TODO.

### Use of this project

This project is used by [OpenTripPlanner for Android mobile app](https://github.com/CUTR-at-USF/OpenTripPlanner-for-Android/wiki), as well as the test project [OTP Java Client](https://github.com/CUTR-at-USF/OTP-Java-Client/wiki/).

While it's mainly designed for Android, with some modifications other Java-based client platforms can use it as well.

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