A new library is introduced recently in order to communicate with Wilma Application by using a java library. Its name is *wilma-service.api.jar* right now it is available from the source only. Till it is released officially via JCenter, you can you it in the way described below.

####Build wilma-service-api from source
```
./gradlew -b wilma-service-api/build.gradle clean build createPom uploadArchives -PlocalRepository=file:///opt/wilma/repo/
```
This will create and install wilma-service-api-1.1.DEV.jar into your local repository. You may specify other local repository path too. 
 
####Referring to the jar from your build.gradle
```
#note: myLocalRepository should be specified in gradlew command, 
#      like: /gradlew -PmyLocalRepository=file:///opt/wilma/repo/

repositories {
    maven { url "${myLocalRepository}" }
}

dependencies {
    compile "com.epam.wilma:wilma-service-api:1.1.DEV"
}
```
#### API calls within your apps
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
###Runtime configuration
####Message Logging configuration
| HTTP API call   | HTTP method |  **Wilma-service-api call** |
|----------|:-------------:|------:|
| &lt;Wilma-UI-URL&gt;/config/public/logging/status |  GET | **MessageLoggingControlStatus getMessageLoggingStatus()** |
| &lt;Wilma-UI-URL&gt;/config/admin/logging/on | GET | **boolean setMessageLoggingStatus(MessageLoggingControl.ON)** |
| &lt;Wilma-UI-URL&gt;/config/admin/logging/off | GET | **boolean setMessageLoggingStatus(MessageLoggingControl.OFF)** |

####Operation configuration
| HTTP API call   | HTTP method |  **Wilma-service-api call** |
|----------|:-------------:|------:|
| &lt;Wilma-UI-URL&gt;/config/public/switch/status | GET | **OperationMode getOperationMode()** |
| &lt;Wilma-UI-URL&gt;/config/admin/switch/[MODE]<br/>(where MODE can be wilma, stub and proxy) | GET | **setOperationMode(OperationMode.WILMA)**<br/>**boolean setOperationMode(OperationMode.STUB)**<br/>**boolean setOperationMode(OperationMode.PROXY)** |

####Localhost blocking configuration
| HTTP API call   | HTTP method |  **Wilma-service-api call** |
|----------|:-------------:|------:|
| &lt;Wilma-UI-URL&gt;/config/public/localhost/status | GET | **LocalhostControlStatus getLocalhostBlockingStatus()** |
| &lt;Wilma-UI-URL&gt;/config/admin/localhost/on | GET | **boolean setLocalhostBlockingStatus(LocalhostControl.ON)** |
| &lt;Wilma-UI-URL&gt;/config/admin/localhost/off | GET	| **boolean setLocalhostBlockingStatus(LocalhostControl.OFF)** |

####Handle stub configuration
| HTTP API call   | HTTP method |  **Wilma-service-api call** |
|----------|:-------------:|------:|
| &lt;Wilma-UI-URL&gt;/config/public/stubdescriptor | GET | **JSONObject getStubConfigInformation()** |
| &lt;Wilma-UI-URL&gt;/config/admin/stub/changestatus?nextstatus=&groupname= | GET | **boolean changeStubConfigStatus(groupName, StubConfigStatus.DISABLED/ENABLED)** |
| &lt;Wilma-UI-URL&gt;/config/admin/stub/changeorder?direction=&groupname= | GET | **boolean changeStubConfigOrder(groupName, StubConfigOrder.UP/DOWN)** |
| &lt;Wilma-UI-URL&gt;/config/admin/stub/drop?groupname= | GET | **boolean dropStubConfig(groupName)** |
| &lt;Wilma-UI-URL&gt;/config/admin/stub/save | GET | **boolean persistActualStubConfig()** |

####Providing application information
| HTTP API call   | HTTP method |  **Wilma-service-api call** |
|----------|:-------------:|------:|
| &lt;Wilma-UI-URL&gt;/config/public/actualload | GET | **JSONObject getActualLoadInformation()** |

####Resource uploading
| HTTP API call   | HTTP method |  **Wilma-service-api call** |
|----------|:-------------:|------:|
| &lt;Wilma-UI-URL&gt;/config/admin/stub/conditionchecker?fileName= | POST | **boolean uploadConditionChecker(filename)** |
| &lt;Wilma-UI-URL&gt;/config/admin/stub/templates?fileName= | POST | **boolean uploadTemplate(filename)** |
| &lt;Wilma-UI-URL&gt;/config/admin/stub/templateformatter?fileName= | POST | **boolean uploadTemplateFormatter(filename)** |
| &lt;Wilma-UI-URL&gt;/config/admin/stub/stubconfig?fileName= | POST | **boolean uploadStubConfiguration(filename)** |

####Version information
| HTTP API call   | HTTP method |  **Wilma-service-api call** |
|----------|:-------------:|------:|
| &lt;Wilma-UI-URL&gt;/config/public/version | GET | **String getVersionInformation()** |

####Shut down application
| HTTP API call   | HTTP method |  **Wilma-service-api call** |
|----------|:-------------:|------:|
| &lt;Wilma-UI-URL&gt;/config/admin/shutdown | GET/POST | **boolean shutdownApplication()** |

####Planned calls, not-yet available
| HTTP API call   | HTTP method |  **Wilma-service-api call** |
|----------|:-------------:|------:|
| | GET | **dropAllStubConfig()** |
| &lt;Wilma-UI-URL&gt;/config/public/livesequences | GET | **JSONOBject getSequencesLiveInformation()** |

