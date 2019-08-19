In FSK-Lab most tests are included in fragments that contains the tests of a host plugin. This is the case of the fragments _de.bund.bfr.knime.fsklab.metadata.model.tests_ and _de.bund.bfr.knime.pmm.common.tests_. Some advantages of this approach are:
* Nice separation of test code
* No class loader. Methods do not need to be public
* Fragment takes all the dependencies from the host plugin and needs minimal configuration.

## Builds
To integrate a test fragment into the Tycho build it is necessary to:
1. Tycho pomless is an extension of Tycho that creates default pom files for most cases. FSK-Lab is using it but the fragment project must have a name ending in _tests_. If not a pom file will be needed using packaging _eclipse-test-plugin_.
1. Include the test fragment in the root folder.
2. Add the test fragment as a child module of the parent pom file in the root folder with artifact id _de.bund.bfr.knime.root_ next to the other modules.

```xml
<modules>
    <!-- Plugins -->
    <module>de.bund.bfr.knime.fsklab.metadata.model</module>
    <module>de.bund.bfr.knime.fsklab.nodes</module>
    <module>de.bund.bfr.knime.fsklab.nodes.common</module>
    <module>de.bund.bfr.knime.fsklab.nodes.deprecated</module>
    <module>de.bund.bfr.knime.fsklab.nodes.deprecated2</module>
    <module>de.bund.bfr.knime.fsklab.preferences</module>
    <module>de.bund.bfr.knime.fsklab.r</module>
    <module>de.bund.bfr.knime.fsklab.type</module>
    <module>de.bund.bfr.knime.fsklab.util</module>
    <module>de.bund.bfr.knime.internal.nodes</module>
    <module>de.bund.bfr.knime.nodes.util</module>
    <module>de.bund.bfr.knime.pmm.bfrdbiface.lib</module>
    <module>de.bund.bfr.knime.pmm.common</module>
    <module>de.bund.bfr.knime.pmm.nodes</module>
    <module>org.hsh.bfr.db</module>
    <module>de.bund.bfr.knime.ext.r</module>

    <!-- Test plugins and fragments -->
    <module>de.bund.bfr.knime.tests</module>
    <!-- <module>de.bund.bfr.knime.testflows</module> -->
    <module>de.bund.bfr.knime.fsklab.metadata.model.tests</module>
    <module>de.bund.bfr.knime.pmm.common.tests</module>

    <!-- Test report -->
    <module>de.bund.bfr.knime.testreport</module>

    <!-- Features -->
    <module>features</module>
    
    <!-- Update site -->
    <module>de.bund.bfr.knime.update</module>
</modules>
```

## Code coverage
The results of the tests in a fragment can be aggregated to the tests report in the project _de.bund.bfr.knime.testreport_. The host plugin or plugin with working code are added as compile dependencies while the tests fragment are added as test dependencies. For example the projects for PMM-Lab common are added as:

```xml
<dependency>
    <groupId>de.bund.bfr.knime</groupId>
    <artifactId>de.bund.bfr.knime.pmm.common</artifactId>
    <version>1.0.0-SNAPSHOT</version>
    <scope>compile</scope>
</dependency>
<dependency>
    <groupId>de.bund.bfr.knime</groupId>
    <artifactId>de.bund.bfr.knime.pmm.common.tests</artifactId>
    <version>1.0.0-SNAPSHOT</version>
    <scope>test</scope>
</dependency>
```

The builds on Travis CI are uploading the test reports to [codecove.io](https://codecov.io/gh/SiLeBAT/FSK-Lab) where they can be accessed. This report is also available locally in the test report project.
![](img/coverage-chart.png "Code coverage chart")