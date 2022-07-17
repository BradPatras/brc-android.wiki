This library is hosted on Sonatype's Maven Central Repository.  I'm using a [gradle plugin](https://github.com/vanniktech/gradle-maven-publish-plugin) by [vanniktech](https://github.com/vanniktech) to automate the build/upload process.

1. Update library version in `build.gradle` and `gradle.properties`, and `README.md`
2. Run top level `publish` gradle task
3. Go to [sonatype staging area](https://s01.oss.sonatype.org/#stagingRepositories) and `close` the repo
4. Refresh the [sonatype staging area](https://s01.oss.sonatype.org/#stagingRepositories) and `release` the repo (it's possible that you'll need to wait a minute before the `release` option becomes available)

You can see the currently available versions on the [brc-android maven central page](https://search.maven.org/artifact/io.github.bradpatras/brc-android) (this page may take a few hours to reflect the newly published version)