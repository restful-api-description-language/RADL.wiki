# Integrating With Automated Build Systems #

You could run the RADL extraction or Java generation tools from the command line using the `java` command. But you would have to specify the classpath, which doesn't just include the tool class, but also its dependencies, so you probably want to script the code generation.

Better yet, you can make it part of your Continuous Integration build. All build systems have a way of running a Java class and providing arguments and the classpath, so that shouldn't be a problem. Below we give  instructions for the most popular build systems for Java in use in today.

If you are just generating HTML documentation, and can run an XSLT processor in your build system, you can simply run the `radl2html.xsl` transform.  If you are extracting RADL from code or generating code from RADL, then RADL plugins will make your life simpler.

The exact instructions depend on the build system that you use, but all need to [download artifacts from Bintray](https://bintray.com/package/buildSettings?pkgPath=%2Fradl%2FRADL%2Fradl-core).

## Gradle ##

The easiest is to use the [[Gradle RADL Plug-in]]. Alternatively, you can execute the tool class using the `JavaExec` task or via `ant.java`.


## Maven ##

The [[Maven RADL plugin]] is available for automated build with Maven.

Alternatively, you can execute the tool class using the `exec-maven-plugin`. We'll give the example of [[Extracting RADL from Java code]]. Add the following dependency to your `pom.xml`:

    <dependency>
      <groupId>radl</groupId>
      <artifactId>radl-core</artifactId>
      <version>1.0.10</version>
      <scope>provided</scope>
    </dependency>

Also add the following plug-in to your `pom.xml`:

    <plugin>
      <groupId>org.codehaus.mojo</groupId>
      <artifactId>exec-maven-plugin</artifactId>
      <version>1.4.0</version>
      <executions>
        <execution>
          <phase>install</phase> <!-- Or maybe 'compile' -->
           <goals>
             <goal>exec</goal>
           </goals>
         </execution>
       </executions>
       <configuration>
         <executable>java</executable>
         <classpathScope>compile</classpathScope>
         <arguments>
           <argument>-classpath</argument>
           <classpath/>
           <argument>radl.java.extraction.FromJavaRadlExtractor</argument>
           <argument>@extract-radl.properties</argument>
         </arguments>
       </configuration>
    </plugin>

Add a file `extract-radl.properties` in the same directory as your `pom.xml` with the following contents:

    service.name=<your service>
    base.dir=./src/main/java
    radl.file=./<your service>.radl
    java.version=1.7 # Or whatever version you're using
    classpath=<class path of all source code and their dependencies>

Note, for a Maven project, the convenient way to generate the full classpath is to run maven `dependency` tool:
* Go to the root directory of the Maven project
* Run `mvn dependency:build-classpath` in command-line
* Copy the output of the classpath to the property `classpath=` of the file `extract-radl.properties`

## Ant ##

You can execute the tool class using the [java](https://ant.apache.org/manual/Tasks/java.html) task, using the `args` and `classpath` properties to provide the necessary information. Ant doesn't really help you with getting the `radl-core` jar downloaded, but you're probably already using [Ivy](http://ant.apache.org/ivy/) for that.

## Java Call ##
If you do not use any build tools, you are also able to run the RADL tool in Java code. Below is the example.

    FromJavaRadlExtractor radlFromJavaExtractor = new FromJavaRadlExtractor();
    // argumentFile = extract-radl.properties
    radlFromJavaExtractor.run(
          new Arguments(new String[] { "@" + argumentFile.getAbsolutePath() }));
