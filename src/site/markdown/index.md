About Content Package Maven Plugin
==================================

Upload and download content packages.

[![Maven Central](https://img.shields.io/maven-central/v/io.wcm.maven.plugins/wcmio-content-package-maven-plugin)](https://repo1.maven.org/maven2/io/wcm/maven/plugins/wcmio-content-package-maven-plugin)
[![Maven Downloads](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fdevops.wcm.io%2Fmaven-download-data%2Fartifact-download-data.json&query=%24%5B'io.wcm.maven.plugins%3Awcmio-content-package-maven-plugin'%5D.downloads&label=downloads)](https://repo1.maven.org/maven2/io/wcm/maven/plugins/wcmio-content-package-maven-plugin)


### Documentation

* [Usage][usage]
* [Plugin Documentation][plugindocs]
* [Changelog][changelog]


### Overview

Features:

* Uploading and installing content packages via CRX package manager or Sling Launchpad with [Composum console][composum]
* Downloading and extracting content packages via CRX package manager or Sling Launchpad with [Composum console][composum]

The wcm.io Content Package Maven plugin aims for compatibility in goal and property names and behavior with the old Adobe content-package plugin. Compared to that plugin the `install` supports more parameters, and is much more sophisticated and failure tolerant when uploading packages. It tries to catch all types of possible problems (e.g. AEM instance not available for some seconds) and retries the upload for a certain amount of time until it succeeds.


#### `install` goal

Additional features of the `install` goal compared to the Adobe plugin:

* `force` property - if set to false a package is not uploaded or installed if it was already
uploaded before.
* `recursive` property - if set to true nested packages get installed as well.
* `dependencyHandling` property - defines how package dependencies are handled on package installation (`IGNORE`, `BEST_EFFORT`, `REQUIRED`, `STRICT`). If not set, the package manager's default `REQUIRED` is used.
* `packageFiles` property - allows installing multiple package files referenced from local filesystem
or from maven repository at once.
* `bundleStatusURL` - allows to check for bundle activation status before installing a package to avoid failed package deployments if the previous packages contained OSGi bundles that need some time to get installed properly.

If you only want to manage your `content-package` Maven project to install the content stored in the build
artifact of the current project you can use the Adobe plugin.


#### `download` goal

The Adobe plugin has several limitations defining which package to download via the download goal. Basically
it works only if only one version of the package is installed, and when the path to this package is specified
directly and not via the artifact properties.

The `wcmio-content-package-maven-plugin` takes another strategy to download a package that was uploaded
before. It first starts an upload of the package (without installing it). If it already exists CRX responds
with the path to this package - this path is used to (re-)build the package and download it. Thus the latest
package filter options from the local POM are used as well. This strategy is targeted only on
`content-package` Maven projects.

Additional the `download` goal supports compared to the Adobe plugin:

* Unpacking the content package after download.
* Exclude files, nodes and properties from the unpacked content via pattern lists.

If you want to download arbitrary content packages you can skip upload the content package definition and rebuilding the content package. See [plugin documentation][plugindocs] for details.


### GitHub Repository

Sources: https://github.com/wcm-io/io.wcm.maven.plugins.wcmio-content-package-maven-plugin


[usage]: usage.html
[plugindocs]: plugin-info.html
[changelog]: changes.html
[jackrabbit-filevault-package-maven-plugin]: http://jackrabbit.apache.org/filevault-package-maven-plugin/
[package-migration-guide]: https://wcm-io.atlassian.net/wiki/x/GYB1BQ
[composum]: https://github.com/ist-dresden/composum
