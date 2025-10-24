* Fill out and finish documentation
* Fill out examples
* Refine template design/implementation and implement more templates
* Determine if a `Results` class for accessing available physical quantities in Frescox output is a good idea.  If so, design and implement.
  * This class should not do any explicit loading, but rather just call internal functions that each load a single physical quantity
  * Should individual functions be in public or private package interface?  If public, then we would need to test those individually and test acquisition of the same physical quantity through `Results`.  If private, then is it acceptable to only write tests for `Results`?