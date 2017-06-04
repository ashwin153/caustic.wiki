Schema is a DSL for expressing and optimistically executing database transactions. Schema is written in Scala using Twitter's [pants build system][1].

- [User Guide][2]: How to use
- [Implementation][3]: How it works
- [Benchmarks][4]: How it performs
- [Appendix][5]: All library features

# Release
- **Before:** [Setup GPG][6]
  - Pants configuration isn't compatible with GPG 2.1, currently using 1.4.2 locally.
  - Run ```gpg --gen-key``` and use the default options.
  - Run ```gpg --keyserver hkp://pgp.mit.edu --send-keys <KEY_ID>```.
- **Before:** [Setup PGP Pants Config][7]
- Publish Build Artifacts: ```./pants publish.jar --publish-jar-no-dryrun ::```
  - Pants automatically increments the patch version each release. To change the major or minor versions use ```--publish-jar-override=<GROUP_ID>#<ARTIFACT_ID>=<VERSION>```
- [Promote to Maven Central][8]

[1]: http://www.pantsbuild.org/
[2]: https://github.com/ashwin153/schema/wiki/User-Guide
[3]: https://github.com/ashwin153/schema/wiki/Implementation
[4]: https://github.com/ashwin153/schema/wiki/Benchmarks
[5]: https://github.com/ashwin153/schema/wiki/Appendix
[6]: http://macgpg.sourceforge.net/docs/howto-build-gpg-osx.txt.asc
[7]: http://www.pantsbuild.org/release_jvm.html#pgp-credentials
[8]: http://www.pantsbuild.org/release_jvm.html#promoting-to-maven-central