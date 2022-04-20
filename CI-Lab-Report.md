* List the features we see
> * Dashboard
> * Project Status Metadata includes Status, Project Name, Build Duration, Issues, Last successful build, Last failed build and its references.
> * Build Queue
> * Build Executers
> * Menu items
> * Build Agent status, etc.

***

* How are builds identified?
> Builds are identified by the build status column from Project Status metadata. They can also be identified from build queue / builds sections. Build status identifier changes accordingly to the status of the build.
***

* When did the build last break?
> The last failed build for kafka-2.6-jdk8 is 26 days ago. Build #149.
***

* Why did it break?
> Build failed due to the following reason:
> * org.scalatest.exceptions.TestFailedException: Timed out before consuming expected 2700 records. The number consumed was 2040.
***

* Why do you think some builds are run less frequently?
> Some builds run periodically as set as corn expression, some run when ever it detects changes in source code, some builds run only when resources are available and stay in queue until then. 