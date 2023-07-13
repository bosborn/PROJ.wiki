**Future updates and releases from this fork have been moved to [ngageoint/PROJ](https://github.com/ngageoint/PROJ)**

**See the [ngageoint/PROJ wiki](https://github.com/ngageoint/PROJ/wiki)**

<h2>PROJ</h2>

* [Download](https://proj.org/en/9.2/download.html#current-release) and build the PROJ release
* [Compile](https://proj.org/en/9.2/install.html#compilation-and-installation-from-source-code) PROJ (install not required)
* Grab the following generated files from the build for setting up the CocoaPods release branch
  * `data/proj.db`
  * `src/proj_config.h`

<h2>Setup</h2>

* Sync the fork with [OSGeo/PROJ](https://github.com/OSGeo/PROJ)
* Go to the desired [release](https://github.com/OSGeo/PROJ/releases) tag
* Create a new branch on the fork from the release tag commit
  * `git branch branch_name <commit-hash>`
  * `git push origin branch_name`
* Update the branch with additional [files and changes](#files-and-changes)
* Test using `lint` locally (starting with PROJ-include)
* Create a [release](https://github.com/bosborn/PROJ/releases) to match the PROJ release (x.x.x or x.x.x.x for patch releases)
* Test using `lint spec`
* Deploy to trunk

<h3>Files and Changes</h3>

[Changes For CocoaPods](https://github.com/bosborn/PROJ/compare/9.2.1...9.2.1.3)

* [src/proj_config.h](https://github.com/bosborn/PROJ/blob/9.2.1.3/src/proj_config.h) - [PROJ](#proj) generated file
* [proj.db](https://github.com/bosborn/PROJ/blob/9.2.1.3/proj.db) - [PROJ](#proj) generated database
* [PROJ-include.podspec](https://github.com/bosborn/PROJ/blob/9.2.1.3/PROJ-include.podspec) - Custom Podspec to release the PROJ-include Pod
  * update version
* [PROJ.podspec](https://github.com/bosborn/PROJ/blob/9.2.1.3/PROJ.podspec) - Custom Podspec to release the PROJ Pod
  * update version and PROJ-include dependency version

<h2>Build & Deploy</h2>

<h3>PROJ-include</h3>

lint locally:

`pod lib lint PROJ-include.podspec`

lint release:

`pod spec lint PROJ-include.podspec`

deploy to trunk:

`pod trunk push PROJ-include.podspec`

<h3>PROJ</h3>

lint locally:

`pod lib lint PROJ.podspec --use-libraries --allow-warnings`

lint release:

`pod spec lint PROJ.podspec --use-libraries --allow-warnings`

deploy to trunk:

`pod trunk push PROJ.podspec --use-libraries --allow-warnings`

<h2>Usage</h2>

<h3>Pull from CocoaPods</h3>

`pod 'PROJ', '~> 9.2.1.3'`

<h3>Xcode Setup</h3>

Add `libc++.tbd` and `libsqlite3.tbd` to project target `Frameworks and Libraries`

![image](https://github.com/bosborn/PROJ/assets/11667761/c1bd19ca-15fb-4f9a-8dac-bc94f1d99cbd)

<h3>Import</h3>

`#import "proj.h"`

<h3>Database</h3>

[Copy Database](https://github.com/ngageoint/projections-ios/blob/2ebc88ec9f600cb77d2c44323f060494014863e5/proj-ios/PROJIOUtils.m#L42) from Pod to Current Directory

<h3>Example</h3>

[projections-ios](https://github.com/ngageoint/projections-ios/tree/PROJ) library


