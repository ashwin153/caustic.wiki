# Setup
```bash
#!/bin/bash
# Setup GPG
cd ~/Downloads
curl -O ftp://ftp.gnupg.org/gcrypt/gnupg/gnupg-1.4.20.tar.gz
tar -xzf gnupg-1.4.20.tar.gz
cd gnupg-1.4.20
./configure
make
make check
sudo make install
gpg --gen-key
```
```bash
#!/bin/bash
echo -n "GPG Key ID: "
read KEY_ID
echo -n "GPG Key Password: "
read -s KEY_PASSWORD
echo -n "Sonatype Nexus Username: "
read SONATYPE_USERNAME
echo -n "Sonatype Nexus Password: "
read -s SONATYPE_PASSWORD

# Setup Pants PGP Configuration
mkdir -p ~/.config/pants/release/jvm
cat >> ~/.config/pants/release/jvm/pgp.properties << EOL
pgp.secring=~/.gnupg/secring.gpg
pgp.keyid=$KEY_ID
pgp.password=$KEY_PASSWORD
EOL
chmod 600 ~/.config/pants/release/jvm/pgp.properties

# Setup Sonatype Nexus
gpg --keyserver hkp://pgp.mit.edu --send-keys $KEY_ID
cat >> ~/.netrc << EOL
machine oss.sonatype.org
  login $SONATYPE_USERNAME
  password $SONATYPE_PASSWORD
EOL
```

# Publish
- Artifact publishing is currently incompatible with GPG 2.1.
- Publish Build Artifacts: ```./pants publish.jar --publish-jar-no-dryrun ::```
  - Pants automatically increments the patch version each release. To change the major or minor versions use ```--publish-jar-override=$GROUP_ID#$ARTIFACT_ID=$VERSION```
- [Promote to Maven Central][1]

[1]: http://www.pantsbuild.org/release_jvm.html#promoting-to-maven-central