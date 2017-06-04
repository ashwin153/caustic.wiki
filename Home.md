Schema is a DSL for expressing and optimistically executing database transactions. Schema is written in Scala using Twitter's [pants build system][1].

- [User Guide][2]: How to use
- [Implementation][3]: How it works
- [Benchmarks][4]: How it performs
- [Appendix][5]: All library features

# Build
Artifacts are published to the [Sonatype OSS Repository Hosting Service][6] and synced to [Maven Central][7].

## Pants
```python
jar_library(name='schema', jars=[
    jar(org='com.madavan', name='schema-runtime_2.12', rev='1.0.3'),
    jar(org='com.madavan', name='schema-postgresql_2.12', rev='1.0.3'),
    jar(org='com.madavan', name='schema-mysql_2.12', rev='1.0.3'),
])
```

## SBT
```scala
scalaVersion := "2.12.1"

resolvers ++= Seq(
  Resolver.sonatypeRepo("releases"),
  Resolver.sonatypeRepo("snapshots")
)

libraryDependencies ++= Seq(
  "com.madavan" %% "schema-runtime" % "1.0.3",
  "com.madavan" %% "schema-mysql" % "1.0.3",
  "com.madavan" %% "schema-postgresql" % "1.0.3"
)
```

## Maven
```xml
<dependency>
  <groupId>com.madavan</groupId>
  <artifactId>schema-runtime_2.12</artifactId>
  <version>1.0.3</version>
</dependency>

<dependency>
  <groupId>com.madavan</groupId>
  <artifactId>schema-mysql_2.12</artifactId>
  <version>1.0.3</version>
</dependency>

<dependency>
  <groupId>com.madavan</groupId>
  <artifactId>schema-postgresql_2.12</artifactId>
  <version>1.0.3</version>
</dependency>
```

# Release
- [Setup GPG][8]
  - Pants configuration isn't compatible with GPG 2.1.
  - Be sure to run ```gpg --keyserver hkp://pgp.mit.edu --send-keys <KEY_ID>```.
- [Setup PGP Pants Config][9]
- Publish Build Artifacts: ```./pants publish.jar --publish-jar-no-dryrun ::```
  - Pants automatically increments the patch version each release. To change the major or minor versions use ```--publish-jar-override=<GROUP_ID>#<ARTIFACT_ID>=<VERSION>```
- [Promote to Maven Central][10]

[1]:  http://www.pantsbuild.org/
[2]:  https://github.com/ashwin153/schema/wiki/User-Guide
[3]:  https://github.com/ashwin153/schema/wiki/Implementation
[4]:  https://github.com/ashwin153/schema/wiki/Benchmarks
[5]:  https://github.com/ashwin153/schema/wiki/Appendix
[6]:  https://oss.sonatype.org/index.html#nexus-search;quick~com.madavan
[7]:  https://search.maven.org/#search%7Cga%7C1%7Cg%3A%22com.madavan%22
[8]:  http://macgpg.sourceforge.net/docs/howto-build-gpg-osx.txt.asc
[9]:  http://www.pantsbuild.org/release_jvm.html#pgp-credentials
[10]: http://www.pantsbuild.org/release_jvm.html#promoting-to-maven-central