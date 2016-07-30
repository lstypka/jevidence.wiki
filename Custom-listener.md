Very often developer want to know when test starts, when something goes wrong etc. jEvidence delivers `TestLifecycleListener` which inform you about each test stage. Thanks to this you can, for example, attach screenshot to test report:

```
@Listeners(JEvidenceTestNgListener.class)
public class AbstractTest {

    @BeforeSuite
    public void before() {

        EvidenceReporter.registerListener(new TestLifecycleListener() {
            public void onSuiteStart() {}

            public void onSuiteFinish() {}

            public void onTestStart(TestLifecycle testResult) {
                EvidenceReporter.step(new Step(String.format("Listener : Test started")));
            }

            public void onTestSuccess(TestLifecycle testResult) {
                EvidenceReporter.step(new Step(String.format("Listener : Test success")));
            }

            public void onTestFailure(TestLifecycle testResult) {
                EvidenceReporter.step(new Step(String.format("Listener : Test failure")));
                EvidenceReporter.screenshot(new Screenshot(new File("pathToYourScreenshot")));
            }

            public void onTestSkipped(TestLifecycle testResult) {
                EvidenceReporter.step(new Step(String.format("Listener : Test skipped")));
            }
        });
    }
}

```