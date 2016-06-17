#Embedded vs server version

jEvidence can generate reports dedicated for server or not. In the server case, all data connected with execution is loaded asynchronously by $http servis. Unfortunately, this approach will not work if you open index.html in browser (without server). Most browsers don't allow to read files by ajax when page is not running on server. If you try to launch server version of jEvidence index.html page without web server, you may see the following info:

```
Error!

Probably your browser does not allow to load tests execution.
```

Because of these problems, jEvidence generates reports dedicated for non server version by default.
In order to change default behaviour you can change jevidence.embedded property in your jevidence.properties file:
```
jevidence.embedded=true
```
where jevidence.embedded=false means server version and jevidence.embedded=true means standalone version (without server)

Embedded version doesn't use $http servis to load execution data. Instead of this, jEvidence creates special variables (for each execution) which are included in index.html file.