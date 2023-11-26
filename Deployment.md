## Quickstart

To quickly start backend including an embedded MongoDB you can follow these steps:

1. Make sure you have built the backend with `mvn install -DskipTests`.
2. Change to the `war` directory.
3. Copy `settings.xml` from the `war` directory to your Maven home (typically `~/.m2`), or copy&paste its content to the relevant parts of your existing `settings.xml` file.
3. While still located in the `war` directory, run `mvn wildfly:run -PstartEngine`.
4. To stop the running backend, simply press `Ctrl+C`.

The rest of this document describes how to use **IntelliJ IDEA** to quickly deploy the application to WildFly application server during the development process. You will need **Ultimate Edition** since the features used here are not available in the Community Edition.
Most of the steps and principles can be applied to another IDE as well.
While deploying the backend to an externally started WildFly server, you also need a standalone MongoDB instance running.

## MongoDB Configuration

A local instance of MongoDB is needed when: deploying application to a standalone WildFly server.
Separate MongoDB is not needed when: running tests (they span their own embedded MongoDB), when starting backed via Maven (as described above).

You can either use docker or the manual way listed below. For docker, run `docker run -itd -p 27017:27017 --name my-mongo mongo`. To stop it run `docker stop my-mongo`. To start it again later with the previous data run `docker start my-mongo`. To discard it, while stopped run `docker rm my-mongo`.

Alternative manual way:

1. Install MongoDB
    1. Go to [MongoDB Download Center](https://www.mongodb.com/download-center)
    1. Download the latest MongoDB for your platform
    1. Install MongoDB according to the instructions on the website
1. Run MongoDB
    1. Run `mongod` in the command line
    1. Keep it running during the development process

You can use [MongoDB plugin](https://plugins.jetbrains.com/plugin/7141-mongo-plugin) for IntelliJ IDEA to see the actual content of the database.

## Importing the project

Prerequisite: Installed JDK 21.

After importing the Maven project open _File -> Project Structure..._ and check the following:

1. _SDKs_ has JDK 21 added.
1. _Project_ has _Projeck SDK_ set to version 21 and _Project language level_ to 20.
1. In _Modules_ all modules' language level set to 20.


## WildFly Configuration

In order to be able to deploy the application by one click, you will need to configure WildFly in your IDE:

1. Prepare WildFly application server
    1. Open a command line in the `engine` folder
    1. Run `mvn clean install -DskipTests`
    1. Go to `war/target` folder
    1. Copy `wildfly-30.0.0.Final` to some other location (preferably outside of the project)
1. Enable **JBoss Integration** plugin
    1. Open IntelliJ IDEA
    1. Go to _File -> Settings -> Plugins_ or _IntelliJ IDEA -> Settings -> Plugins_ on MacOS
    1. Find and check _WildFly_
    1. Apply the changes and restart the IDE
1. Add a new application server
    1. Go to _File -> Settings -> Build, Execution, Deployment -> Application Servers_
    1. Click on a green plus button (Add application server)
    1. Select the path to your copy of `wildfly-30.0.0.Final` directory
    1. Save the changes
1. Modify **Run/Debug Configurations**
    1. Go to _Run -> Edit Configurations..._
    1. Click on the plus button above the list on the left
    1. Select _JBoss/WildFly Server -> Local_
    1. Choose the previously added application server
    1. Change the URL to `http://localhost:8080/lumeer-engine`
    1. Configure _VM options_ to: `-Djboss.server.default.config=standalone.xml -XX:+ExitOnOutOfMemoryError -Xmx1g -Xms1g -XX:+UnlockExperimentalVMOptions -XX:+EnableJVMCI -XX:+UseJVMCICompiler --upgrade-module-path=/Users/mvecera/bin/compiler/ --add-exports=java.desktop/sun.awt=ALL-UNNAMED --add-exports=java.naming/com.sun.jndi.ldap=ALL-UNNAMED --add-opens=java.base/java.lang=ALL-UNNAMED --add-opens=java.base/java.lang.invoke=ALL-UNNAMED --add-opens=java.base/java.lang.reflect=ALL-UNNAMED --add-opens=java.base/java.io=ALL-UNNAMED --add-opens=java.base/java.security=ALL-UNNAMED --add-opens=java.base/java.util=ALL-UNNAMED --add-opens=java.base/java.util.concurrent=ALL-UNNAMED --add-opens=java.management/javax.management=ALL-UNNAMED --add-opens=java.naming/javax.naming=ALL-UNNAMED`
    1. On the _Deployment_ tab add new artifact `engine-war:war exploded`
    1. On the _Startup/Connection_ tab set environment properties `SKIP_SECURITY=true`, `SKIP_LIMITS=true`, `SKIP_PAYMENTS=true`, `ADMIN_USER_EMAILS=<your user email>`
    1. Save the settings

## Application Deployment

After you have successfully configured both MongoDB and WildFly, you can run the application from your IDE:

1. Deploy the application
    1. Select previously created _WildFly 30_ configuration in the top right corner of the screen.
    1. Click run button and wait for the deployment
    1. Access [some REST endpoint](http://localhost:8080/lumeer-engine/rest/example/document) from your browser
1. Redeploy the application
    1. Make some changes in the code
    1. Click _Update application_ button in the left panel on the bottom of the screen
    1. Choose if you want to restart the whole server or just redeploy the application

## Web UI Deployment

See [web-ui README](https://github.com/Lumeer/web-ui/blob/devel/README.md).