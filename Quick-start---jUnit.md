In order to start with jEvidence and jUnit, add the following dependency to your maven pom.xml:

```
<dependency>
    <groupId>pl.stypka.jevidence</groupId>
    <artifactId>jevidence-junit</artifactId>
    <version>1.1</version>
</dependency>
```

The next step is register jUnit runner to your test:
```
@RunWith(JEvidenceJUnitRunner.class)
public abstract class AbstractTest {
}
```


If you already use another runner, you can create a new one which will be mix of JEvidenceJUnitRunner and your runner. Example jEvidence listener registration in custom runner:

```
public class CustomRunner extends BlockJUnit4ClassRunner {

    private JUnitExecutionListener jUnitExecutionListener = new JUnitExecutionListener();

    public JEvidenceJUnitRunner(Class<?> clazz) throws InitializationError {
        super(clazz);
    }

    @Override
    public void run(RunNotifier notifier) {
        notifier.removeListener(jUnitExecutionListener);
        notifier.addListener(jUnitExecutionListener);
        super.run(notifier);
    }
}
``` 

The last step is creating jevidence.properties file with the following content:

```
jevidence.reportPath=C:\\reports\jevidence
jevidence.removeExecutions=true
jevidence.maxNumberOfExecutions=50
```