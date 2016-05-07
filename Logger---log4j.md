It is possible to handle every log4j event and save it as a step of a test. If you want to take advantage of this mechanism, you should add the following maven dependency to your maven pom.xml:

```
<dependency>
    <groupId>pl.lstypka.jevidence</groupId>
    <artifactId>jevidence-log4j</artifactId>
    <version>1.0</version>
</dependency>
```

When jevidence-log4j library is included in your project, you can register appropriate appender in your test:
```
public class AbstractTest {
    private org.apache.log4j.Logger LOG4J = org.apache.log4j.Logger.getLogger(AbstractTest.class.getName());
    private static JEvidenceLog4jHandler jEvidenceLog4jHandler = new JEvidenceLog4jHandler();

    // constructor or method with annotation @Before, @BeforeSuite etc
    public AbstractTest() {
            LOG4J.getParent().addAppender(jEvidenceLog4jHandler );
    }
}

```

!Important!
Note, the appender should be registered only once. Otherwise, the same test's step may be duplicated. 