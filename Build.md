Beaker is built using [Pants][1], Twitter's open-source, cross-language build system. Pants will 
automatically initialize itself the first time that it is used. Refer to the [Pants Tutorial][2] for 
information about bootstrapping and using the build system. Build artifacts are published to 
[Sonatype Nexus][3] and are synced to [Maven Central][4].

# Pants
```
./pants compile beaker-client/src/main/scala
./pants run beaker-server/src/main/scala:bin
```

# Docker
1. Install Docker and VirtualBox.

```bash
os="$(uname -s)"
case "${os}" in
    Linux*  ) sudo apt-get update
              sudo apt-get install virtualbox
              curl -L https://github.com/docker/machine/releases/download/v0.14.0/docker-machine-`uname -s`-`uname -m` >/tmp/docker-machine && \
              sudo install /tmp/docker-machine /usr/local/bin/docker-machine
              ;;
    Darwin* ) brew install caskroom/cask/brew-cask
              brew cask install virtualbox
              brew install docker docker-machine
              ;;
    *       ) echo "\e[31mUnsupported operating system ${os}.\e[39m"
              exit 1
              ;;
esac
```

2. Construct a Docker machine with a [bridged network adapter][5]. 

```bash
docker-machine create --driver virtualbox default
docker-machine stop
VBoxManage modifyvm “default” –nic3 bridged –bridgeadapter3 en0
```

3. Start the Docker machine.

```bash
docker-machine start
eval $(docker-machine env)
```

[1]: https://www.pantsbuild.org/
[2]: https://www.pantsbuild.org/first_tutorial.html
[3]: https://oss.sonatype.org/index.html#nexus-search;quick%7Ecom.madavan
[4]: https://mvnrepository.com/artifact/com.madavan
[5]: https://github.com/docker/machine/issues/1491#issuecomment-166996422