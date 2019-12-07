A new library is introduced recently in order to communicate with Wilma Application by using a java library. Its name is *wilma-service.api.jar* it is available both from the source and can be referenced directly from JCenter.

#### Using from JCenter
Just add it as external reference. In case of gradle build you may do it in the following way:

```
dependencies {
    compile "com.epam.wilma:wilma-service-api:1.5.177"
}
```

The *available versions* are accessible [here](https://jcenter.bintray.com/com/epam/wilma/wilma-service-api/). 
Please do not use V2.x versions yet, since those ones are prepared for the next version of Wilma, that is not-yet released, and therefore works only with a not-yet released Wilma version that need to be compiled directly from source. Anyway, that version is: `com.epam.wilma:wilma-service-api:2.0.178`

####Using from Source
First of all, you need to build wilma-service-api from its source. Please note, that in the sample below, a local repo is used.

```
./gradlew -b wilma-service-api/build.gradle clean build createPom uploadArchives -PlocalRepository=file:///opt/wilma/repo/
```
This will create and install wilma-service-api-1.x.DEV.jar into your local repository. You may specify other local repository path too. 
 
After the build, you may refer to the prepared jar from your build.gradle
```
#note: myLocalRepository should be specified in gradlew command, 
#      like: gradlew -PmyLocalRepository=file:///opt/wilma/repo/

repositories {
    maven { url "${myLocalRepository}" }
}

dependencies {
    compile "com.epam.wilma:wilma-service-api:1.x.DEV"
}
```
Note: you may find the actual value of '1.x' as `ext.wilmaVersion` property value in `common.gradle` file.
#### API calls within your apps
The following example code shows how to connect to a running Wilma instance, and how to get version information from it.

```

    public void getWilmaVersionInformation() {
        //build connection to Wilma
        Properties props = new Properties();
        props.add("wilma.host", <wilma host name>);
        props.add("wilma.port.internal", <Wilma internal/UI port>);
        WilmaService wilmaService = new WilmaService(props);

        //now get the the actual version of Wilma
        String version = wilmaService.getVersionInformation();
        if (version != null) {
            //you have the Wilma version string in version variable
        } else {
            //ups, there was a communication problem with Wilma
        }

```

## Available API calls right now
### Runtime configuration
#### Message Logging configuration
| HTTP API call   | HTTP method |  **Wilma-service-api call** |
|----------|:-------------:|------:|
| &lt;Wilma-UI-URL&gt;/config/public/logging/status |  GET | **MessageLoggingControlStatus getMessageLoggingStatus()** |
| &lt;Wilma-UI-URL&gt;/config/admin/logging/on | GET | **boolean setMessageLoggingStatus(MessageLoggingControl.ON)** |
| &lt;Wilma-UI-URL&gt;/config/admin/logging/off | GET | **boolean setMessageLoggingStatus(MessageLoggingControl.OFF)** |

#### Operation configuration
| HTTP API call   | HTTP method |  **Wilma-service-api call** |
|----------|:-------------:|------:|
| &lt;Wilma-UI-URL&gt;/config/public/switch/status | GET | **OperationMode getOperationMode()** |
| &lt;Wilma-UI-URL&gt;/config/admin/switch/[MODE]<br/>(where MODE can be wilma, stub and proxy) | GET | **setOperationMode(OperationMode.WILMA)**<br/>**boolean setOperationMode(OperationMode.STUB)**<br/>**boolean setOperationMode(OperationMode.PROXY)** |

#### Localhost blocking configuration
| HTTP API call   | HTTP method |  **Wilma-service-api call** |
|----------|:-------------:|------:|
| &lt;Wilma-UI-URL&gt;/config/public/localhost/status | GET | **LocalhostControlStatus getLocalhostBlockingStatus()** |
| &lt;Wilma-UI-URL&gt;/config/admin/localhost/on | GET | **boolean setLocalhostBlockingStatus(LocalhostControl.ON)** |
| &lt;Wilma-UI-URL&gt;/config/admin/localhost/off | GET	| **boolean setLocalhostBlockingStatus(LocalhostControl.OFF)** |

#### Handle stub configuration
| HTTP API call   | HTTP method |  **Wilma-service-api call** |
|----------|:-------------:|------:|
| &lt;Wilma-UI-URL&gt;/config/public/stubdescriptor | GET | **JSONObject getStubConfigInformation()** |
| &lt;Wilma-UI-URL&gt;/config/admin/stub/changestatus?nextstatus=&groupname= | GET | **boolean changeStubConfigStatus(groupName, StubConfigStatus.DISABLED/ENABLED)** |
| &lt;Wilma-UI-URL&gt;/config/admin/stub/changeorder?direction=&groupname= | GET | **boolean changeStubConfigOrder(groupName, StubConfigOrder.UP/DOWN)** |
| &lt;Wilma-UI-URL&gt;/config/admin/stub/drop?groupname= | GET | **boolean dropStubConfig(groupName)** |
| &lt;Wilma-UI-URL&gt;/config/admin/stub/save | GET | **boolean persistActualStubConfig()** |

#### Providing application information
| HTTP API call   | HTTP method |  **Wilma-service-api call** |
|----------|:-------------:|------:|
| &lt;Wilma-UI-URL&gt;/config/public/actualload | GET | **JSONObject getActualLoadInformation()** |

#### Resource uploading
| HTTP API call   | HTTP method |  **Wilma-service-api call** |
|----------|:-------------:|------:|
| &lt;Wilma-UI-URL&gt;/config/admin/stub/conditionchecker?fileName= | POST | **boolean uploadConditionChecker(filename)** |
| &lt;Wilma-UI-URL&gt;/config/admin/stub/templates?fileName= | POST | **boolean uploadTemplate(filename)** |
| &lt;Wilma-UI-URL&gt;/config/admin/stub/templateformatter?fileName= | POST | **boolean uploadTemplateFormatter(filename)** |
| &lt;Wilma-UI-URL&gt;/config/admin/stub/stubconfig?fileName= | POST | **boolean uploadStubConfiguration(filename)** |

#### Version information
| HTTP API call   | HTTP method |  **Wilma-service-api call** |
|----------|:-------------:|------:|
| &lt;Wilma-UI-URL&gt;/config/public/version | GET | **String getVersionInformation()** |

#### Shut down application
| HTTP API call   | HTTP method |  **Wilma-service-api call** |
|----------|:-------------:|------:|
| &lt;Wilma-UI-URL&gt;/config/admin/shutdown | GET/POST | **boolean shutdownApplication()** |

#### Planned calls, not-yet available
| HTTP API call   | HTTP method |  **Wilma-service-api call** |
|----------|:-------------:|------:|
| | GET | **dropAllStubConfig()** |
| &lt;Wilma-UI-URL&gt;/config/public/livesequences | GET | **JSONOBject getSequencesLiveInformation()** |

## Stub Configuration via API
Since 1.5.x version, further possibilities are available, see: [this page](https://github.com/epam/Wilma/wiki/Stub-Configuration,-via-API)