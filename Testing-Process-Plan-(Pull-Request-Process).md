# What is this for?
Each new feature or bug fix should be tested thoroughly to make sure nothing broken gets pushed into the main branch.

# All Changes
* Changes have been tested. 
  * _Just general testing on any hardware is fine._

* Changes generate no new warnings/errors.
  * _When testing, nothing breaks, and no warning logs come up during test builds._

* Changes follow the correct naming conventions & rules.
  * _Ensure all new added files are named appropriately._

* Changes don't add unnecessary files.
  * _Ensure all new added files are needed. If not used please don't add._

# Code Changes
* Code follows the style guidelines of the project.
  * _Style guidelines stated within the README.md_

* Code has been documented correctly using XML documentation.
  * _Use `///` when documenting c code this is called [xml documentation](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/xmldoc/) so documentation can be generated for code._

* Code has no leftover debug logs or unnecessary comments.
  * _Delete any test stuff to keep the codebase clean._

* Code has been formatted.
  * _In Visual Studio, use `ctrl + K` and `ctrl + D` to format the document, or alternatively, go to `Edit -> Advanced -> Format Document`_

# Quality Assurance
* My pull request has been reviewed by myself or another developer.
  * _As I'm the only one working on this project for now, a self-review is the best thing I can do. If I can get external reviewers too, that is a bonus._

* Builds generate no new warnings/errors.
  * _When creating a `.nds` build of the game, make sure there are no new warnings or errors which generate with the build._

* Changes have been tested on hardware.
  * _When the `.nds` build has been created, test on actual hardware if the feature change is large. Otherwise emulation should be fine._
