## Quickstart

To quickly start backend including an embedded MongoDB you can follow these steps:

1. Make sure you have built the backend with `mvn install -DskipTests`.
2. Change to the `war` directory.
3. Copy `settings.xml` from the `war` directory to your Maven home (typically `~/.m2`), or copy&paste its content to the relevant parts of your existing `settings.xml` file.
3. While still located in the `war` directory, run `mvn wildfly:run -PstartEngine`.
4. To stop the running backend, simply press `Ctrl+C`.

The `startEngine` profile starts its own embedded MongoDB on port 27017, so stop any other MongoDB using that port first.

## Running via Maven with your own MongoDB

Use this when you already have MongoDB running (for example in Docker, see below) or want your own configuration. No IDE is needed.

1. Make sure you have built the backend with `mvn install -DskipTests`. The build prepares WildFly including the GraalVM module in `war/target/wildfly-42.0.0.Final`.
2. Change to the `war` directory and run:

```bash
SKIP_LIMITS=true SKIP_PAYMENTS=true \
mvn wildfly:run -Djboss-as.home=target/wildfly-42.0.0.Final \
  -Dwildfly.javaOpts="-Xmx2g -Xms1g"
```

3. The backend is available at `http://localhost:8080/lumeer-engine`. Press `Ctrl+C` to stop it.

Notes:

* Do not add `-PstartEngine` here, it would start the embedded MongoDB.
* `-Djboss-as.home` is required. Without it the plugin downloads a plain WildFly that lacks the GraalVM module, and automations fail.
* `SKIP_LIMITS` and `SKIP_PAYMENTS` are read from the environment only. They cannot be passed as Java options.
* Login goes through the `lumeer-local` Auth0 tenant configured in `war/src/main/webapp/WEB-INF/web.xml`, which matches the defaults of the web UI. Add your email to `admin_user_emails` in the properties file to get admin rights.
* Do not set `SKIP_SECURITY` together with the default web UI. With it the backend does not load its Auth0 configuration, the login fails with `'domain' cannot be null!` in the server log, and the browser keeps returning to the Auth0 consent page. Use `SKIP_SECURITY=true` only when the web UI runs with `auth: false` in `src/environments/configuration.local.ts`; all requests are then served as the built-in user `aturing@lumeer.io`.
* `-Dwildfly.javaOpts` sets the JVM options of the server. Memory settings are enough; WildFly adds the `--add-opens` and `--add-exports` options on its own.

### Custom configuration

The backend reads its defaults from `defaults-dev.properties` in `lumeer-core/src/main/resources`. To use your own values (database, admin users, API keys):

1. Copy the file to `defaults-dev-<your name>.properties` in the same directory. Files matching `defaults-dev-*.properties` are ignored by git.
2. Rebuild, because the file is packed into the `lumeer-core` jar: `mvn install -DskipTests`.
3. Start the backend with the `LUMEER_DEFAULTS` environment variable:

```bash
SKIP_LIMITS=true SKIP_PAYMENTS=true \
LUMEER_DEFAULTS=defaults-dev-<your name>.properties \
mvn wildfly:run -Djboss-as.home=target/wildfly-42.0.0.Final \
  -Dwildfly.javaOpts="-Xmx2g -Xms1g"
```

The server log prints `Loading default properties from: ...` on startup. Alternatively, add `-Dlumeer.defaults=<file name>` to `wildfly.javaOpts`. Passing `-Dlumeer.defaults` directly to `mvn` only affects tests.

When a new property is added to `defaults-dev.properties` (for example `signing_secret`), add it to your copy as well.

The rest of this document describes how to use **IntelliJ IDEA** to quickly deploy the application to WildFly application server during the development process. You will need **Ultimate Edition** since the features used here are not available in the Community Edition.
Most of the steps and principles can be applied to another IDE as well.
While deploying the backend to an externally started WildFly server, you also need a standalone MongoDB instance running.

## MongoDB Configuration

A local instance of MongoDB is needed when: deploying application to a standalone WildFly server, or running via Maven without the `startEngine` profile.
Separate MongoDB is not needed when: running tests (they span their own embedded MongoDB), when starting backed via Maven with the `startEngine` profile (see Quickstart).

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

Prerequisite: Installed JDK 25.

After importing the Maven project open _File -> Project Structure..._ and check the following:

1. _SDKs_ has JDK 25 added.
1. _Project_ has _Projeck SDK_ set to version 25 and _Project language level_ to 25.
1. In _Modules_ all modules' language level set to 25.


## WildFly Configuration

In order to be able to deploy the application by one click, you will need to configure WildFly in your IDE:

1. Prepare WildFly application server
    1. Open a command line in the `engine` folder
    1. Run `mvn clean install -DskipTests`
    1. Go to `war/target` folder
    1. Copy `wildfly-42.0.0.Final` to some other location (preferably outside of the project)
1. Enable **JBoss Integration** plugin
    1. Open IntelliJ IDEA
    1. Go to _File -> Settings -> Plugins_ or _IntelliJ IDEA -> Settings -> Plugins_ on MacOS
    1. Find and check _WildFly_
    1. Apply the changes and restart the IDE
1. Add a new application server
    1. Go to _File -> Settings -> Build, Execution, Deployment -> Application Servers_
    1. Click on a green plus button (Add application server)
    1. Select the path to your copy of `wildfly-42.0.0.Final` directory
    1. Save the changes
1. Modify **Run/Debug Configurations**
    1. Go to _Run -> Edit Configurations..._
    1. Click on the plus button above the list on the left
    1. Select _JBoss/WildFly Server -> Local_
    1. Choose the previously added application server
    1. Change the URL to `http://localhost:8080/lumeer-engine`
    1. Configure _VM options_ to: `-Djboss.server.default.config=standalone.xml -XX:+ExitOnOutOfMemoryError -Xmx1g -Xms1g --add-exports=java.desktop/sun.awt=ALL-UNNAMED --add-exports=java.naming/com.sun.jndi.ldap=ALL-UNNAMED --add-opens=java.base/java.lang=ALL-UNNAMED --add-opens=java.base/java.lang.invoke=ALL-UNNAMED --add-opens=java.base/java.lang.reflect=ALL-UNNAMED --add-opens=java.base/java.io=ALL-UNNAMED --add-opens=java.base/java.security=ALL-UNNAMED --add-opens=java.base/java.util=ALL-UNNAMED --add-opens=java.base/java.util.concurrent=ALL-UNNAMED --add-opens=java.management/javax.management=ALL-UNNAMED --add-opens=java.naming/javax.naming=ALL-UNNAMED`
    1. On the _Deployment_ tab add new artifact `engine-war:war exploded`
    1. On the _Startup/Connection_ tab set environment properties `SKIP_LIMITS=true`, `SKIP_PAYMENTS=true` (see the note about `SKIP_SECURITY` above; admin users are set by `admin_user_emails` in the properties file, see _Custom configuration_ above)
    1. Save the settings

## Application Deployment

After you have successfully configured both MongoDB and WildFly, you can run the application from your IDE:

1. Deploy the application
    1. Select previously created _WildFly 42_ configuration in the top right corner of the screen.
    1. Click run button and wait for the deployment
    1. Access [some REST endpoint](http://localhost:8080/lumeer-engine/rest/example/document) from your browser
1. Redeploy the application
    1. Make some changes in the code
    1. Click _Update application_ button in the left panel on the bottom of the screen
    1. Choose if you want to restart the whole server or just redeploy the application

## Web UI Deployment

See [web-ui README](https://github.com/Lumeer/web-ui/blob/devel/README.md).