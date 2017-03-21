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

If you want to run integration tests in your IDE, you have to properly configure its Arquillian extension.
The tests need to use Arquillian container configuration called _WildFly Managed_ with `wildfly-managed` qualifier set.
If you have the test configuration like this, you should be easily able to run integration tests directly in your IDE.

Make sure your IDE do not use `tests` Maven profile. Otherwise, this approach will not work.