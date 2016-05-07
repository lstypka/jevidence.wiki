It is possible to handle every logger event and save it as step of test. If you want to take advantage of this mechanism, you should add the following maven dependency to your maven pom.xml:

```
<dependency>
    <groupId>pl.lstypka.jevidence</groupId>
    <artifactId>jevidence-java-logger</artifactId>
    <version>1.0</version>
</dependency>
```

When jevidence-java-logger library is included in your project, you can register appropriate handler in your test:
```
public class AbstractTest {
    private java.util.logging.Logger LOG = java.util.logging.Logger.getLogger(AbstractTest.class.getName());
    private static JEvidenceUtilLoggerHandler jEvidenceUtilLoggerHandler = new JEvidenceUtilLoggerHandler();

    // constructor or method with annotation @Before, @BeforeSuite etc
    public AbstractTest() {
          LOG.getParent().addHandler(jEvidenceUtilLoggerHandler);
    }
}

```

!Important!
Note, handler should be registered only once. Otherwise, the same test's step may be duplicated. 