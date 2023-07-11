[Changes For CocoaPods](https://github.com/bosborn/PROJ/compare/9.2.1...9.2.1.3)

[proj_config.h](https://github.com/bosborn/PROJ/blob/9.2.1.3/src/proj_config.h) - PROJ generated file

[proj.db](https://github.com/bosborn/PROJ/blob/9.2.1.3/proj.db) - PROJ generated database

<h2>PROJ-include</h2>

[Podspec](https://github.com/bosborn/PROJ/blob/9.2.1.3/PROJ-include.podspec)

lint locally:

`pod lib lint PROJ-include.podspec`

lint release:

`pod spec lint PROJ-include.podspec`

deploy to trunk:

`pod trunk push PROJ-include.podspec`

<h2>PROJ</h2>

[Podspec](https://github.com/bosborn/PROJ/blob/9.2.1.3/PROJ.podspec)

lint locally:

`pod lib lint PROJ.podspec --use-libraries --allow-warnings`

lint release:

`pod spec lint PROJ.podspec --use-libraries --allow-warnings`

deploy to trunk:

`pod trunk push PROJ.podspec --use-libraries --allow-warnings`