## maven war jar dependency

### 1. god.test190313

/god.test190313/pom.xml
```
		<plugin>
			<artifactId>maven-war-plugin</artifactId>
			<configuration>
				<attachClasses>true</attachClasses>
			</configuration>
		</plugin>
	</plugins>
</build>

<dependency>
	<groupId>god</groupId>
	<artifactId>test190313-a</artifactId>
	<version>1.0.0</version>
	<type>war</type>
</dependency>
```

mvn clean install

target/test190313-1.0.0.war

target/test190313-1.0.0-classes.jar

### 2. god.test190313-a

/god.test190313-a/pom.xml
```
<dependency>
	<groupId>god</groupId>
	<artifactId>test190313</artifactId>
	<version>1.0.0</version>
	<classifier>classes</classifier>
</dependency>
```

mvn clean install

target/test190313-a-1.0.0.war
