Based on analysis done for #44 we realized that calculating anything related to test execution from within `surefire-provider` is too late, as it will be recalculated for each and every module. Therefore we should try to pre-calculate all relevant data based on user's selected criteria for ordering tests **before the build starts**.

Maven offers a mechanism for this - [Lifecycle Extensions](https://maven.apache.org/examples/maven-3-lifecycle-extensions.html)

By implementing out our `MavenLifecycleParticipant` we can achieve following:

  * pre-calculate all needed data before build actually starts (by hooking to [`#afterSessionStart()`](http://maven.apache.org/ref/3.5.0/apidocs/org/apache/maven/AbstractMavenLifecycleParticipant.html#afterSessionStart(org.apache.maven.execution.MavenSession))
  * collect all relevant data to be send  (by hooking to [`#afterSessionEnd()`](http://maven.apache.org/ref/3.5.0/apidocs/org/apache/maven/AbstractMavenLifecycleParticipant.html#afterSessionEnd(org.apache.maven.execution.MavenSession))
  * attach our configuration dynamically instead of asking user to adjust their pom - this way we can provide seamless experience. This can be achieved by manipulating `MavenSession` object in `afterSessionStart` hook.

### TODO

user experience (build invocation)