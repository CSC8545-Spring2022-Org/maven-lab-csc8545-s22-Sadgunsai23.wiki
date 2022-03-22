Part 1: Checkstyle via Maven
In what section is Checkstyle configured? - In pom.xml file under plugin section
Where is the configuration file located? - /src/main/resources/checkstyle-config-studio.xml
For checkstyle:check, try running it twice with checkstyle.failOnViolation set to true and to false
What is the difference? - build is success when failOnViolation is false and failed when true.
checkstyle:checkstyle
checkstyle.failOnViolation - false
[INFO] Scanning for projects...
[INFO] 
[INFO] ------------------------< edu.studio:maven-lab >------------------------
[INFO] Building maven-lab 0.0.1-SNAPSHOT
[INFO] --------------------------------[ jar ]---------------------------------
[INFO] Downloading from : https://repo.maven.apache.org/maven2/org/apache/maven/plugins/maven-jar-plugin/2.4/maven-jar-plugin-2.4.pom
[INFO] Downloaded from : https://repo.maven.apache.org/maven2/org/apache/maven/plugins/maven-jar-plugin/2.4/maven-jar-plugin-2.4.pom (5.8 kB at 12 kB/s)
[INFO] 
[INFO] --- maven-clean-plugin:2.5:clean (default-clean) @ maven-lab ---
[INFO] Deleting D:\Villanova\Spring_2022\Software Studio\maven-lab-csc8545-s22-Sadgunsai23\target
[INFO] 
[INFO] --- maven-resources-plugin:2.6:resources (default-resources) @ maven-lab ---
[INFO] Using 'UTF-8' encoding to copy filtered resources.
[INFO] skip non existing resourceDirectory D:\Villanova\Spring_2022\Software Studio\maven-lab-csc8545-s22-Sadgunsai23\src\main\resources
[INFO] 
[INFO] --- maven-compiler-plugin:3.1:compile (default-compile) @ maven-lab ---
[INFO] Changes detected - recompiling the module!
[INFO] Compiling 1 source file to D:\Villanova\Spring_2022\Software Studio\maven-lab-csc8545-s22-Sadgunsai23\target\classes
[INFO] 
[INFO] --- maven-resources-plugin:2.6:testResources (default-testResources) @ maven-lab ---
[INFO] Using 'UTF-8' encoding to copy filtered resources.
[INFO] skip non existing resourceDirectory D:\Villanova\Spring_2022\Software Studio\maven-lab-csc8545-s22-Sadgunsai23\src\test\resources
[INFO] 
[INFO] --- maven-compiler-plugin:3.1:testCompile (default-testCompile) @ maven-lab ---
[INFO] Changes detected - recompiling the module!
[INFO] Compiling 1 source file to D:\Villanova\Spring_2022\Software Studio\maven-lab-csc8545-s22-Sadgunsai23\target\test-classes
[INFO] 
[INFO] --- maven-surefire-plugin:2.22.2:test (default-test) @ maven-lab ---
[INFO] 
[INFO] -------------------------------------------------------
[INFO]  T E S T S
[INFO] -------------------------------------------------------
[INFO] Running edu.studio.sample.SampleTest
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.033 s - in edu.studio.sample.SampleTest
[INFO] 
[INFO] Results:
[INFO] 
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0
[INFO] 
[INFO] 
[INFO] --- maven-jar-plugin:2.4:jar (default-jar) @ maven-lab ---
[INFO] Downloading from : https://repo.maven.apache.org/maven2/org/apache/maven/maven-archiver/2.5/maven-archiver-2.5.pom
[INFO] Downloaded from : https://repo.maven.apache.org/maven2/org/apache/maven/maven-archiver/2.5/maven-archiver-2.5.pom (4.5 kB at 59 kB/s)
[INFO] Downloading from : https://repo.maven.apache.org/maven2/org/codehaus/plexus/plexus-archiver/2.1/plexus-archiver-2.1.pom
[INFO] Downloaded from : https://repo.maven.apache.org/maven2/org/codehaus/plexus/plexus-archiver/2.1/plexus-archiver-2.1.pom (2.8 kB at 54 kB/s)
[INFO] Downloading from : https://repo.maven.apache.org/maven2/org/codehaus/plexus/plexus-io/2.0.2/plexus-io-2.0.2.pom
[INFO] Downloaded from : https://repo.maven.apache.org/maven2/org/codehaus/plexus/plexus-io/2.0.2/plexus-io-2.0.2.pom (1.7 kB at 23 kB/s)
[INFO] Downloading from : https://repo.maven.apache.org/maven2/org/codehaus/plexus/plexus-components/1.1.19/plexus-components-1.1.19.pom
[INFO] Downloaded from : https://repo.maven.apache.org/maven2/org/codehaus/plexus/plexus-components/1.1.19/plexus-components-1.1.19.pom (2.7 kB at 57 kB/s)
[INFO] Downloading from : https://repo.maven.apache.org/maven2/org/codehaus/plexus/plexus-interpolation/1.15/plexus-interpolation-1.15.pom
[INFO] Downloaded from : https://repo.maven.apache.org/maven2/org/codehaus/plexus/plexus-interpolation/1.15/plexus-interpolation-1.15.pom (1.0 kB at 17 kB/s)
[INFO] Downloading from : https://repo.maven.apache.org/maven2/commons-lang/commons-lang/2.1/commons-lang-2.1.pom
[INFO] Downloaded from : https://repo.maven.apache.org/maven2/commons-lang/commons-lang/2.1/commons-lang-2.1.pom (9.9 kB at 41 kB/s)
[INFO] Downloading from : https://repo.maven.apache.org/maven2/classworlds/classworlds/1.1-alpha-2/classworlds-1.1-alpha-2.jar
[INFO] Downloading from : https://repo.maven.apache.org/maven2/org/codehaus/plexus/plexus-io/2.0.2/plexus-io-2.0.2.jar
[INFO] Downloading from : https://repo.maven.apache.org/maven2/org/codehaus/plexus/plexus-archiver/2.1/plexus-archiver-2.1.jar
[INFO] Downloading from : https://repo.maven.apache.org/maven2/org/codehaus/plexus/plexus-interpolation/1.15/plexus-interpolation-1.15.jar
[INFO] Downloading from : https://repo.maven.apache.org/maven2/org/apache/maven/maven-archiver/2.5/maven-archiver-2.5.jar
[INFO] Downloaded from : https://repo.maven.apache.org/maven2/org/codehaus/plexus/plexus-io/2.0.2/plexus-io-2.0.2.jar (58 kB at 525 kB/s)
[INFO] Downloading from : https://repo.maven.apache.org/maven2/commons-lang/commons-lang/2.1/commons-lang-2.1.jar
[INFO] Downloaded from : https://repo.maven.apache.org/maven2/org/apache/maven/maven-archiver/2.5/maven-archiver-2.5.jar (22 kB at 169 kB/s)
[INFO] Downloaded from : https://repo.maven.apache.org/maven2/org/codehaus/plexus/plexus-interpolation/1.15/plexus-interpolation-1.15.jar (60 kB at 411 kB/s)
[INFO] Downloaded from : https://repo.maven.apache.org/maven2/classworlds/classworlds/1.1-alpha-2/classworlds-1.1-alpha-2.jar (38 kB at 253 kB/s)
[INFO] Downloaded from : https://repo.maven.apache.org/maven2/commons-lang/commons-lang/2.1/commons-lang-2.1.jar (208 kB at 1.5 MB/s)
[INFO] Downloaded from : https://repo.maven.apache.org/maven2/org/codehaus/plexus/plexus-archiver/2.1/plexus-archiver-2.1.jar (184 kB at 654 kB/s)
[INFO] Building jar: D:\Villanova\Spring_2022\Software Studio\maven-lab-csc8545-s22-Sadgunsai23\target\maven-lab-0.0.1-SNAPSHOT.jar
[INFO] 
[INFO] --- maven-assembly-plugin:3.2.0:single (default) @ maven-lab ---
[INFO] Downloading from : https://repo.maven.apache.org/maven2/org/apache/maven/shared/maven-common-artifact-filters/3.1.0/maven-common-artifact-filters-3.1.0.pom
[INFO] Downloaded from : https://repo.maven.apache.org/maven2/org/apache/maven/shared/maven-common-artifact-filters/3.1.0/maven-common-artifact-filters-3.1.0.pom (5.3 kB at 115 kB/s)
[INFO] Downloading from : https://repo.maven.apache.org/maven2/org/apache/maven/shared/maven-shared-utils/3.1.0/maven-shared-utils-3.1.0.pom
[INFO] Downloaded from : https://repo.maven.apache.org/maven2/org/apache/maven/shared/maven-shared-utils/3.1.0/maven-shared-utils-3.1.0.pom (5.0 kB at 29 kB/s)
[INFO] Downloading from : https://repo.maven.apache.org/maven2/org/apache/maven/shared/maven-artifact-transfer/0.11.0/maven-artifact-transfer-0.11.0.pom
[INFO] Downloaded from : https://repo.maven.apache.org/maven2/org/apache/maven/shared/maven-artifact-transfer/0.11.0/maven-artifact-transfer-0.11.0.pom (11 kB at 174 kB/s)
[INFO] Downloading from : https://repo.maven.apache.org/maven2/org/apache/maven/shared/maven-common-artifact-filters/3.0.1/maven-common-artifact-filters-3.0.1.pom
[INFO] Downloaded from : https://repo.maven.apache.org/maven2/org/apache/maven/shared/maven-common-artifact-filters/3.0.1/maven-common-artifact-filters-3.0.1.pom (4.8 kB at 85 kB/s)
[INFO] Downloading from : https://repo.maven.apache.org/maven2/org/codehaus/plexus/plexus-utils/3.1.1/plexus-utils-3.1.1.pom
[INFO] Downloaded from : https://repo.maven.apache.org/maven2/org/codehaus/plexus/plexus-utils/3.1.1/plexus-utils-3.1.1.pom (5.1 kB at 83 kB/s)
[INFO] Downloading from : https://repo.maven.apache.org/maven2/commons-codec/commons-codec/1.11/commons-codec-1.11.pom
[INFO] Downloaded from : https://repo.maven.apache.org/maven2/commons-codec/commons-codec/1.11/commons-codec-1.11.pom (14 kB at 229 kB/s)
[INFO] Downloading from : https://repo.maven.apache.org/maven2/org/slf4j/slf4j-api/1.7.5/slf4j-api-1.7.5.pom
[INFO] Downloaded from : https://repo.maven.apache.org/maven2/org/slf4j/slf4j-api/1.7.5/slf4j-api-1.7.5.pom (2.7 kB at 49 kB/s)
[INFO] Downloading from : https://repo.maven.apache.org/maven2/org/slf4j/slf4j-parent/1.7.5/slf4j-parent-1.7.5.pom
[INFO] Downloaded from : https://repo.maven.apache.org/maven2/org/slf4j/slf4j-parent/1.7.5/slf4j-parent-1.7.5.pom (12 kB at 219 kB/s)
[INFO] Downloading from : https://repo.maven.apache.org/maven2/commons-codec/commons-codec/1.6/commons-codec-1.6.pom
[INFO] Downloaded from : https://repo.maven.apache.org/maven2/commons-codec/commons-codec/1.6/commons-codec-1.6.pom (11 kB at 83 kB/s)
[INFO] Downloading from : https://repo.maven.apache.org/maven2/org/apache/commons/commons-parent/22/commons-parent-22.pom
[INFO] Downloaded from : https://repo.maven.apache.org/maven2/org/apache/commons/commons-parent/22/commons-parent-22.pom (42 kB at 552 kB/s)
[INFO] Downloading from : https://repo.maven.apache.org/maven2/org/apache/maven/shared/maven-common-artifact-filters/3.1.0/maven-common-artifact-filters-3.1.0.jar
[INFO] Downloading from : https://repo.maven.apache.org/maven2/org/apache/maven/shared/maven-artifact-transfer/0.11.0/maven-artifact-transfer-0.11.0.jar
[INFO] Downloading from : https://repo.maven.apache.org/maven2/org/apache/maven/shared/maven-shared-utils/3.1.0/maven-shared-utils-3.1.0.jar
[INFO] Downloading from : https://repo.maven.apache.org/maven2/org/codehaus/plexus/plexus-interpolation/1.25/plexus-interpolation-1.25.jar
[INFO] Downloading from : https://repo.maven.apache.org/maven2/org/slf4j/slf4j-api/1.7.5/slf4j-api-1.7.5.jar
[INFO] Downloaded from : https://repo.maven.apache.org/maven2/org/apache/maven/shared/maven-artifact-transfer/0.11.0/maven-artifact-transfer-0.11.0.jar (128 kB at 794 kB/s)
[INFO] Downloaded from : https://repo.maven.apache.org/maven2/org/slf4j/slf4j-api/1.7.5/slf4j-api-1.7.5.jar (26 kB at 162 kB/s)
[INFO] Downloaded from : https://repo.maven.apache.org/maven2/org/apache/maven/shared/maven-common-artifact-filters/3.1.0/maven-common-artifact-filters-3.1.0.jar (61 kB at 378 kB/s)
[INFO] Downloading from : https://repo.maven.apache.org/maven2/commons-codec/commons-codec/1.6/commons-codec-1.6.jar
[INFO] Downloaded from : https://repo.maven.apache.org/maven2/org/codehaus/plexus/plexus-interpolation/1.25/plexus-interpolation-1.25.jar (85 kB at 511 kB/s)
[INFO] Downloaded from : https://repo.maven.apache.org/maven2/org/apache/maven/shared/maven-shared-utils/3.1.0/maven-shared-utils-3.1.0.jar (164 kB at 697 kB/s)
[INFO] Downloaded from : https://repo.maven.apache.org/maven2/commons-codec/commons-codec/1.6/commons-codec-1.6.jar (233 kB at 1.9 MB/s)
[INFO] Building jar: D:\Villanova\Spring_2022\Software Studio\maven-lab-csc8545-s22-Sadgunsai23\target\maven-lab-0.0.1-SNAPSHOT-jar-with-dependencies.jar
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
[INFO] Total time:  19.959 s
[INFO] Finished at: 2022-03-22T00:20:21-04:00
[INFO] ------------------------------------------------------------------------

checkstyle.failOnViolation - true
[INFO] Scanning for projects...
[INFO] 
[INFO] -------------------< edu.studio:advanced-maven-demo >-------------------
[INFO] Building advanced-maven-demo 0.0.1-SNAPSHOT
[INFO] --------------------------------[ jar ]---------------------------------
[INFO] 
[INFO] --- maven-checkstyle-plugin:3.0.0:checkstyle (default-cli) @ advanced-maven-demo ---
[INFO] Starting audit...
[ERROR] D:\Villanova\Spring_2022\Software Studio\advanced-maven-demo-8545s22\src\main\java\edu\studio\sample\ConsoleApp.java:27:22: Must have at least one statement. [EmptyBlock]
[ERROR] D:\Villanova\Spring_2022\Software Studio\advanced-maven-demo-8545s22\src\main\java\edu\studio\sample\ConsoleApp.java:30:14: Must have at least one statement. [EmptyBlock]
[ERROR] D:\Villanova\Spring_2022\Software Studio\advanced-maven-demo-8545s22\src\main\java\edu\studio\sample\ConsoleApp.java:37:9: Empty statement. [EmptyStatement]
Audit done.
[INFO] There are 3 errors reported by Checkstyle 6.18 with D:\Villanova\Spring_2022\Software Studio\advanced-maven-demo-8545s22/src/main/resources/checkstyle-config-studio.xml ruleset.
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
[INFO] Total time:  2.254 s
[INFO] Finished at: 2022-03-22T00:52:14-04:00
[INFO] ------------------------------------------------------------------------

checkstyle:check
checkstyle.failOnViolation - false
SLF4J: Found binding in [jar:file:/C:/Users/sadgu/.p2/pool/plugins/org.eclipse.m2e.maven.runtime.slf4j.simple_1.16.0.20200610-1735/jars/slf4j-simple-1.7.5.jar!/org/slf4j/impl/StaticLoggerBinder.class]
SLF4J: Found binding in [file:/C:/Users/sadgu/eclipse/java-2020-12/eclipse/configuration/org.eclipse.osgi/5/0/.cp/org/slf4j/impl/StaticLoggerBinder.class]
SLF4J: See http://www.slf4j.org/codes.html#multiple_bindings for an explanation.
SLF4J: Actual binding is of type [org.slf4j.impl.SimpleLoggerFactory]
SLF4J: Class path contains multiple SLF4J bindings.
SLF4J: Found binding in [jar:file:/C:/Users/sadgu/.p2/pool/plugins/org.eclipse.m2e.maven.runtime.slf4j.simple_1.16.0.20200610-1735/jars/slf4j-simple-1.7.5.jar!/org/slf4j/impl/StaticLoggerBinder.class]
SLF4J: Found binding in [file:/C:/Users/sadgu/eclipse/java-2020-12/eclipse/configuration/org.eclipse.osgi/5/0/.cp/org/slf4j/impl/StaticLoggerBinder.class]
SLF4J: See http://www.slf4j.org/codes.html#multiple_bindings for an explanation.
SLF4J: Actual binding is of type [org.slf4j.impl.SimpleLoggerFactory]
[INFO] Scanning for projects...
[INFO] 
[INFO] -------------------< edu.studio:advanced-maven-demo >-------------------
[INFO] Building advanced-maven-demo 0.0.1-SNAPSHOT
[INFO] --------------------------------[ jar ]---------------------------------
[INFO] 
[INFO] --- maven-checkstyle-plugin:3.0.0:checkstyle (default-cli) @ advanced-maven-demo ---
[INFO] Starting audit...
[ERROR] D:\Villanova\Spring_2022\Software Studio\advanced-maven-demo-8545s22\src\main\java\edu\studio\sample\ConsoleApp.java:27:22: Must have at least one statement. [EmptyBlock]
[ERROR] D:\Villanova\Spring_2022\Software Studio\advanced-maven-demo-8545s22\src\main\java\edu\studio\sample\ConsoleApp.java:30:14: Must have at least one statement. [EmptyBlock]
[ERROR] D:\Villanova\Spring_2022\Software Studio\advanced-maven-demo-8545s22\src\main\java\edu\studio\sample\ConsoleApp.java:37:9: Empty statement. [EmptyStatement]
Audit done.
[INFO] There are 3 errors reported by Checkstyle 6.18 with D:\Villanova\Spring_2022\Software Studio\advanced-maven-demo-8545s22/src/main/resources/checkstyle-config-studio.xml ruleset.
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
[INFO] Total time:  1.972 s
[INFO] Finished at: 2022-03-22T00:52:57-04:00
[INFO] ------------------------------------------------------------------------

checkstyle.failOnViolation - true
[INFO] Scanning for projects...
[INFO] 
[INFO] -------------------< edu.studio:advanced-maven-demo >-------------------
[INFO] Building advanced-maven-demo 0.0.1-SNAPSHOT
[INFO] --------------------------------[ jar ]---------------------------------
[INFO] 
[INFO] --- maven-checkstyle-plugin:3.0.0:check (default-cli) @ advanced-maven-demo ---
[INFO] Starting audit...
[ERROR] D:\Villanova\Spring_2022\Software Studio\advanced-maven-demo-8545s22\src\main\java\edu\studio\sample\ConsoleApp.java:27:22: Must have at least one statement. [EmptyBlock]
[ERROR] D:\Villanova\Spring_2022\Software Studio\advanced-maven-demo-8545s22\src\main\java\edu\studio\sample\ConsoleApp.java:30:14: Must have at least one statement. [EmptyBlock]
[ERROR] D:\Villanova\Spring_2022\Software Studio\advanced-maven-demo-8545s22\src\main\java\edu\studio\sample\ConsoleApp.java:37:9: Empty statement. [EmptyStatement]
Audit done.
[INFO] There are 3 errors reported by Checkstyle 6.18 with D:\Villanova\Spring_2022\Software Studio\advanced-maven-demo-8545s22/src/main/resources/checkstyle-config-studio.xml ruleset.
[ERROR] src\main\java\edu\studio\sample\ConsoleApp.java:[27,22] (blocks) EmptyBlock: Must have at least one statement.
[ERROR] src\main\java\edu\studio\sample\ConsoleApp.java:[30,14] (blocks) EmptyBlock: Must have at least one statement.
[ERROR] src\main\java\edu\studio\sample\ConsoleApp.java:[37,9] (coding) EmptyStatement: Empty statement.
[INFO] ------------------------------------------------------------------------
[INFO] BUILD FAILURE
[INFO] ------------------------------------------------------------------------
[INFO] Total time:  1.509 s
[INFO] Finished at: 2022-03-22T00:55:01-04:00
[INFO] ------------------------------------------------------------------------
[ERROR] Failed to execute goal org.apache.maven.plugins:maven-checkstyle-plugin:3.0.0:check (default-cli) on project advanced-maven-demo: You have 3 Checkstyle violations. -> [Help 1]
[ERROR] 
[ERROR] To see the full stack trace of the errors, re-run Maven with the -e switch.
[ERROR] Re-run Maven using the -X switch to enable full debug logging.
[ERROR] 
[ERROR] For more information about the errors and possible solutions, please read the following articles:
[ERROR] [Help 1] http://cwiki.apache.org/confluence/display/MAVEN/MojoFailureException

Where are the results stored? - Checkstyle-cachefile Checkstyle-checker Checkstyle-result files are created in the target folder
Identify checkstyle errors found - Must have at least one statement - 2 occurrences, Empty statement - 1 occurence

Part 2: Generate project site
In what sections of pom.xml do you see this customization? - In reporting element section of pom.xml. Checkstyle and junit testing to be configured in project.
Explore the sections of the site and note them in the wiki - site describes the project information Plugin management: Maven-antrun-plugin, Maven-assembly-plugin, Maven-dependency-plugin, Maven-release-plugin and dependencies information in the project.

Project reports – checkstyle violations are mentioned. Surefire reported the SampleTest run and it was successfully run 100% Source Xref shows the class file of ConsoleApp. Test Source Xref shows the class file of SampleTest displaying the contents of SampleTest.java

Part 3: Import existing Maven project to IDE and run Maven build

Clean-
[INFO] Scanning for projects...
[INFO] Inspecting build with total of 1 modules...
[INFO] Installing Nexus Staging features:
[INFO]   ... total of 1 executions of maven-deploy-plugin replaced with nexus-staging-maven-plugin
[INFO] 
[INFO] -------------------------< org.redfx:strange >--------------------------
[INFO] Building Strange 0.1.2-SNAPSHOT
[INFO] --------------------------------[ jar ]---------------------------------
[INFO] 
[INFO] --- maven-clean-plugin:2.5:clean (default-clean) @ strange ---
[INFO] Deleting D:\Villanova\Spring_2022\Software Studio\strange\target
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
[INFO] Total time:  2.140 s
[INFO] Finished at: 2022-03-22T15:00:00-04:00
[INFO] ------------------------------------------------------------------------

Compile:
[INFO] Scanning for projects...
[INFO] Inspecting build with total of 1 modules...
[INFO] Installing Nexus Staging features:
[INFO]   ... total of 1 executions of maven-deploy-plugin replaced with nexus-staging-maven-plugin
[INFO] 
[INFO] -------------------------< org.redfx:strange >--------------------------
[INFO] Building Strange 0.1.2-SNAPSHOT
[INFO] --------------------------------[ jar ]---------------------------------
[INFO] 
[INFO] --- maven-resources-plugin:2.6:resources (default-resources) @ strange ---
[INFO] Using 'UTF-8' encoding to copy filtered resources.
[INFO] skip non existing resourceDirectory D:\Villanova\Spring_2022\Software Studio\strange\src\main\resources
[INFO] 
[INFO] --- maven-compiler-plugin:3.7.0:compile (default-compile) @ strange ---
[INFO] Changes detected - recompiling the module!
[INFO] Compiling 48 source files to D:\Villanova\Spring_2022\Software Studio\strange\target\classes
[INFO] /D:/Villanova/Spring_2022/Software Studio/strange/src/main/java/org/redfx/strange/BlockGate.java: Some input files use unchecked or unsafe operations.
[INFO] /D:/Villanova/Spring_2022/Software Studio/strange/src/main/java/org/redfx/strange/BlockGate.java: Recompile with -Xlint:unchecked for details.
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
[INFO] Total time:  6.452 s
[INFO] Finished at: 2022-03-22T15:00:39-04:00
[INFO] ------------------------------------------------------------------------

[[https://github.com/CSC8545-Spring2022-Org/maven-lab-csc8545-s22-Sadgunsai23/wiki/compile.jpg|alt=compile]]

Pacakge:
[INFO] Scanning for projects...
[INFO] Inspecting build with total of 1 modules...
[INFO] Installing Nexus Staging features:
[INFO]   ... total of 1 executions of maven-deploy-plugin replaced with nexus-staging-maven-plugin
[INFO] 
[INFO] -------------------------< org.redfx:strange >--------------------------
[INFO] Building Strange 0.1.2-SNAPSHOT
[INFO] --------------------------------[ jar ]---------------------------------
[INFO] 
[INFO] --- maven-resources-plugin:2.6:resources (default-resources) @ strange ---
[INFO] Using 'UTF-8' encoding to copy filtered resources.
[INFO] skip non existing resourceDirectory D:\Villanova\Spring_2022\Software Studio\strange\src\main\resources
[INFO] 
[INFO] --- maven-compiler-plugin:3.7.0:compile (default-compile) @ strange ---
[INFO] Nothing to compile - all classes are up to date
[INFO] 
[INFO] --- maven-resources-plugin:2.6:testResources (default-testResources) @ strange ---
[INFO] Using 'UTF-8' encoding to copy filtered resources.
[INFO] skip non existing resourceDirectory D:\Villanova\Spring_2022\Software Studio\strange\src\test\resources
[INFO] 
[INFO] --- maven-compiler-plugin:3.7.0:testCompile (default-testCompile) @ strange ---
[INFO] Changes detected - recompiling the module!
[INFO] Compiling 24 source files to D:\Villanova\Spring_2022\Software Studio\strange\target\test-classes
[INFO] /D:/Villanova/Spring_2022/Software Studio/strange/src/test/java/org/redfx/strange/test/BaseGateTests.java: D:\Villanova\Spring_2022\Software Studio\strange\src\test\java\org\redfx\strange\test\BaseGateTests.java uses or overrides a deprecated API.
[INFO] /D:/Villanova/Spring_2022/Software Studio/strange/src/test/java/org/redfx/strange/test/BaseGateTests.java: Recompile with -Xlint:deprecation for details.
[INFO] 
[INFO] --- maven-surefire-plugin:3.0.0-M5:test (default-test) @ strange ---
[INFO] 
[INFO] -------------------------------------------------------
[INFO]  T E S T S
[INFO] -------------------------------------------------------
[INFO] Running org.redfx.strange.test.AddIntegerModulusTests
[INFO] Tests run: 5, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.35 s - in org.redfx.strange.test.AddIntegerModulusTests
[INFO] Running org.redfx.strange.test.Arithmetic2Tests
[INFO] Tests run: 14, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.482 s - in org.redfx.strange.test.Arithmetic2Tests
[INFO] Running org.redfx.strange.test.Arithmetic4Tests
[INFO] Tests run: 12, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.041 s - in org.redfx.strange.test.Arithmetic4Tests
[INFO] Running org.redfx.strange.test.ArithmeticTests
[INFO] Tests run: 53, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.814 s - in org.redfx.strange.test.ArithmeticTests
[INFO] Running org.redfx.strange.test.BellStateTest
[INFO] Tests run: 4, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.014 s - in org.redfx.strange.test.BellStateTest
[INFO] Running org.redfx.strange.test.BlockTests
[INFO] Tests run: 20, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.131 s - in org.redfx.strange.test.BlockTests
[INFO] Running org.redfx.strange.test.ClassicTests
 n = 3, steps = 2.221441469079183
winner = 5 with prob 0.9453117847442627
 n = 3, steps = 2.221441469079183
 n = 3, steps = 2.221441469079183
 n = 3, steps = 2.221441469079183
 n = 3, steps = 2.221441469079183
 n = 3, steps = 2.221441469079183
 n = 3, steps = 2.221441469079183
 n = 3, steps = 2.221441469079183
 n = 3, steps = 2.221441469079183
 n = 3, steps = 2.221441469079183
winner = 7 with prob 0.9453117847442627
winner = 5 with prob 0.9453117847442627
winner = 4 with prob 0.9453117847442627
winner = 5 with prob 0.9453117847442627
winner = 5 with prob 0.9453117847442627
winner = 2 with prob 0.9453117847442627
winner = 4 with prob 0.9453117847442627
winner = 0 with prob 0.9453117847442627
winner = 3 with prob 0.9453117847442627
[INFO] Tests run: 8, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.042 s - in org.redfx.strange.test.ClassicTests
[INFO] Running org.redfx.strange.test.ComplexTest
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.021 s - in org.redfx.strange.test.ComplexTest
[INFO] Running org.redfx.strange.test.ControlledBlockTests
[INFO] Tests run: 9, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.023 s - in org.redfx.strange.test.ControlledBlockTests
[INFO] Running org.redfx.strange.test.ExpMulTests
P = 0
[INFO] Tests run: 9, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 3.931 s - in org.redfx.strange.test.ExpMulTests
[INFO] Running org.redfx.strange.test.FourierTest
[INFO] Tests run: 15, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.019 s - in org.redfx.strange.test.FourierTest
[INFO] Running org.redfx.strange.test.InitialStateTests
[INFO] Tests run: 8, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.019 s - in org.redfx.strange.test.InitialStateTests
[INFO] Running org.redfx.strange.test.InverseTests
[INFO] Tests run: 17, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.039 s - in org.redfx.strange.test.InverseTests
[INFO] Running org.redfx.strange.test.MulModulusTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.026 s - in org.redfx.strange.test.MulModulusTests
[INFO] Running org.redfx.strange.test.OracleTests
[INFO] Tests run: 4, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.012 s - in org.redfx.strange.test.OracleTests
[INFO] Running org.redfx.strange.test.OverflowTests
[INFO] Tests run: 4, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.024 s - in org.redfx.strange.test.OverflowTests
[INFO] Running org.redfx.strange.test.RotationTests
[INFO] Tests run: 3, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.039 s - in org.redfx.strange.test.RotationTests
[INFO] Running org.redfx.strange.test.SingleQubitGateTests
[INFO] Tests run: 13, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.038 s - in org.redfx.strange.test.SingleQubitGateTests
[INFO] Running org.redfx.strange.test.SingleTest
q[0] = 1
q[1] = 0
q[2] = 0
q[3] = 0
q[4] = 0
q[5] = 0
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.013 s - in org.redfx.strange.test.SingleTest
[INFO] Running org.redfx.strange.test.SyntaxTests
[INFO] Tests run: 3, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s - in org.redfx.strange.test.SyntaxTests
[INFO] Running org.redfx.strange.test.ThreeQubitGateTests
[INFO] Tests run: 12, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.015 s - in org.redfx.strange.test.ThreeQubitGateTests
[INFO] Running org.redfx.strange.test.TwoQubitGateTests
[INFO] Tests run: 21, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.049 s - in org.redfx.strange.test.TwoQubitGateTests
[INFO] 
[INFO] Results:
[INFO] 
[INFO] Tests run: 239, Failures: 0, Errors: 0, Skipped: 0
[INFO] 
[INFO] 
[INFO] --- maven-jar-plugin:2.2:jar (default-jar) @ strange ---
[INFO] Building jar: D:\Villanova\Spring_2022\Software Studio\strange\target\strange-0.1.2-SNAPSHOT.jar
[INFO] 
[INFO] --- maven-jar-plugin:2.2:test-jar (default) @ strange ---
[INFO] Building jar: D:\Villanova\Spring_2022\Software Studio\strange\target\strange-0.1.2-SNAPSHOT-tests.jar
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
[INFO] Total time:  19.881 s
[INFO] Finished at: 2022-03-22T15:02:22-04:00
[INFO] ------------------------------------------------------------------------

[[https://github.com/CSC8545-Spring2022-Org/maven-lab-csc8545-s22-Sadgunsai23/wiki/package.jpg|alt=package]]

Verify:
[INFO] Scanning for projects...
[INFO] Inspecting build with total of 1 modules...
[INFO] Installing Nexus Staging features:
[INFO]   ... total of 1 executions of maven-deploy-plugin replaced with nexus-staging-maven-plugin
[INFO] 
[INFO] -------------------------< org.redfx:strange >--------------------------
[INFO] Building Strange 0.1.2-SNAPSHOT
[INFO] --------------------------------[ jar ]---------------------------------
[INFO] 
[INFO] --- maven-resources-plugin:2.6:resources (default-resources) @ strange ---
[INFO] Using 'UTF-8' encoding to copy filtered resources.
[INFO] skip non existing resourceDirectory D:\Villanova\Spring_2022\Software Studio\strange\src\main\resources
[INFO] 
[INFO] --- maven-compiler-plugin:3.7.0:compile (default-compile) @ strange ---
[INFO] Nothing to compile - all classes are up to date
[INFO] 
[INFO] --- maven-resources-plugin:2.6:testResources (default-testResources) @ strange ---
[INFO] Using 'UTF-8' encoding to copy filtered resources.
[INFO] skip non existing resourceDirectory D:\Villanova\Spring_2022\Software Studio\strange\src\test\resources
[INFO] 
[INFO] --- maven-compiler-plugin:3.7.0:testCompile (default-testCompile) @ strange ---
[INFO] Nothing to compile - all classes are up to date
[INFO] 
[INFO] --- maven-surefire-plugin:3.0.0-M5:test (default-test) @ strange ---
[INFO] 
[INFO] -------------------------------------------------------
[INFO]  T E S T S
[INFO] -------------------------------------------------------
[INFO] Running org.redfx.strange.test.AddIntegerModulusTests
[INFO] Tests run: 5, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.311 s - in org.redfx.strange.test.AddIntegerModulusTests
[INFO] Running org.redfx.strange.test.Arithmetic2Tests
[INFO] Tests run: 14, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.521 s - in org.redfx.strange.test.Arithmetic2Tests
[INFO] Running org.redfx.strange.test.Arithmetic4Tests
[INFO] Tests run: 12, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.066 s - in org.redfx.strange.test.Arithmetic4Tests
[INFO] Running org.redfx.strange.test.ArithmeticTests
[INFO] Tests run: 53, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.418 s - in org.redfx.strange.test.ArithmeticTests
[INFO] Running org.redfx.strange.test.BellStateTest
[INFO] Tests run: 4, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.013 s - in org.redfx.strange.test.BellStateTest
[INFO] Running org.redfx.strange.test.BlockTests
[INFO] Tests run: 20, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.148 s - in org.redfx.strange.test.BlockTests
[INFO] Running org.redfx.strange.test.ClassicTests
 n = 3, steps = 2.221441469079183
winner = 0 with prob 0.9453117847442627
winner = n = 3, steps = 2.221441469079183
 n = 3, steps = 2.221441469079183
 n = 3, steps = 2.221441469079183
 n = 3, steps = 2.221441469079183
 n = 3, steps = 2.221441469079183
 n = 3, steps = 2.221441469079183
 5 with prob 0.9453117847442627
winner = 6 with prob 0.9453117847442627
winner = 1 with prob 0.9453117847442627
winner = 3 with prob 0.9453117847442627
winner = 7 with prob 0.9453117847442627
winner = 0 with prob 0.9453117847442627
winner = 1 with prob 0.9453117847442627
 n = 3, steps = 2.221441469079183
 n = 3, steps = 2.22144146winner = 7 with prob 0.9453117847442627
winner = 4 with prob 0.9453117847442627
9079183
 n = 3, steps = 2.221441469079183
[INFO] Tests run: 8, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.061 s - in org.redfx.strange.test.ClassicTests
[INFO] Running org.redfx.strange.test.ComplexTest
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.02 s - in org.redfx.strange.test.ComplexTest
[INFO] Running org.redfx.strange.test.ControlledBlockTests
[INFO] Tests run: 9, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.023 s - in org.redfx.strange.test.ControlledBlockTests
[INFO] Running org.redfx.strange.test.ExpMulTests
P = 4
[INFO] Tests run: 9, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 5.959 s - in org.redfx.strange.test.ExpMulTests
[INFO] Running org.redfx.strange.test.FourierTest
[INFO] Tests run: 15, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.037 s - in org.redfx.strange.test.FourierTest
[INFO] Running org.redfx.strange.test.InitialStateTests
[INFO] Tests run: 8, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.078 s - in org.redfx.strange.test.InitialStateTests
[INFO] Running org.redfx.strange.test.InverseTests
[INFO] Tests run: 17, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.067 s - in org.redfx.strange.test.InverseTests
[INFO] Running org.redfx.strange.test.MulModulusTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.051 s - in org.redfx.strange.test.MulModulusTests
[INFO] Running org.redfx.strange.test.OracleTests
[INFO] Tests run: 4, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.011 s - in org.redfx.strange.test.OracleTests
[INFO] Running org.redfx.strange.test.OverflowTests
[INFO] Tests run: 4, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.053 s - in org.redfx.strange.test.OverflowTests
[INFO] Running org.redfx.strange.test.RotationTests
[INFO] Tests run: 3, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.137 s - in org.redfx.strange.test.RotationTests
[INFO] Running org.redfx.strange.test.SingleQubitGateTests
[INFO] Tests run: 13, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.065 s - in org.redfx.strange.test.SingleQubitGateTests
[INFO] Running org.redfx.strange.test.SingleTest
q[0] = 1
q[1] = 0
q[2] = 0
q[3] = 0
q[4] = 0
q[5] = 0
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.016 s - in org.redfx.strange.test.SingleTest
[INFO] Running org.redfx.strange.test.SyntaxTests
[INFO] Tests run: 3, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.015 s - in org.redfx.strange.test.SyntaxTests
[INFO] Running org.redfx.strange.test.ThreeQubitGateTests
[INFO] Tests run: 12, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.028 s - in org.redfx.strange.test.ThreeQubitGateTests
[INFO] Running org.redfx.strange.test.TwoQubitGateTests
[INFO] Tests run: 21, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.079 s - in org.redfx.strange.test.TwoQubitGateTests
[INFO] 
[INFO] Results:
[INFO] 
[INFO] Tests run: 239, Failures: 0, Errors: 0, Skipped: 0
[INFO] 
[INFO] 
[INFO] --- maven-jar-plugin:2.2:jar (default-jar) @ strange ---
[INFO] 
[INFO] --- maven-jar-plugin:2.2:test-jar (default) @ strange ---
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
[INFO] Total time:  16.469 s
[INFO] Finished at: 2022-03-22T15:04:00-04:00
[INFO] ------------------------------------------------------------------------
[[https://github.com/CSC8545-Spring2022-Org/maven-lab-csc8545-s22-Sadgunsai23/wiki/verify.jpg|alt=verify]]

Install:
[INFO] Scanning for projects...
[INFO] Inspecting build with total of 1 modules...
[INFO] Installing Nexus Staging features:
[INFO]   ... total of 1 executions of maven-deploy-plugin replaced with nexus-staging-maven-plugin
[INFO] 
[INFO] -------------------------< org.redfx:strange >--------------------------
[INFO] Building Strange 0.1.2-SNAPSHOT
[INFO] --------------------------------[ jar ]---------------------------------
[INFO] 
[INFO] --- maven-resources-plugin:2.6:resources (default-resources) @ strange ---
[INFO] Using 'UTF-8' encoding to copy filtered resources.
[INFO] skip non existing resourceDirectory D:\Villanova\Spring_2022\Software Studio\strange\src\main\resources
[INFO] 
[INFO] --- maven-compiler-plugin:3.7.0:compile (default-compile) @ strange ---
[INFO] Nothing to compile - all classes are up to date
[INFO] 
[INFO] --- maven-resources-plugin:2.6:testResources (default-testResources) @ strange ---
[INFO] Using 'UTF-8' encoding to copy filtered resources.
[INFO] skip non existing resourceDirectory D:\Villanova\Spring_2022\Software Studio\strange\src\test\resources
[INFO] 
[INFO] --- maven-compiler-plugin:3.7.0:testCompile (default-testCompile) @ strange ---
[INFO] Nothing to compile - all classes are up to date
[INFO] 
[INFO] --- maven-surefire-plugin:3.0.0-M5:test (default-test) @ strange ---
[INFO] 
[INFO] -------------------------------------------------------
[INFO]  T E S T S
[INFO] -------------------------------------------------------
[INFO] Running org.redfx.strange.test.AddIntegerModulusTests
[INFO] Tests run: 5, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.255 s - in org.redfx.strange.test.AddIntegerModulusTests
[INFO] Running org.redfx.strange.test.Arithmetic2Tests
[INFO] Tests run: 14, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.543 s - in org.redfx.strange.test.Arithmetic2Tests
[INFO] Running org.redfx.strange.test.Arithmetic4Tests
[INFO] Tests run: 12, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.071 s - in org.redfx.strange.test.Arithmetic4Tests
[INFO] Running org.redfx.strange.test.ArithmeticTests
[INFO] Tests run: 53, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.36 s - in org.redfx.strange.test.ArithmeticTests
[INFO] Running org.redfx.strange.test.BellStateTest
[INFO] Tests run: 4, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.009 s - in org.redfx.strange.test.BellStateTest
[INFO] Running org.redfx.strange.test.BlockTests
[INFO] Tests run: 20, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.12 s - in org.redfx.strange.test.BlockTests
[INFO] Running org.redfx.strange.test.ClassicTests
 n = 3, steps = 2.221441469079183
winner = 2 with prob 0.9453117847442627
 n = 3, steps = 2.221441469079183
 n = 3, steps = 2.221441469079183
 n = 3, steps = 2.221441469079183
winner = 1 with prob 0.9453117847442627
winner = 0 with prob 0.9453117847442627
winner = 4 with prob 0.9453117847442627
 n = 3, steps = 2.221441469079183
winner = 5 with prob 0.9453117847442627
 n = 3, steps = 2.221441469079183
winner = 4 with prob 0.9453117847442627
 n = 3, steps = 2.221441469079183
winner = 0 with prob 0.9453117847442627
 n = 3, steps = 2.221441469079183
winner = 5 with prob 0.9453117847442627
winner = 1 with prob 0.9453117847442627
 n = 3, steps = 2.221441469079183
 n = 3, steps = 2.221441469079183
winner = 7 with prob 0.9453117847442627
[INFO] Tests run: 8, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.039 s - in org.redfx.strange.test.ClassicTests
[INFO] Running org.redfx.strange.test.ComplexTest
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.016 s - in org.redfx.strange.test.ComplexTest
[INFO] Running org.redfx.strange.test.ControlledBlockTests
[INFO] Tests run: 9, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.02 s - in org.redfx.strange.test.ControlledBlockTests
[INFO] Running org.redfx.strange.test.ExpMulTests
P = 12
[INFO] Tests run: 9, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 4.708 s - in org.redfx.strange.test.ExpMulTests
[INFO] Running org.redfx.strange.test.FourierTest
[INFO] Tests run: 15, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.022 s - in org.redfx.strange.test.FourierTest
[INFO] Running org.redfx.strange.test.InitialStateTests
[INFO] Tests run: 8, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.037 s - in org.redfx.strange.test.InitialStateTests
[INFO] Running org.redfx.strange.test.InverseTests
[INFO] Tests run: 17, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.036 s - in org.redfx.strange.test.InverseTests
[INFO] Running org.redfx.strange.test.MulModulusTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.034 s - in org.redfx.strange.test.MulModulusTests
[INFO] Running org.redfx.strange.test.OracleTests
[INFO] Tests run: 4, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.009 s - in org.redfx.strange.test.OracleTests
[INFO] Running org.redfx.strange.test.OverflowTests
[INFO] Tests run: 4, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.025 s - in org.redfx.strange.test.OverflowTests
[INFO] Running org.redfx.strange.test.RotationTests
[INFO] Tests run: 3, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.092 s - in org.redfx.strange.test.RotationTests
[INFO] Running org.redfx.strange.test.SingleQubitGateTests
[INFO] Tests run: 13, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.023 s - in org.redfx.strange.test.SingleQubitGateTests
[INFO] Running org.redfx.strange.test.SingleTest
q[0] = 1
q[1] = 0
q[2] = 0
q[3] = 0
q[4] = 0
q[5] = 0
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.014 s - in org.redfx.strange.test.SingleTest
[INFO] Running org.redfx.strange.test.SyntaxTests
[INFO] Tests run: 3, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.009 s - in org.redfx.strange.test.SyntaxTests
[INFO] Running org.redfx.strange.test.ThreeQubitGateTests
[INFO] Tests run: 12, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.017 s - in org.redfx.strange.test.ThreeQubitGateTests
[INFO] Running org.redfx.strange.test.TwoQubitGateTests
[INFO] Tests run: 21, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.041 s - in org.redfx.strange.test.TwoQubitGateTests
[INFO] 
[INFO] Results:
[INFO] 
[INFO] Tests run: 239, Failures: 0, Errors: 0, Skipped: 0
[INFO] 
[INFO] 
[INFO] --- maven-jar-plugin:2.2:jar (default-jar) @ strange ---
[INFO] 
[INFO] --- maven-jar-plugin:2.2:test-jar (default) @ strange ---
[INFO] 
[INFO] --- maven-install-plugin:2.4:install (default-install) @ strange ---
[INFO] Installing D:\Villanova\Spring_2022\Software Studio\strange\target\strange-0.1.2-SNAPSHOT.jar to C:\Users\sadgu\.m2\repository\org\redfx\strange\0.1.2-SNAPSHOT\strange-0.1.2-SNAPSHOT.jar
[INFO] Installing D:\Villanova\Spring_2022\Software Studio\strange\pom.xml to C:\Users\sadgu\.m2\repository\org\redfx\strange\0.1.2-SNAPSHOT\strange-0.1.2-SNAPSHOT.pom
[INFO] Installing D:\Villanova\Spring_2022\Software Studio\strange\target\strange-0.1.2-SNAPSHOT-tests.jar to C:\Users\sadgu\.m2\repository\org\redfx\strange\0.1.2-SNAPSHOT\strange-0.1.2-SNAPSHOT-tests.jar
[INFO] 
[INFO] --- maven-enforcer-plugin:3.0.0-M3:enforce (enforce-no-snapshots) @ strange ---
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
[INFO] Total time:  14.238 s
[INFO] Finished at: 2022-03-22T15:05:06-04:00
[INFO] ------------------------------------------------------------------------

[[https://github.com/CSC8545-Spring2022-Org/maven-lab-csc8545-s22-Sadgunsai23/wiki/install.jpg|alt=install]]
