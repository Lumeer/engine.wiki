This document describes how to use **IntelliJ IDEA** to quickly deploy the application to WildFly application server during the development process. You will need **Ultimate Edition** since the features used here are not available in the Community Edition.

## WildFly Configuration

In order to be able to deploy the application by one click, you will first need to configure WildFly in your IDE:

1. Prepare WildFly application server
    1. Open a command line in the `engine` folder
    1. Run `mvn clean install -DskipTests`
    1. Go to `war/target` folder
    1. Copy `wildfly-10.1.0.Final` to some other location (preferably outside of the project)
1. Enable **JBoss Integration** plugin
    1. Open IntelliJ IDEA
    1. Go to _File -> Settings -> Plugins_
    1. Find and check _JBoss Integration_
    1. Apply the changes and restart the IDE
1. Add a new application server
    1. Go to _File -> Settings -> Build, Execution, Deployment -> Application Servers_
    1. Click on a green plus button (Add application server)
    1. Select the path to your copy of `wildfly-10.1.0.Final` directory
    1. Save the changes
1. Modify **Run/Debug Configurations**
    1. Go to _Run -> Run/Debug Configurations_
    1. Click on a green plus button
    1. Select _JBoss Server -> Local_
    1. Change the name to _Lumeer WildFly_
    1. Choose the previously added application server
    1. Change the URL to `http://localhost:8080/lumeer-engine`
    1. On the _Deployment_ tab add new artifact `engine-war:war`
    1. Save the settings