Beaker is built using [Pants][1], Twitter's open-source, cross-language build system. Pants will 
automatically initialize itself the first time that it is used. Refer to the [Pants Tutorial][2] for 
information about bootstrapping and using the build system. Build artifacts are published to 
[Sonatype Nexus][3] and are synced to [Maven Central][4].

# Build
- Alternatively, run ```source <(curl -s https://git.io/vpCoO)```.

```bash
#!/bin/bash
####################################################################################################
#                                    Install Pants Dependencies                                    #
#              https://github.com/pantsbuild/pants/blob/master/README.md#requirements              #
####################################################################################################
sudo apt update && sudo apt -y install curl build-essential python python-dev openjdk-8-jdk git

####################################################################################################
#                                            Build Beaker                                          #
#                                https://github.com/ashwin153/beaker                               #
####################################################################################################
git clone https://github.com/ashwin153/beaker && cd beaker/ && ./pants compile ::
```

# Configure
- Refer to the [reference][5] configuration for Beaker configuration.
- We recommend the following ```log4j.properties``` configuration for debugging.

```ini
####################################################################################################
#                                            Debug Logging                                         #
#                                    /home/ubuntu/logs/beaker.log                                  #
####################################################################################################
log4j.logger.beaker.server=DEBUG, file
log4j.additivity.beaker.server=false
log4j.appender.file=org.apache.log4j.FileAppender
log4j.appender.file.File=/home/ubuntu/logs/beaker.log
log4j.appender.file.layout=org.apache.log4j.PatternLayout
log4j.appender.file.layout.ConversionPattern=%d{MM/dd/yyyy HH:mm:ss.SSS} %m%n
```

# Deploy 
```bash
####################################################################################################
#                                                Deploy                                            #
#                                            localhost:9090                                        #
####################################################################################################
./server \
  -c /path/to/application.conf \
  -o beaker.server.seed=localhost:9091 \
  -l /path/to/log4j.properties &

./client host:port
```

[1]: https://www.pantsbuild.org/
[2]: https://www.pantsbuild.org/first_tutorial.html
[3]: https://oss.sonatype.org/index.html#nexus-search;quick%7Ecom.madavan
[4]: https://mvnrepository.com/artifact/com.madavan
[5]: https://github.com/ashwin153/beaker/blob/master/beaker-server/src/main/resources/reference.conf