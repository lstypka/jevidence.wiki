In order to start with jEvidence and jUnit, add the following dependency to your maven pom.xml:

```
<dependency>
    <groupId>pl.lstypka.jevidence</groupId>
    <artifactId>jevidence-junit</artifactId>
    <version>1.0</version>
</dependency>
```

The next step is register jUnit runner to your test:
```
@RunWith(JEvidenceJUnitRunner.class)
public abstract class AbstractTest {
}
```

The last step is creating jevidence.properties file with the following content:
```
jevidence.reportPath=C:\\reports\jevidence
jevidence.removeExecutions=true
jevidence.maxNumberOfExecutions=50
```