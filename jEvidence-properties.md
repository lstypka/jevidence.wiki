#jEvidence properties

jEvidence uses three properties so far:

* **jevidence.reportPath** - Indicates where report should be written
* **jevidence.removeExecutions** - Indicates whether old executions should be removed
* **jevidence.maxNumberOfExecutions** - Indicates how many executions should be stored. Old executions are removed only when  jevidence.removeExecutions is set to **true**


Example values:
```
jevidence.reportPath=C:\\reports\jevidence
jevidence.removeExecutions=true
jevidence.maxNumberOfExecutions=50
```