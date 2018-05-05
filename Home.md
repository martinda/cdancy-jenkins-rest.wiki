# Jenkins REST User Guide

## Logging
Sometimes it can be useful to activate logging and trace HTTP transactions.
For these cases, you need to pass a logging framework to the builder modules list.
For example using SLF4J, this can be done like so:

```java
import org.jclouds.logging.slf4j.config.SLF4JLoggingModule;
...
JenkinsClient client = JenkinsClient.builder()
    .modules(Lists.newArrayList(new SLF4JLoggingModule()))
    .build();
```

In the case of the above example, the logging will require:
- a compile time dependency such as `org.slf4j:slf4j-log4j12:<version>`
- a `log4j.properties` file configuring the logger
- passing the properties file to the application, for example with `JAVA_OPTS=-Dlog4j.configuration=file:log4j.properties`