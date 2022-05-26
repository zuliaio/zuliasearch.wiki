## Zulia Java Client

Repo:
https://maven.ascend-tech.us/repo

Maven
```XML
<repository>
   <id>astMaven</id>
   <name>AST Maven</name>
   <url>https://maven.ascend-tech.us/repo</url>
</repository>
...
<dependency>
	<groupId>io.zulia</groupId>
	<artifactId>zulia-client</artifactId>
	<version>2.4.1</version>
</dependency>
<dependency>
	<groupId>org.mongodb</groupId>
	<artifactId>mongodb-driver-sync</artifactId>
	<version>4.5.0</version>
</dependency>
```

Gradle
```bash

repositories {
    mavenCentral()
    maven {
        url "https://maven.ascend-tech.us/repo/"
    }
}


dependencies {
    implementation 'io.zulia:zulia-client:2.4.1'
    implementation 'org.mongodb:mongodb-driver-sync:4.5.0'
}
```