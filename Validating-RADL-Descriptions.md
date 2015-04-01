# Running the Validation Tool #

The `radl.core.validation.RadlValidator` class implements RADL validation. This class supports the following arguments:

* The output report file name. Defaults to `build/checkstyle/radl-issues.xml`
* One or more file names of RADL descriptions to validate

Validation issues are reported in [CheckStyle](http://checkstyle.sourceforge.net/) format to make it easy to add validation to your Continuous Integration build. The easiest way to do this is using the RADL [Gradle plugin](https://github.com/restful-api-description-language/radl-gradle/wiki). A Maven plug-in is on the roadmap.
