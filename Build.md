Caustic is built using [Pants](https://www.pantsbuild.org/), Twitter's open-source, cross-language build system. Pants will automatically initialize itself the first time that it is used. Refer to the [Pants Tutorial](https://www.pantsbuild.org/first_tutorial.html) for information about bootstrapping and using the build system. Build artifacts are published to Sonatype Nexus and are synced to [Maven Central](https://mvnrepository.com/artifact/com.madavan).

# Pants
```
./pants goals
./pants compile ::
./pants test caustic-service/src/test/scala
./pants run caustic-runtime/src/main/scala:bin
```

# Docker
- Add a [bridged/host-only][1] adapter to get it to work.

```
brew install docker
brew install docker-machine
brew cask install virtualbox
docker-machine create --driver virtualbox default
VBoxManage modifyvm "default" --natpf1 "caustic,tcp,127.0.0.1,9090,,9090"
eval $(docker-machine env)
docker pull ashwin153/caustic
docker run -d -p 9090:9090 ashwin153/caustic ./pants run caustic-runtime/src/main/scala:bin
```

[1]: https://github.com/docker/machine/issues/1491#issuecomment-166996422
