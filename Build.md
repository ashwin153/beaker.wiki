Beaker is built using [Pants][1], Twitter's open-source, cross-language build system. Pants will 
automatically initialize itself the first time that it is used. Refer to the [Pants Tutorial][2] for 
information about bootstrapping and using the build system. Build artifacts are published to 
[Sonatype Nexus][3] and are synced to [Maven Central][4].

```bash
#!/bin/bash
####################################################################################################
#                                    Install Pants Dependencies                                    #
#              https://github.com/pantsbuild/pants/blob/master/README.md#requirements              #
####################################################################################################
sudo apt update && sudo apt -y install curl build-essential python python-dev openjdk-8-jdk git bc

####################################################################################################
#                                            Build Beaker                                          #
#                                https://github.com/ashwin153/beaker                               #
####################################################################################################
git clone https://github.com/ashwin153/beaker && cd beaker/ && ./pants compile ::
```

[1]: https://www.pantsbuild.org/
[2]: https://www.pantsbuild.org/first_tutorial.html
[3]: https://oss.sonatype.org/index.html#nexus-search;quick%7Ecom.madavan
[4]: https://mvnrepository.com/artifact/com.madavan