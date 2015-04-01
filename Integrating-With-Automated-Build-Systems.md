# Integrating With Automated Build Systems #

You could run the RADL extraction or Java generation tools from the command line using the `java` command. But you would have to specify the classpath, which doesn't just include the tool class, but also its dependencies, so you probably want to script the code generation.

Better yet, you can make it part of your Continuous Integration build. All build systems have a way of running a Java class and providing arguments and the classpath, so that shouldn't be a problem. Below we give  instructions for the most popular build systems for Java in use in today.

## Gradle ##

The easiest is to use the [RADL plugin for Gradle](https://github.com/restful-api-description-language/radl-gradle). Alternatively, you can execute the tool class using the `JavaExec` task or via `ant.java`.


## Maven ##

You can execute the tool class using the [maven-exec-plugin](http://mojo.codehaus.org/exec-maven-plugin/). More native support for Maven is on the roadmap. Contributions from the community are welcome!


## Ant ##

You can execute the tool class using the [java](https://ant.apache.org/manual/Tasks/java.html) task, using the `args` and `classpath` properties to provide the necessary information. Ant doesn't really help you with getting the `radl-java` jar downloaded, but you're probably already using [Ivy](http://ant.apache.org/ivy/) for that.
