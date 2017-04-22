## Unit tests

Unit tests are automatically run every time you build the project using the following command:

```
$ mvn clean install
```

You may also want to run just a single test class:

```
$ mvn clean test -Dtest=YourTestClass
```

... or a specific method:

```
$ mvn clean test -Dtest=YourTestClass#yourTestMethod
```

## Integration tests

Integration tests are the ones which needs a container (WildFly) to run.
They are switched off by default because it takes more time to run them.
To explicitly run them, use the following command:

```
$ mvn clean verify -Ptests
```

You can also run just a single test class or a specific method:

```
$ mvn clean verify -Ptests -Dit.test=YourTestClass#yourTestMethod
```

### Running tests in IDE

If you want to run integration tests in your IDE, you have to properly configure its Arquillian extension.
The tests need to use Arquillian container configuration called _WildFly Managed_ with `wildfly-managed` qualifier set.
If you have the test configuration like this, you should be easily able to run integration tests directly in your IDE.

Make sure your IDE do not use `tests` Maven profile. Otherwise, this approach will not work.

### Debugging tests in IDE

If you want to debug tests in your IDE, you have to properly configure `Arquillian.xml` file and add new container for debugging.

```xml
   <container qualifier="debug">
      <configuration>
         <property name="jbossHome">${project.build.directory}/wildfly-10.1.0.Final</property>
         <property name="javaVmArguments">-Xmx1024m -XX:MaxPermSize=512m -Xnoagent -Djava.compiler=NONE -Xdebug -Xrunjdwp:transport=dt_socket,server=y,suspend=y,address=5005</property>
      </configuration>
   </container>
```
Except the `wildfly-arquillian-container-managed` Arquillian configuration dependency, `arquillian-protocol-servlet` need to be added with `debug` qualifier set. 

Make sure to set also these elements in your debug settings:
* Remote Debug 
* Transport: Socket 
* Debugger mode: Attach 
* Host: localhost 
* Port: 5005