## Gradle Setup

Always run gradle using gradle wrapper

``./gradlew or gradlew.bat``

This will take care of the gradle version required for the build

**Important environment variables of interest:**

`JAVA_HOME e.g. C:\dev\java\jdk7_u45`

`JAVA_OPTS e.g. -Xms512m -Xmx512m -XX:MaxPermSize=512m`

### Configure remote debugging

add this in your gradle.properties

`org.gradle.jvmargs=-Xdebug -Xrunjdwp:transport=dt_socket,address=8005,server=y,suspend=n`

**Note:** This is better than putting remote debugging JVM parameters into JAVA_OPTS.