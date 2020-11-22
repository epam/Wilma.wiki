# Building the project from scratch
In case you have a brand new snapshot from the product, and you would like to recreate the product from scratch, the following steps should be done. Use latest JDK 8 during the compilation.

**WARNING! In case you are an end user, and not a Wilma developer, most probably you don't need to build the product at all, simply use its [released versions](https://github.com/epam/Wilma/releases). If you have any problem, just open an Issue in github.**

**NOTE: THIS DESCRIPTION IS VALID FOR WILMA 1.1.x only. BEWARE THAT RIGHT NOW THE _VERY_UNSTABLE_ WILMA 2.0.x-experimental version is in the repository, and its final build method is not stabilized too. Use latest source if you don't afraid of challenges... We warned you...**

**NOTE2:** You may investigate [Travis CI configuration file](https://github.com/epam/Wilma/blob/master/.travis.yml) too, to get information on how to build Wilma (and its extensions) in a CI environment. You may see latest build log at  Travis CI [here](https://travis-ci.org/epam/Wilma). Meanwhile Travis CI is not yet the official build environment of the tool, provides useful information to you in case you would like to build Wilma.

**NOTE3:** You may investigate README.txt file in [config/environment](https://github.com/epam/Wilma/blob/master/config/environment) folder of the repository to get info on how we actually build and test the official version of Wilma.

### Optional Build Step: prepare IDEs
Execute `gradlew cleanIdea idea` or `gradlew cleanEclipse eclipse` targets to generate IDE (IntelliJ or Eclipse) specific files.
 
### Optional Build Step: Using Build Number
By default all module will get build number = `DEV`, like `wilma-2.0.DEV.jar`. In case you would like to distinguish between your builds, just add `buildNumber` parameter to the build command. Example parameter usage for Jenkins jobs:
```
-PbuildNumber=${BUILD_NUMBER}
```

### Using local repository
Some of the modules (*browsermob-proxy-for-Wilma*, *wilma-service-api* and *wilma-autotest*) use local Maven repository to store the built module(s). By default the build scripts are prepared to use `C:/tmp/myRepo` folder and **Windows** machine.
If you work under Linux, or you would like to use another folder for the local Maven repository, 
you need to add `localRepository` parameter to the build command. Example parameter usage on Linux, and use `/opt/wilma/repo` folder as your local Maven repository:
```
-PlocalRepository=file:///opt/wilma/repo/
``` 
### Optional Build Step: Building browsermob-proxy for Wilma
This module is separated within and from Wilma. Wilma use this module as an external module, the official Wilma release use this module from **JCenter** repository. In case of local build, and when the `browsermob-proxy` folder content is not changed, you should skip this build step completely. The latest git version may or may not work (as it is not released), using the official version from JCenter (stable) is highly recommended.
In case you insist on rebuilding Wilma fully, including this module, or something is changed within `browsermob-proxy` folder, you may rebuild the module with the following command:
```
./gradlew -b browsermob-proxy/build.gradle clean build createPom uploadArchives -x checkstyleMain -x checkstyleTest
```
If everything goes well, you should find the just compiled `browsermob-proxy` module installed in your local Maven repo at C:/tmp/myRepo folder (or in the local repository you specified with the -PlocalRepository parameter).

In case you build this locally, before moving to the next step, you need to modify `wilma-application/modules/wilma-browsermob-integration/build.gradle` file, and use the same version you built instead of the official version (quote from that file, the version should be set to 2.0-beta-8-wilma-2.0.DEV). 
```
  compile ('com.epam.wilma:browsermob-proxy:2.0-beta-8-wilma-1.6.177'){
```

### Building Wilma
Execute the following command:
```
./gradlew clean build release
```
After a successful build, you will find 
- Wilma Application zip in folder `wilma-application/build/distributions`, and
- Wilma Message Search Application zip in folder `wilma-message-search/build/distributions`. 

You may extract the zips to somewhere, and start it as it is extracted there, by executing the following command:

**(Optional:) Wilma Message Search Application:**
```
(patch to java in JDK not in JRE!) java -jar wilma-message-search-2.0.DEV.jar message.search.conf.properties 
```
Access to its UI: `http://localhost:9093/`

**Wilma Application:**
```
java -jar wilma-2.0.DEV.jar wilma.conf.properties 
```
Access to its UI: `http://localhost:1234/index/`

NOTE: Wilma Message Search is a support tool of Wilma, it is not necessary to run, but if you would like to, please remember, that the Message Search Application must be started before Wilma.

### Optional Build Step: Building Java Wilma-Service-API for Wilma
This module is separated from Wilma, and can be used in other components/applications those would like to communicate with Wilma effectively. The pre-built official module itself is available at JCenter.  
You may build the module with the following command:
```
./gradlew -b wilma-service-api/build.gradle clean build createPom uploadArchives
```
If everything goes well, you should find the just compiled `wilma-service-api` module installed in your local Maven repository, ready to be used by other projects.

### Optional Build Step: Building .NET Wilma-Service-API for Wilma
This module is separated from Wilma, and can be used in other components/applications those would like to communicate with Wilma effectively. The pre-built official module itself is available at NuGet. 

You may build the module by using Windows machine and compile it with Visual Studio Community edition 2015. 

Also it is possible to compile under linux.

Preparations:

1. get Debian default latest stable
1. install mono-complete and referenceassemblies-pcl as it is described at http://www.mono-project.com/docs/getting-started/install/linux/#debian-ubuntu-and-derivatives
1. aptitude install libgdiplus
1. aptitude install nuget (from now on nuget restore ...sln should work)
1. aptitude install libmono-system-net4.0-cil
1. aptitude install libmono-system-data-datasetextensions4.0-cil
1. aptitude install monodevelop-nunit
1. aptitude install nunit

Build:
4 sln files you might find:

1. wilma-service-api.sln - contains the API dll only.
1. wilma-service-api-tests.sln - contains API and tests.
1. wilma-service-api-tests-console.sln - contains API, test, and a very simple Console Application which calls all the public methods of API.
1. wilma-service-api-nuget-test-console-app.sln - same as above, but uses the official library from NuGet
```
nuget restore wilma-service-api.sln 
xbuild wilma-service-api.sln
nuget restore wilma-service-api-tests.sln 
xbuild wilma-service-api-tests.sln
#run NUnit tests
cd wilma-service-api-tests/bin/Debug
nunit-console wilma-service-api-tests.dll
cd -
nuget restore wilma-service-api-tests-console.sln 
xbuild wilma-service-api-tests-console.sln
nuget restore wilma-service-api-nuget-test-console-app.sln 
xbuild wilma-service-api-nuget-test-console-app.sln
```
If everything goes well, you should find the just compiled `wilma-service-api` dll available.

### Optional Build Step: Building Wilma Test Client and Test Server for Wilma
These modules are separated from Wilma. The Test Client and the Test Server together are used for performance tests, and in addition, the Test Server is used for integration/functional tests (see next section).
You may build these modules with the following command:
```
#create test client
./gradlew -b wilma-test/wilma-test-client/build.gradle clean build -x checkstyleMain -x checkstyleTest

#create test server
./gradlew -b wilma-test/wilma-test-server/build.gradle clean build -x checkstyleMain -x checkstyleTest
```
After run, you should find the just compiled jars in `wilma-test/wilma-test-client/build/lib` and `wilma-test/wilma-test-server/build/lib` folders.

### Optional Build Step: Building Integration/Functional Tests for Wilma
To build Wilma functional tests properly, you need **Wilma Application** and **Wilma Test Server** running with their default settings on a single machine, and execute the following commands (note, that if you performed the optional wilma-service-api build, you may skip the first command):
```
#create a version of the wilma-service-api first
./gradlew -b wilma-service-api/build.gradle clean build createPom uploadArchives

#build functional tests
./gradlew -b wilma-functionaltest/build.gradle clean build

```
In case you would like to execute the functional tests, start Wilma, with default settings, start Wilma Test Server, set their IPs properly (`wilma.host` and `wilma.test.server.host` properties) in `wilma-functionaltest\src\main\resources\wilma-test.properties` file, and start the functional test with this command:
```
./gradlew -b wilma-functionaltest/build.gradle clean run
```
All tests must be green (you may get the results by opening `wilma-functionaltest\build\gepard-result\html\index.html`). Running everything using `localhost`, one of the tests may become not applicable, others still must stay green. 
If you get any other results, either your test environment setup is not perfect, or you made not really perfect changes on the files.

### Optional Build Step: Building Wilma Extras
There are some example plugins developed, and freely available for use and investigate how a certain solution was developed, in `wilma-extras` folder. To build those extras, use the following commands:
```
# you must have Wilma itself compiled and packaged, as all extras use its jar file
./gradlew clean build release

# and after the Wilma build you may compile the extras
./gradlew -b wilma-extras/short.circuit/build.gradle build
./gradlew -b wilma-extras/lookandsay.service/build.gradle build
./gradlew -b wilma-extras/replicator/build.gradle clean build
./gradlew -b wilma-extras/bulkhead/build.gradle clean build
./gradlew -b wilma-extras/random.error.generator/build.gradle clean build
./gradlew -b wilma-extras/circuit.breaker/build.gradle clean build
./gradlew -b wilma-extras/reverse.proxy/build.gradle clean build
```

### Optional Build Step: Deploy to Test Environment and run Automated Functional Tests
Note that the script contents below are highly depending on the available test environment. 

The following Jenkins job is used to deploy Wilma to Test Environment:
```
BUILD_ID=dontKillMe

#copy scripts
rm -f /opt/wilma/bin/*.sh
cp /var/lib/jenkins/jobs/wilma-continuous/workspace/config/environment/*.sh /opt/wilma/bin
chmod 755 /opt/wilma/bin/*.sh

#execute scripts
/opt/wilma/bin/stop-wilma-environment.sh
sleep 3s
/opt/wilma/bin/deploy-wilma-environment.sh
/opt/wilma/bin/start-wilma-environment.sh
```
In addition, the following Jenkins job is used to run the Automated Functional Tests:
```
chmod 755 ./gradlew

#create a DEV version of the wilma-service-api first
./gradlew -b wilma-service-api/build.gradle clean build createPom uploadArchives -PlocalRepository=file:///opt/wilma/repo/

#run functional test
./gradlew -b wilma-functionaltest/build.gradle clean run -PlocalRepository=file:///opt/wilma/repo/ -Pwilmahost=localhost -PbuildTag=$BUILD_NUMBER

```