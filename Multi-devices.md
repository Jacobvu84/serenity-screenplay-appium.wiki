# Multi-devices testing in Serenity Screenplay
---

## pom.xml
1. properties 

Define a properties `appium.deviceNames`

```
	<properties>
		<project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
		<project.reporting.outputEncoding>UTF-8</project.reporting.outputEncoding>
		<serenity.version>2.0.15</serenity.version>
		<serenity.cucumber.version>1.9.20</serenity.cucumber.version>
		<webdriver.driver>appium</webdriver.driver>
		<appium.deviceNames>HT84V1A02563,712KPVH1100063</appium.deviceNames>
	</properties>
```

2. Plugin

You must change thread = 1. `<threadCount>1</threadCount>`
```
<plugin>
	<artifactId>maven-failsafe-plugin</artifactId>
	<version>2.18.1</version>
	<configuration>
		<includes>
                        <include>**/*Test.java</include>
			<include>**/Test*.java</include>
			<include>**/When*.java</include>
			<include>**/*Story.java</include>
		</includes>
		<argLine>-Xmx1024m</argLine>
		<parallel>classes</parallel>
		<threadCount>1</threadCount>
		<systemPropertyVariables>
			<webdriver.driver>${webdriver.driver}</webdriver.driver>
			<appium.deviceNames>${appium.deviceNames}</appium.deviceNames>
		</systemPropertyVariables>
	</configuration>
	<executions>
		<execution>
			<goals>
				<goal>integration-test</goal>
				<goal>verify</goal>
			</goals>
		</execution>
	</executions>
</plugin>
```

3. Command execution
Run tests on devices has udid = `712KPVH1100063` and `ce051605545fb33d05`
```
mvn verify -Dappium.deviceNames = 712KPVH1100063,ce051605545fb33d05 -Dserenity.outputDirectory = target/site/report01
mvn verify -Dappium.deviceNames = ce051605545fb33d05,712KPVH1100063

```

4. Aggregating test results

You may also choose to run a large test suite on several machines in parallel, and then merge the reports together. You can do this simply by copying the contents of the target/site/report01 directories into the target/site/serenity directory of your main project, and generate the aggregate reports from this main project using:
```
     mvn serenity:aggregate
```