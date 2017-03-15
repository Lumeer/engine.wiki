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
$ mvn clean verify -P-default
```

You can also run just a single test class or a specific method:

```
$ mvn clean verify -P-default -Dit.test=YourTestClass#yourTestMethod
```

### Running tests in IDE

If you want to run integration tests in your IDE, you first need to execute the following command in `Lumeer/engine/war` directory:

```
$ mvn clean dependency:unpack@unpack cargo:run -P-default
```
It will configure and run WildFly. You need to keep it running so Arquillian tests are able to connect and use this application server instance.

Then you can easily run integration tests in your IDE.