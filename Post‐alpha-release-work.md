* Determine how to split code between infrastructure (running Frescox) and using it for Bayesian analysis in general and with tools such as surmise
  * Should Bayesian analysis just be examples in Jupyter book or official "BAND tool uses" in bandframework repo?
  * Finalize name of this package based on decisions made here.
* Decide how to distribute packages on PyPI and make sure that it is in accord with Frescox licensing (Issue #23)
* Fill out and finish documentation
* Refine template design/implementation through implementing a full set of templates
* Fill out examples in Jupyter book
* Add all functions needed to load all physical quantities of interest that we want to support based on the final set of templates
* Determine if a `Results` class for accessing available physical quantities in Frescox output is a good idea.  If so, design and implement.
  * This class should not do any explicit loading, but rather just call internal functions that each load a single physical quantity
  * Should individual functions be in public or private package interface?  If public, then we would need to test those individually and test acquisition of the same physical quantity through `Results`.  If private, then is it acceptable to only write tests for `Results`?