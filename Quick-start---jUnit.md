In order to start with jEvidence and jUnit, add the following dependency to your maven pom.xml:

```
<dependency>
    <groupId>pl.stypka.jevidence</groupId>
    <artifactId>jevidence-junit</artifactId>
    <version>1.2.1</version>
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

### Add steps, files, screenshots to test report
In order to add something to your test report, you can use `pl.lstypka.jevidence.core.EvidenceReporter` which provides sets  of useful methods. Examples:

```
EvidenceReporter.step(new Step("Listener : Test started"));
EvidenceReporter.step(new Step(Level.ERROR, "Listener : Test failure"));
EvidenceReporter.step(new Step(Level.INFO, "Listener : Test skipped"));
EvidenceReporter.failure(new Failure(Level.ERROR, message, exception));
EvidenceReporter.screenshot(new Screenshot(new File("pathToYourScreenshot")));
```