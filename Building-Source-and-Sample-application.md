### To build the project:

./gradlew assembleDebug
./gradlew assembleRelease

- If you wanna publish to your own repo, lets say if you made some custom changes, set up the following Gradle properties in gradle.properties.
It can be found in one of two places:
1) vi ~/.gradle/gradle.properties, or
2) <project root>/gradle.properties

- sonatypeRepo (pointing to your Maven repo).
- sonatypeUsername (username to that repo)
- sonatypePassword (password to your repo)
- scmUrl (URL pointing to your Maven server. Example: 'scm:git@github.com:coomar2841/image-chooser-library.git')

chooserReleaseKeyAlias (the absolute path to the key store you wanna sign with). Example: /Users/donald/keystores/mykeystore.keystore.jks
chooserReleaseKeyPassword=<password>
chooserReleaseStoreFile=<store file>
chooserReleaseStorePassword=<store password>

To build and upload to your repo:
./gradlew uploadArchives