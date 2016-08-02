In order to start with jEvidence and jUnit, add the following dependency to your maven pom.xml:

```
<dependency>
    <groupId>pl.stypka.jevidence</groupId>
    <artifactId>jevidence-testng</artifactId>
    <version>1.2.1</version>
</dependency>
```

The next step is register testNg listener to your test:
```
@Listeners(JEvidenceTestNgListener.class)
public abstract class AbstractTest {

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