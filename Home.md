# Welcome to the serenity-appium-android wiki!

### Running tests on Mobile Devices with Appium in parallel

1. serenity.properties
```
	# Define the default driver
	webdriver.driver = appium

	# Appears at the top of the reports
	serenity.project.name = Appium for Android Native App with Serenity Screenplay 

	# Android CAPS  
	appium.platformName = ANDROID
	appium.app = src/test/resources/apps/metatrader5.apk
	appium.appPackage = net.metaquotes.metatrader5
	appium.appActivity = net.metaquotes.metatrader5.ui.MainActivity
	appium.deviceNames = emulator-6666,emulator-8888
	manage.appium.servers = true
```
The UDID of device needed is set in `appium.deviceNames`. 

Run `adb devices` to get UDID of android devices and then assign them to `appium.deviceNames`. Each UDID is separated by `,` (comma).

_Example:_ 

	appium.deviceNames = emulator-6666,emulator-8888

In case, we have 2 devices with UDID are respectively `emulator-6666` and `emulator-8888`

2. Dependencies

```
		<dependency>
			<groupId>net.serenity-bdd</groupId>
			<artifactId>serenity-core</artifactId>
			<version>2.0.15</version>
			<scope>test</scope>
		</dependency>

		<dependency>
			<groupId>io.appium</groupId>
			<artifactId>java-client</artifactId>
			<version>6.0.0</version>
		</dependency>
```

Parallel mode just existed in `serenity-core` with version 2.0.15 or higher and should work well with appium `java-client` is 6.0.0

3. Plugin configuration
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
			<threadCount>2</threadCount> 
			<systemPropertyVariables>
				<webdriver.driver>${webdriver.driver}</webdriver.driver>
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

The amount of thread should be equal the amount of device. 

The amount in parallel we must set in `<threadCount>x</threadCount>` with x is the mount of device (2)

4. Command execution

```
		mvn clean verify
```