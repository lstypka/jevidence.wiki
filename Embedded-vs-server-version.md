#Embedded vs server version

jEvidence can generate reports dedicated for server or not. In the server case, all data connected with execution is loaded asynchronously by $http servis. Unfortunately, this approach will not work if you open index.html in browser (without server). Most browsers don't allow to read files by ajax when page is not running on server. If you try to launch server version of jEvidence index.html page without web server, you may see the following info:

```
Error!

Probably your browser does not allow to load tests execution.
```