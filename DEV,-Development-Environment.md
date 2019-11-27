## Software Requirements

* Java JDK 8 ([http://www.oracle.com/technetwork/java/javase/downloads/index.html](http://www.oracle.com/technetwork/java/javase/downloads/index.html))
* IntelliJ IDEA Community Edition (or similar IDE for Java programming)
* Git

## Getting Source
Project is available in a git repository on [GitHub](https://github.com/epam/Wilma), the repository URL is: https://github.com/epam/Wilma.git, or via SSH: git@github.com:epam/Wilma.git

It is **recommended to use SSH** to connect to the remote repository, because if you use HTTPS, then you will have to authenticate yourself every time you communicate with the remote repository (Fetch, Push, etc.).

To setup SSH connection, you must generate a public and a private key and set these up properly. 
 
## Building the project with Gradle
Please see [this Wiki page](https://github.com/epam/Wilma/wiki/DEV,-Build-from-Scratch) about how to build Wilma and additional components.

## Running the applications
To run **Wilma**, execute the following command:
```
java -jar wilma-2.0.x.jar wilma.conf.properties
```
Note: replace 'x' with the ID you find in the jar file name.

This will use the default property file. 

Optional: To run **Wilma Message Search**, execute the following command: 
```
java -jar wilma-message-search-2.0.x.jar message.search.conf.properties
```
Note: replace 'x' with the ID you find in the jar file name.

Note2: Use java JDK (with JRE it won't work).

Note3: In case you use Wilma Message Search Application, you must start this before any other Wilma instance that provide messages for the search.

## Running/debugging the project
Use standard Gradle Run/Debug capabilities of your IDE.

## Certificate Handling

Wilma has a wilma.jks file that should be used by apps using Wilma as proxy/stub, in case of secure connection (like httpS). The password of the wilma.jks is: vvilma

The tool that is used to create/manipulate the wilma.cer and wilma.jks is: PORTECLE [http://sourceforge.net/projects/portecle/files/latest/download](http://sourceforge.net/projects/portecle/files/latest/download)  

FYI, if you need to establish 2-way SSL connection, Wilma itself must be started with a jks that has the necessary certificate imported.

## Notes on CI, and info on how official version is created
We use Jenkins jobs to establish CI/CT/CD environments.
- The following command is used to CI build of Wilma & Wilma Message Search:
```
chmod 755 ./gradlew

#create "Wilma Stub Service and Proxy Application" and "Wilma Message Search Application"
./gradlew -Psonar_host_url=http://localhost:9000 -Psonar_jdbc_url=jdbc_url -Psonar_jdbc_username=username -Psonar_jdbc_password=password -PlocalRepository=file:///opt/wilma/repo/ clean docs build jacocoReport sonarRunner release -PbuildNumber=$BUILD_NUMBER

#create test client
./gradlew -b wilma-test/wilma-test-client/build.gradle clean build -PbuildNumber=${BUILD_NUMBER} -x checkstyleMain -x checkstyleTest

#create test server
./gradlew -b wilma-test/wilma-test-server/build.gradle clean build -PbuildNumber=${BUILD_NUMBER} -x checkstyleMain -x checkstyleTest
```

- The following command is used to build browsermob-proxy module for Wilma:
```
chmod 755 gradlew
./gradlew -b browsermob-proxy/build.gradle clean build createPom uploadArchives -PlocalRepository=file:///opt/wilma/repo/ -PbuildNumber=${BUILD_NUMBER} -x checkstyleMain -x checkstyleTest
```

- The following command is used to run functional tests for Wilma (please note, that before it, Wilma and Wilma Test Server is deployed and started on the test environment):
```
chmod 755 ./gradlew

#create a DEV version of the wilma-service-api first
./gradlew -b wilma-service-api/build.gradle clean build createPom uploadArchives -PlocalRepository=file:///opt/wilma/repo/

#run functional test
./gradlew -b wilma-functionaltest/build.gradle clean run -PlocalRepository=file:///opt/wilma/repo/ -Pwilmahost=localhost -PbuildTag=$BUILD_NUMBER
```

- Deploy to Continuous Test Environment

See more information on how the compiled Wilma components are deployed and started on the test environment [here](https://github.com/epam/Wilma/tree/master/config/environment).