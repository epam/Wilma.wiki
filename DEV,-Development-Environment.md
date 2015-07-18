## Software Requirements

* Java JDK 7 ([http://www.oracle.com/technetwork/java/javase/downloads/index.html](http://www.oracle.com/technetwork/java/javase/downloads/index.html))
* Eclipse (Juno version), OR IntelliJ IDEA (which one is preferred)
* Gradle Integration for Eclipse/IntelliJ
* Checkstyle Eclipse/IntelliJ plugin
* Git

## Getting Source
Project is available in a git repository on [GitHub](https://github.com/epam/Wilma), the repository URL is: https://github.com/epam/Wilma.git, or via SSH: git@github.com:epam/Wilma.git

It is **recommended to use SSH** to connect to the remote repository, because if you use HTTPS, then you will have to authenticate yourself every time you communicate with the remote repository (Fetch, Push, etc.).

To setup SSH connection, you must generate a public and a private key and set these up properly. 
 
## Building the project with Gradle
Please see [this Wiki page](https://github.com/epam/Wilma/wiki/DEV,-Build-from-Scratch) about how to build Wilma and additional components.

## Running the applications
To run **Wilma**, execute the following command:                `./gradlew -q :wilma-application:wilma-engine:run`

This will use the default property file. If you want to use a property file other than the default you can do so by running the command: `./gradlew -q :wilma-application:wilma-engine:run -PconfigFilePath=pathtomypropertyfile`

To run **Wilma Message Search**, execute the following command: `./gradlew :wilma-message-search:wilma-message-search-engine:run -PconfigFilePath=path_to_my_wilma_search_property_file`

Applications can be started in command line too, of course.

## Running/debugging the project
Use standard Gradle Run/Debug capabilities of your IDE.

## Certificate Handling

Wilma has a wilma.jks file that should be used by apps using Wilma as proxy/stub, in case of secure connection (like httpS). The password of the wilma.jks is: vvilma

The tool that is used to create/manipulate the wilma.cer and wilma.jks is: PORTECLE [http://sourceforge.net/projects/portecle/files/latest/download](http://sourceforge.net/projects/portecle/files/latest/download)  

FYI, if you need to establish 2-way SSL connection, Wilma itself must be started with a jks that has the necessary certificate imported.

## Notes on CI, and info on how official version is created
We use Jenkins jobs to establish CI/CT/CD environments.
- The following command is used to CI build of Wilma & Wilma message Search:
```
chmod 755 ./gradlew

#create "Wilma Stub Service and Proxy Application" and "Wilma Message Search Application"
./gradlew -Psonar_host_url=http://localhost:9000 -Psonar_jdbc_url=jdbc_url -Psonar_jdbc_username=username -Psonar_jdbc_password=password -PlocalRepository=file:///opt/wilma/repo/ clean docs build jacocoReport sonarRunner release -PbuildNumber=$BUILD_NUMBER

#create test client
./gradlew -b wilma-test/wilma-test-client/build.gradle clean build -PbuildNumber=${BUILD_NUMBER} -x checkstyleMain -x checkstyleTest

#create test server
./gradlew -b wilma-test/wilma-test-server/build.gradle clean build -PbuildNumber=${BUILD_NUMBER} -x checkstyleMain -x checkstyleTest
```

- The following command is used to build Browsermob-proxy module for Wilma:
```
chmod 755 gradlew
./gradlew -b browsermob-proxy/build.gradle clean build createPom uploadArchives -PlocalRepository=file:///opt/wilma/repo/ -PbuildNumber=${BUILD_NUMBER} -x checkstyleMain -x checkstyleTest
```

- The following command is used to run functional tests for Wilma (please note, that before it, Wilma and Wilma Test Server is deployed and started on the test environment):
```
chmod 755 ./gradlew

#create a DEV version of the wilma-mock first
./gradlew -b wilma-mock/build.gradle clean build createPom uploadArchives -PlocalRepository=file:///opt/wilma/repo/

#run functional test
./gradlew -b wilma-functionaltest/build.gradle clean run -PlocalRepository=file:///opt/wilma/repo/ -Pwilmahost=localhost -PbuildTag=$BUILD_NUMBER
```

