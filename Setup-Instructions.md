# Required Downloads
Java (http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)

Maven (https://maven.apache.org/download.cgi)

NodeJS (https://nodejs.org/en/)

git (https://git-scm.com/downloads)

# WildFly

### Install:

1. Download the [wildfly distribution](https://camunda.org/release/camunda-bpm/)
2. Unzip it in your directory 
3. Download the appropriate release from [Centaur Customized Cockpit](https://github.com/martincekodhima/customised-wildfly-camunda-webapp/releases)
4. Copy the war file into `/server/wildfly-10.1.0.Final/standalone/deployments/`
5. Delete the file `camunda-webapp-jboss-7.9.0.war` in `/server/wildfly-10.1.0.Final/standalone/deployments/`
6. Start the server using `./start-camunda.bat`


# Tomcat

### Install:	


Then install grunt globally in the command line (as administrator) with the command:

`npm install -g grunt-cli`

(if npm is not recognized as a command you need to add the nodejs directory to the PATH in environment variables)

Camunda webapp
Clone the camunda webapp from github: https://github.com/camunda/camunda-bpm-webapp 

Then open a command window as administrator and run the following commands:

`cd  <your camunda-bpm-webapp directory>`
`npm install`
`grunt`

Npm install might give some warnings, but should be fine. If it doesn’t work, try
`mvn clean install.`

Then you can run the server using:
`mvn jetty:run -Pdevelop`

Then you should be able to go to http://localhost:8080/camunda/app/cockpit and log in using > jonny1 as username and password.

The instructions on github say you can then simply use: `grunt auto-build` when developing, but that hasn’t worked for me yet.

Cockpit plugin
Clone the custom cockpit plugin from:
https://github.com/stynder/cockpit-plugin

Then you build it using maven. Either open the directory in a command window and run: mvn clean install, or open it as a maven project in some IDE and build from within there.

Add plugin
Add the plugin to the cockpit by adding the following dependency to the dependencies (not dependencyManagement!) in pom.xml in the camunda webapp directory:

```
<dependency>
      <groupId>org.camunda.bpm.cockpit.plugin</groupId>
      <artifactId>cockpit-plugin</artifactId>
      <version>1.0.0</version>
      <scope>runtime</scope>
</dependency>
```

Rebuild
Rebuild the camunda-webapp by running the command grunt again in the webapp directory again, and then setting up the server with: `mvn jetty:run -Pdevelop`.

Now if it all worked, at the cockpit dashboard you should see a custom plugin.


### Tutorials used: 
https://github.com/camunda/camunda-bpm-webapp

https://github.com/camunda/camunda-bpm-examples/tree/master/cockpit/cockpit-sample-plugin