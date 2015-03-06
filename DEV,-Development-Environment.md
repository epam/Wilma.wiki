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
 
## Configuring Project in Eclipse or in IntelliJ IDEA

In case you have the Gradle plugin properly installed, just import the project by using Gradle.
- `./gardlew cleanEclipse eclipse` can be used to generate the initial project setup for Eclipse.
- `./gradlew cleanIdea idea` can be used to generate the initial project setup for IntelliJ IDEA. 

## Building the project with Gradle
To build all, and run tests, simple run
`./gradlew clean jar test`

## Running the applications
To run **Wilma**, execute the following command:                `./gradlew -q :wilma-application:wilma-engine:run`

This will use the default property file. If you want to use a property file other than the default you can do so by running the command: `./gradlew -q :wilma-application:wilma-engine:run -PconfigFilePath=pathtomypropertyfile`

To run **Wilma Message Search**, execute the following command: `./gradlew :wilma-message-search:wilma-message-search-engine:run -PconfigFilePath=pathtomywilmaserachpropertyfile`

Applications can be started in command line too, of course.

## Building BrowserMob Proxy for Wilma
The source contains a subproject: browsermob-proxy, that is a fork from project [BrowserMob Proxy](https://github.com/lightbody/browsermob-proxy). It was extended with 2-way SSL support, with the capability of handling several content types, and enhanced with other little features. To build it, use the following command:
`./gradlew :browsermob-proxy:clean :browsermob-proxy:jar -x :browsermob-proxy:test`
In Wilma, a precompiled binary version is used that is coming from BinTray.    

## Running/debugging the project
Use standard Gradle Run/Debug capabilities of your IDE.

## Certificate Handling

Wilma has a wilma.jks file that should be used by apps using Wilma as proxy/stub, in case of secure connection (like httpS). The password of the wilma.jks is: vvilma

The tool that is used to create/manipulate the wilma.cer and wilma.jks is: PORTECLE [http://sourceforge.net/projects/portecle/files/latest/download](http://sourceforge.net/projects/portecle/files/latest/download)  

FYI, if you need to establish 2-way SSL connection, Wilma itself must be started with a jks that has the necessary certificate imported.

## Notes on CI, and info on how official version is created
We use Jenkins jobs to establish CI/CT/CD environments.
- The following command is used to CI build of Wilma & Wilma message Search:

`./gradlew -Psonar_host_url=http://the_buildmachine:8082/sonar -Psonar_jdbc_username=the_username -Psonar_jdbc_password=the_password clean build -x :browsermob-proxy:build sonarRunner`

- The following command is used to create release build of Wilma:

`./gradlew clean :wilma-application:wilma-engine:build :wilma-application:docs :wilma-application:jacocoReport :wilma-application:checkstyle -PbuildNumber=$BUILD_NUMBER :wilma-application:release`

- The following command is used to create release build of Wilma Message Search:

`./gradlew clean :wilma-message-search:wilma-message-search-engine:build -PbuildNumber=${BUILD_NUMBER} :wilma-message-search:docs :wilma-message-search:checkstyle :wilma-message-search:jacocoReport :wilma-message-search:release`

- The following command is used to CI build of Wilma version of BrowserMob Proxy: 

`./gradlew :browsermob-proxy:clean :browsermob-proxy:build`

- The following command is used to create release build of Wilma version of BrowserMob Proxy:

`./gradlew :browsermob-proxy:clean :browsermob-proxy:jar :browsermob-proxy:artifactoryPublish -Pversion=2.0-beta-8-wilma-0.8.${BUILD_NUMBER} -x :browsermob-proxy:test`
