This is a scratchpad for the moment

* Determine which commit in Frescox GitHub repository should be used and update `frescox.wrap`.  Ensure that Frescox commit used is documented in the official release information so that users can find it without digging through files.
* Review all Frescox changes since last official Frescox version used by Bfrescox and
  * check for any possible updates to build system that might be needed
  * check for any removed or additional features
* Confirm that all actions are working with new version and review build logs carefully
* Determine how to update the `bfrescox` and `bfrescoxpro` versions based on what has changed.
* Since we are using `setuptools-scm` to manage the package version, we have the possibility of including more files than intended in distributions.  Therefore, check contents of package and update `MANIFEST.in` to achieve minimal distributions.
* Ensure that LICENSE file is included in distributions