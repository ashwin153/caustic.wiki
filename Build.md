Caustic is built using [Pants][1], Twitter's open-source, cross-language build system. Pants will 
automatically initialize itself the first time that it is used. Refer to the [Pants Tutorial][2] for 
information about bootstrapping and using the build system. Build artifacts are published to 
[Sonatype Nexus][3] and are synced to [Maven Central][4].

# Pants
- Build and run a standalone server.

```
./pants run caustic-service/src/main/scala:standalone
./pants run caustic-service/src/main/scala:standalone /path/to/application.conf
```

- Build and run a discoverable server.

```
./pants run caustic-service/src/main/scala:discoverable
./pants run caustic-service/src/main/scala:discoverable /path/to/application.conf
```

- Open a client in a REPL.

```
./pants repl caustic-service/src/main/scala:client
```

# Docker
1. Install Docker and VirtualBox.

```
brew cask install virtualbox
brew install docker docker-machine
```

2. Construct a Docker machine.

```
docker-machine create --driver virtualbox default
```

3. Add a [bridged network adapter][5] to the virtual machine. 

```
docker-machine stop
VBoxManage modifyvm “default” –nic3 bridged –bridgeadapter3 en0
docker-machine ip
```

4. Start the Docker machine, and run a standalone Caustic server.

```
docker-machine start
eval $(docker-machine env)
docker run -d -p 9090:9090 ashwin153/caustic ./pants run caustic-service/src/main/scala:standalone
```

[1]: https://www.pantsbuild.org/
[2]: https://www.pantsbuild.org/first_tutorial.html
[3]: https://oss.sonatype.org/index.html#nexus-search;quick%7Ecom.madavan
[4]: https://mvnrepository.com/artifact/com.madavan
[5]: https://github.com/docker/machine/issues/1491#issuecomment-166996422
