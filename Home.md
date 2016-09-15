This is the in-depth tutorial for the discussion started here about creating a build farm using Jenkins with Docker containers as the build slaves. When we’re done, you should have a fully functional Jenkins environment that provisions build slaves dynamically, running on your local environment and ready for you to productionize.

## PRE-REQUIREMENTS
This means you have:

* A functional Jenkins environment, and familiarity with running it
* A functional Docker Toolbox installation
* A basic understanding of Docker and know how to build images 

During installation on Ubuntu Linux host,
we would explicitly export DOCKER_HOST to 2376 port.
```
export DOCKER_HOST=tcp://127.0.0.1:2376
```

## CREATING THE BUILDSLAVE DOCKER IMAGE
We’re going to have Jenkins use the traditional SSH slave approach to establish a link with a running container, so this Docker image we’re going to build needs to be running an SSH server as its primary process. We’ll also need a Java installation, a source control client, and whatever other tools we desire. We’ll also want this slave running as a non-root user for security purposes.

Let’s get our Dockerfile created:

Go to your project root directory
mkdir jenkins-slave && cd jenkins-slave
Use your preferred editor to make a new “Dockerfile”
Add the following text and save:


```
FROM ubuntu:14.04
MAINTAINER Ruslan Strazhnyk <strazhnyk@gmail.com>

RUN locale-gen en_US.UTF-8
RUN dpkg-reconfigure locales
ENV LANG en_US.UTF-8
ENV LANGUAGE en_US:en
ENV LC_ALL en_US.UTF-8
ENV CA_CERTIFICATES_JAVA_VERSION 20140324
ENV JAVA_VERSION 8u66
ENV JAVA_DEBIAN_VERSION 8u66-b17-1~bpo8+1

COPY locale /etc/default/locale

# Install Packages
RUN apt-get -qq update
RUN apt-get install -y build-essential python-software-properties software-properties-common wget curl git fontconfig rpm

RUN apt-get update \
    && apt-get install -y --no-install-recommends \
    zip \
    openssh-server \
    openssh-client \
    unzip \
    ca-certificates-java \
    && rm -rf /var/lib/apt/lists/*

# Java 1.7
RUN wget --header "Cookie: oraclelicense=accept-securebackup-cookie" http://download.oracle.com/otn-pub/java/jdk/7u67-b01/jdk-7u67-linux-x64.tar.gz
RUN mkdir -p /opt/jdk
RUN tar -zxf jdk-7u67-linux-x64.tar.gz -C /opt/jdk

# Java 1.8
RUN wget --header "Cookie: oraclelicense=accept-securebackup-cookie" http://download.oracle.com/otn-pub/java/jdk/8u40-b25/jdk-8u40-linux-x64.tar.gz
RUN mkdir -p /opt/jdk
RUN tar -zxf jdk-8u40-linux-x64.tar.gz -C /opt/jdk


# Set the default java version to 1.7
RUN update-alternatives --install /usr/bin/java java /opt/jdk/jdk1.8.0_40/bin/java 100
RUN update-alternatives --install /usr/bin/javac javac /opt/jdk/jdk1.8.0_40/bin/javac 100

# Set Java and Maven env variables
# ENV M2_HOME /opt/maven/apache-maven-3.0.5
ENV JAVA_HOME /opt/jdk/jdk1.8.0_40
ENV JAVA_OPTS -Xmx2G -Xms2G -XX:PermSize=256M -XX:MaxPermSize=256m

# Install maven 3.3.3
RUN wget http://mirrors.sonic.net/apache/maven/maven-3/3.3.3/binaries/apache-maven-3.3.3-bin.tar.gz && \
    tar -zxf apache-maven-3.3.3-bin.tar.gz && \
    mv apache-maven-3.3.3 /usr/local && \
    rm -f apache-maven-3.3.3-bin.tar.gz && \
    ln -s /usr/local/apache-maven-3.3.3/bin/mvn /usr/bin/mvn

# Add user jenkins to the image
RUN adduser --quiet jenkins
RUN adduser jenkins sudo
RUN echo "jenkins:jenkins" | chpasswd

# Add public key for Jenkins login
RUN mkdir /home/jenkins/.ssh
COPY /files/authorized_keys /home/jenkins/.ssh/authorized_keys
RUN chown -R jenkins /home/jenkins
RUN chgrp -R jenkins /home/jenkins
RUN chmod 600 /home/jenkins/.ssh/authorized_keys
RUN chmod 700 /home/jenkins/.ssh

# gen dummy keys, centos doesn't autogen them like ubuntu does
RUN /usr/bin/ssh-keygen -A
RUN mkdir /var/run/sshd
RUN chmod 0755 /var/run/sshd

# Set SSH Configuration to allow remote logins without /proc write access
RUN sed -ri 's/^session\s+required\s+pam_loginuid.so$/session optional pam_loginuid.so/' /etc/pam.d/sshd

# Add the jenkins user to sudoers
RUN echo "jenkins  ALL=(ALL)  ALL" >> etc/sudoers

# Set Name Servers
COPY /files/resolv.conf /etc/resolv.conf

# Expose SSH port and run SSHD
EXPOSE 22
CMD ["/usr/sbin/sshd","-D"]
```

I would try to explain what each part means.

## PACKAGES WE INSTALL
```
# Install Packages
RUN apt-get -qq update
RUN apt-get install -y build-essential python-software-properties software-properties-common wget curl git fontconfig rpm

RUN apt-get update \
    && apt-get install -y --no-install-recommends \
    zip \
    openssh-server \
    openssh-client \
    unzip \
    ca-certificates-java \
    && rm -rf /var/lib/apt/lists/*
```
Fairly straightforward choices:

Curl - to download packages
Java 1.7 - Is used for Maven
Java 1.8 - openjdk preferred for Jenkins slaves
Git - my preferred source control client
Unzip - for unziping archived software packages
Wget - I use this a lot in build scripts and Dockerfile construction
sudo - we may need to elevate privileges for certain build job functions, so this is good to have
openssh-server and openssh-client - necessary so that Jenkins can reach out and connect to our running slave container
fontconfig - to resolve conflicts with different fonts
ca-certificates-java - are essential for ubuntu configuration

### CONFIGURE THE SSH SERVER
```
# gen dummy keys, centos doesn't autogen them like ubuntu does
RUN /usr/bin/ssh-keygen -A
RUN mkdir /var/run/sshd
RUN chmod 0755 /var/run/sshd
```
We need to generate the SSH host keys to run SSHD. This is not necessary for Debian/Ubuntu based slaves as it’s done by default in the installations there.

```
# Set SSH Configuration to allow remote logins without /proc write access
RUN sed -ri 's/^session\s+required\s+pam_loginuid.so$/session optional pam_loginuid.so/' /etc/pam.d/sshd
```
Configure the SSH server to not require auditing. Because our container will run in non-privileged mode by default, this becomes essential. You can see more in this [Stack Overflow](http://stackoverflow.com/questions/21391142/why-is-it-needed-to-set-pam-loginuid-to-its-optional-value-with-docker listing.

## CONFIGURE THE LOCAL JENKINS USER
```
# Add user jenkins to the image
RUN adduser --quiet jenkins
RUN adduser jenkins sudo
RUN echo "jenkins:jenkins" | chpasswd

# Add public key for Jenkins login
RUN mkdir /home/jenkins/.ssh
COPY /files/authorized_keys /home/jenkins/.ssh/authorized_keys
RUN chown -R jenkins /home/jenkins
RUN chgrp -R jenkins /home/jenkins
RUN chmod 600 /home/jenkins/.ssh/authorized_keys
RUN chmod 700 /home/jenkins/.ssh
# Add the jenkins user to sudoers
RUN echo "jenkins  ALL=(ALL)  ALL" >> etc/sudoers
```

Most of this is standard user setup. The crucial step here is copying an “authorized_keys” file (we’ll generate this later) so that we can match a private key from the Jenkins master server when it makes a connection. This removes the need to create a password for this user, and reduces security risk on a large farm running many containers.

Because build jobs will be running as the “jenkins” user, we give it sudo privileges so those jobs can elevate their permissions. You may not need this depending on the nature of the work your build jobs do

## SET UP NAME SERVERS
```
# Set Name Servers
COPY /files/resolv.conf /etc/resolv.conf
```
I’ve run into some interesting situations where Docker containers struggled to route or resolve DNS names correctly. I’ve taken to making sure the proper DNS servers are added to my build slaves. We’ll create the source file for this in a bit.

## INSTALLATION OF REQUIRED SOFTWARE PACKAGES
### MAVEN

```
# Set Java and Maven env variables
# ENV M2_HOME /opt/maven/apache-maven-3.0.5
ENV JAVA_HOME /opt/jdk/jdk1.8.0_40
ENV JAVA_OPTS -Xmx2G -Xms2G -XX:PermSize=256M -XX:MaxPermSize=256m

# Install maven 3.3.3
RUN wget http://mirrors.sonic.net/apache/maven/maven-3/3.3.3/binaries/apache-maven-3.3.3-bin.tar.gz && \
    tar -zxf apache-maven-3.3.3-bin.tar.gz && \
    mv apache-maven-3.3.3 /usr/local && \
    rm -f apache-maven-3.3.3-bin.tar.gz && \
    ln -s /usr/local/apache-maven-3.3.3/bin/mvn /usr/bin/mvn
```
Maven is used to run JMeter tests and 3.3.3 version is one of the latests. This part can be skipped if you don't plan to use this slave for running any Maven or JMeter builds

### Ruby and RVM
```
# Ruby via RVM
#RUN gpg --keyserver hkp://keys.gnupg.net --recv-keys 409B6B1796C275462A1703113804BB82D39DC0E3
#RUN gpg --keyserver hkp://keys.gnupg.net:80 --recv-keys D39DC0E3
# RVM key import issue, workaround found https://github.com/rvm/rvm/issues/3108
RUN command curl -sSL https://rvm.io/mpapis.asc | gpg --import -
RUN \curl -sSL https://get.rvm.io | bash -s stable

RUN /bin/sh -c export PATH="$PATH:/usr/local/rvm/bin" [[ -s "$HOME/.rvm/scripts/rvm" ]]
RUN /bin/sh -c export PATH="$PATH:/usr/local/rvm/bin" -s "source '$HOME/.rvm/scripts/rvm'"
RUN ./bootstrap/rvm.sh
RUN echo "source /usr/local/rvm/scripts/rvm" >> /root/.profile
RUN echo "source /usr/local/rvm/scripts/rvm" >> /home/jenkins/.profile
```
We install rvm here and Ruby 2.2.4 for jenkins user and for root user.

```
#!/bin/bash

. /usr/local/rvm/scripts/rvm
rvm install 2.2.4
gem install compass bundle
```

We also use bootstrap rvm.sh script to install rvm
To do it:
1. mkdir bootstrap && cd bootstrap
1. Using your favorite editor, place the above text in “rvm.sh” and save

### POSTGRES
In the same we install postresql 9.3
```
# Postgresql 9.3
RUN apt-key adv --keyserver keyserver.ubuntu.com --recv-keys B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8
RUN echo "deb http://apt.postgresql.org/pub/repos/apt/ trusty-pgdg main" > /etc/apt/sources.list.d/pgdg.list
RUN apt-get update
RUN apt-get -y -q install postgresql-9.3 postgresql-client-9.3 postgresql-contrib-9.3
```

And we have to save these contents into postgres.sh
```
#!/bin/bash

/etc/init.d/postgresql start
psql --command "ALTER USER postgres with password 'postgres';"
psql --command 'CREATE EXTENSION "adminpack";'
psql --command 'CREATE EXTENSION "uuid-ossp";'
psql --command "CREATE USER jenkins WITH PASSWORD 'jenkins';"
createdb -O postgres jenkins_db_1
createdb -O postgres jenkins_db_2
psql --command "GRANT ALL ON DATABASE jenkins_db_1 TO jenkins;"
psql --command "GRANT ALL ON DATABASE jenkins_db_2 TO jenkins;"
```

We copy bootstrap, change permissions and use user 'postgres' to run the script

```
# Load scripts
COPY bootstrap bootstrap
RUN chmod +x -Rv bootstrap

USER postgres

RUN ./bootstrap/postgres.sh

USER root
```



## EXPOSE AND RUN SSH
```
# Expose SSH port and run SSHD
EXPOSE 22
CMD ["/usr/sbin/sshd","-D"]
```
The final piece. We expose port 22 for generic SSH access and ensure the container will launch sshd in Daemon mode when it starts. Technically, the Docker Plugin enforces this call when it starts containers by overriding the entry command. I place this here because I want this build slave to run locally as it would if it was started in the build farm.

It also makes the slave easy to test. You can use Docker run to start the slave locally, where it will happily listen for an SSH connection. You can then poke around in it using Docker exec, verify SSH works by connecting to the server (assuming you use the right private key), and even run build commands and scripts just like Jenkins would.

## CREATING THE RESOLV.CONF FILE
Here’s a resolv.conf file to use for demonstration purposes, it just maps to Google DNS servers:
```
nameserver 8.8.8.8
nameserver 8.8.4.4
```
Create a new directory for this file:

1. mkdir files && cd files
1. Using your favorite editor, place the above text in “resolv.conf” and save
Add and remove entries as appropriate for your local network.

## CREATING YOUR SSH KEY PAIR
You’ll need an id_rsa public and private key for this to work, and I’ll briefly go over the process here. Obviously if you have your own security policies and approaches for generating these, follow those instead.

Please note, these directions assume you have ssh-keygen installed. You should be good on OSX and Linux—if you’re using Windows you'll need to have an alternate means of generating a key pair. If you don’t have anything, I recommend puttygen for the ubiquitous Putty terminal.

* ssh-keygen -t rsa -b 4096
* Enter a passphrase if you want one (needed in Jenkins later!)
* Choose: ./id_rsa as your file location
* ls -la
* Confirm “id_rsa” and “id_rsa.pub” are created
* mv id_rsa.pub authorized_keys

## TEST YOUR SLAVE BUILD
Head back to your project root directory and build the slave.

* cd ../..
* docker build -t testslave jenkins-slave
Assuming everything ran without error, you’re now ready to add the slave to the Docker-compose project.

UPDATE DOCKER-COMPOSE

You can skip this step if you don’t want Docker-compose to build your build slave or deal with needing to remember to filter out the build slave during a Docker-compose up call.

Edit the docker-compose.yml file in the project root directory
It should be the following:
```
data:
  build: jenkins-data

master:
  build: jenkins-master
  volumes_from:
    - data
  ports:
    - "50000:50000"

nginx:
  build: jenkins-nginx
  ports:
    - "80:80"
  links:
    - master:jenkins-master

slave:
  build: jenkins-slave
```

Now make sure the makefile adjusts the compose calls so they don’t start the slave by editing it (in the project root directory):
```
build:
    @docker-compose -p jenkins build

run:
    @docker-compose -p jenkins up -d nginx data master

stop:
    @docker-compose -p jenkins stop

clean:    stop
    @docker-compose -p jenkins rm master nginx

clean-data: clean
    @docker-compose -p jenkins rm -v data

clean-images:
    @docker rmi `docker images -q -f "dangling=true"`
```

## UPDATE THE JENKINS MASTER DOCKERFILE
With the slave being properly built, tested, and added to the docker-compose file we need to make a few adjustments to the Jenkins Master dockerfile. In particular, we have two things we need to add:

* Pre-install the Docker plugin and dependencies
* Our Docker machine pem keys for TLS security (explained below)

INSTALL THE DEFAULT PLUGINS
In the last tutorial, I mentioned the nifty shell script utility that Cloudbees provides in their default Jenkins image to help preload plugins when building a new image, and we’ll take advantage of that here.

We want to install the Docker-Plugin, which requires the following plugins:

* jclouds-jenkins
* durable-task
* ssh-slaves
And optionally:

* token-macro

The “ssh-slaves” plugin is part of a default Jenkins install these days, but we need to install the other four. This is easy to accomplish as follows:

Create a jenkins-master/plugins.txt file in your favorite editor
Add the following four lines to it and save:
```
jclouds-jenkins 2.8.1-1
token-macro 1.12.1
durable-task 1.10
docker-plugin 0.16.0
xvfb 1.1.3
ws-cleanup 0.29
rvm 0.4
git 2.4.4
git-client 1.19.6
github-api 1.75
github-branch-source 1.7
git-parameter 0.5.1
ghprb
config-file-provider 2.10.1
htmlpublisher
cucumber-testresult-plugin
ssh-agent
workflow-step-api
scm-api 1.2
plain-credentials 1.2
github 1.19.1
ruby-runtime 0.12
cucumber-reports
greenballs 1.15
publish-over-ssh 1.14
nodelabelparameter
maven-plugin 2.7.1
htmlpublisher
naginator 1.17
```
All that is required now is to place that file in the Jenkins image and run the plugins.sh script created in the last tutorial. To achieve this, let’s edit the jenkins-master Dockerfile and add a two new lines.

Everything after docker-plugin are the plugins needed to be installed to make our environment ready for CipherHealth specific Jenkins project options and jobs.

Edit jenkins-master/Dockerfile in your favorite editor
Add the following lines right after the “# Copy in local config files” section:
```
# Install default plugins
COPY plugins.txt /tmp/plugins.txt
RUN /usr/local/bin/plugins.sh /tmp/plugins.txt
```

## CONFIGURING THE PEM KEYS FOR TLS
When using Docker-machine and Docker-Toolbox locally, they configure your Dockerhost in a minimally recommend secure fashion. As a refresher, Docker-Toolbox works by installing VirtualBox onto your desktop and running a Docker server/host there using a minimal Linux OS image. You then communicate with that host via a Docker client installed on your chosen OS (OSX/Windows). You can see how your Docker client is configured to talk to your Docker Server with a simple command:

docker-machine env default
This shows your environment variables for the “default” docker-machine (set up for you automatically during installation). You can see certain settings, like DOCKER_TLS_VERIFY=1, that turn on TLS communication. You’ll also notice Docker listens on the standard secure port, 2376.

We need to get these precious PEM files into our Jenkins Master image. Your key files may be stored in different locations than mine, but you’ll need to locate four files:

* ca.pem
* ca-key.pem
* cert.pem
* key.pem
On my machine these are in my home directory’s “.docker” folder here:

* ~/.docker/machine/certs
Please note, this is a different path than is specified in your environment variables DOCKER_CERT_PATH. Through trial and error I discovered I needed the ca-key.pem file in the Jenkins folder, which was not in my DOCKER_CERT_PATH location.

Copy these four files into your jenkins-master folder. I recommend:

* cp -R ~/.docker/machine/certs jenkins-master/certs
Now edit your jenkins-master Dockerfile to copy in these files and permission them correctly with the following:

Edit jenkins-master/Dockerfile in your preferred editor
Add the following lines just before the “USER jenkins” directive and after the Default plugin install section we added previously:
```
# Copy in the Docker certs, we'll use /usr/local/etc for them
COPY certs/ca-key.pem /usr/local/etc/jenkins/certs/ca-key.pem
COPY certs/ca.pem /usr/local/etc/jenkins/certs/ca.pem
COPY certs/cert.pem /usr/local/etc/jenkins/certs/cert.pem
COPY certs/key.pem /usr/local/etc/jenkins/certs/key.pem

# Make sure cert permissions are set correctly
RUN chmod +r /usr/local/etc/jenkins/certs/ca.pem
RUN chmod +r /usr/local/etc/jenkins/certs/cert.pem
RUN chown -R jenkins:jenkins /usr/local/etc/jenkins
```

This will use “/usr/local/etc/jenkins/certs” as the location where the certs are being stored, apply global read permissions on the ca/cert PEM files, and ensure the jenkins user has full ownership of the files. We’ll configure the Jenkins master server to use this directory when trying to create build slaves as docker images.

At this point your Jenkins-Master Dockerfile should look like this:
```
FROM debian:jessie
MAINTAINER Ruslan Strazhnyk

# Install all dependencies
RUN echo 'deb http://httpredir.debian.org/debian jessie-backports main' > /etc/apt/sources.list.d/jessie-backports.list

ENV LANG C.UTF-8
ENV JAVA_VERSION 8u72
ENV JAVA_DEBIAN_VERSION 8u72-b15-1~bpo8+1

# see https://bugs.debian.org/775775
# and https://github.com/docker-library/java/issues/19#issuecomment-70546872
ENV CA_CERTIFICATES_JAVA_VERSION 20140324

RUN apt-get update \
    && apt-get install -y --no-install-recommends \
    wget \
    curl \
    ca-certificates \
    zip \
    openssh-client \
    unzip \
    openjdk-8-jdk="$JAVA_DEBIAN_VERSION" \
    ca-certificates-java="$CA_CERTIFICATES_JAVA_VERSION" \
    && rm -rf /var/lib/apt/lists/*

RUN /var/lib/dpkg/info/ca-certificates-java.postinst configure

# Install Tini
ENV TINI_SHA 066ad710107dc7ee05d3aa6e4974f01dc98f3888

# Use tini as subreaper in Docker container to adopt zombie processes
RUN curl -fL https://github.com/krallin/tini/releases/download/v0.5.0/tini-static -o /bin/tini && chmod +x /bin/tini \
  && echo "$TINI_SHA /bin/tini" | sha1sum -c -

# SET Jenkins Environment Variables
ENV JENKINS_HOME /var/jenkins_home
ENV JENKINS_SLAVE_AGENT_PORT 50000
ARG JENKINS_VERSION
ENV JENKINS_VERSION ${JENKINS_VERSION:-1.642.4}
ARG JENKINS_SHA
ENV JENKINS_SHA ${JENKINS_SHA:-3cb37dde64b1aca9952c7a4f98f3c0b71d02cd8b}
ENV JENKINS_UC https://updates.jenkins-ci.org
ENV COPY_REFERENCE_FILE_LOG $JENKINS_HOME/copy_reference_file.log
ENV JAVA_OPTS="-Xmx8192m"
ENV JENKINS_OPTS="--handlerCountStartup=100 --handlerCountMax=300 --logfile=/var/log/jenkins/jenkins.log  --webroot=/var/cache/jenkins/war"

# Jenkins is run with user `jenkins`, uid = 1000
# If you bind mount a volume from the host or a data container,
# ensure you use the same uid
RUN useradd -d "$JENKINS_HOME" -u 1000 -m -s /bin/bash jenkins

# Jenkins home directory is a volume, so configuration and build history
# can be persisted and survive image upgrades
VOLUME /var/jenkins_home

# `/usr/share/jenkins/ref/` contains all reference configuration we want
# to set on a fresh new installation. Use it to bundle additional plugins
# or config file with your custom jenkins Docker image.
RUN mkdir -p /usr/share/jenkins/ref/init.groovy.d

# Install Jenkins
RUN curl -fL http://mirrors.jenkins-ci.org/war-stable/$JENKINS_VERSION/jenkins.war -o /usr/share/jenkins/jenkins.war \
  && echo "$JENKINS_SHA /usr/share/jenkins/jenkins.war" | sha1sum -c -

# Prep Jenkins Directories
RUN chown -R jenkins "$JENKINS_HOME" /usr/share/jenkins/ref
RUN mkdir /var/log/jenkins
RUN mkdir /var/cache/jenkins
RUN chown -R jenkins:jenkins /var/log/jenkins
RUN chown -R jenkins:jenkins /var/cache/jenkins

# Expose Ports for web and slave agents
EXPOSE 8080
EXPOSE 50000

# Copy in local config files
COPY init.groovy /usr/share/jenkins/ref/init.groovy.d/tcp-slave-agent-port.groovy
COPY jenkins.sh /usr/local/bin/jenkins.sh
COPY plugins.sh /usr/local/bin/plugins.sh
RUN chmod +x /usr/local/bin/plugins.sh
RUN chmod +x /usr/local/bin/jenkins.sh

# Install default plugins
COPY plugins.txt /tmp/plugins.txt
RUN /usr/local/bin/plugins.sh /tmp/plugins.txt

# Copy in the Docker certs, we'll use /usr/local/etc for them
COPY certs/ca-key.pem /usr/local/etc/jenkins/certs/ca-key.pem
COPY certs/ca.pem /usr/local/etc/jenkins/certs/ca.pem
COPY certs/cert.pem /usr/local/etc/jenkins/certs/cert.pem
COPY certs/key.pem /usr/local/etc/jenkins/certs/key.pem

# Make sure cert permissions are set correctly
RUN chmod +r /usr/local/etc/jenkins/certs/ca.pem
RUN chmod +r /usr/local/etc/jenkins/certs/cert.pem
RUN chown -R jenkins:jenkins /usr/local/etc/jenkins

# Switch to the jenkins user
USER jenkins

# Tini as the entry point to manage zombie processes
ENTRYPOINT ["/bin/tini", "--", "/usr/local/bin/jenkins.sh"]
```

## BUILD EVERYTHING
All the base files are updated so we’re now ready to build the new project. Let’s go ahead and do that to make sure we have a fresh set of images.

make build (or: docker-compose -p jenkins build)
make clean-images (or: docker rmi `docker images -q -f "dangling=true"`)
You’ll note that during the jenkins-master build we have a bit of a delay when it installs the default jenkins plugins. This is because we’re actively downloading the plugin files during the image build process.

## CONFIGURING JENKINS
We’re in the final stretch. With our new images built we just need to configure the Docker Plugin in Jenkins to know where our Docker-machine based Dockerhost is and map our build slave image to a Jenkins label. To do that, we actually need Jenkins up and running so let’s take care of that.

* make run (or: docker-compose -p jenkins up -d nginx data master)
* Point your browser to: http://yourdockerhostip
* Jenkins may take a few moments to load

Before we continue, I want to cover some quick Jenkins basics. Jenkins has a concept of a “build node” and a “job.” Build nodes have N number of executors. When Jenkins wants to run a job, it tries to find a spare executor (on a build node) to run that job. A default Jenkins installation will try to find any spare executor to run on. While simple, most Jenkins installs modify this because they want certain jobs to run on certain kinds of build nodes (imagine wanting a Windows operating system versus a Linux operating system). To do that, “labels” are applied to build nodes, and jobs are then restricted to only run on build nodes with matching labels.

For our ephemeral Docker slaves, we’re going to leverage this label capability to tie Docker images and jobes to those labels. Thanks to the excellent design of the JClouds plugin and Docker plugin, Jenkins will check the label of a job when it enters the queue. The plugins will ascertain that there are no available executors for the job, and therefore attempt to create a build node with an appropriate Docker image. The new node will be given the correct label, and the queued build job will run.

It is, in effect, almost like magic! This behavior is the key to how ephemeral nodes work. To continue, we need to set up two credentials:

* The SSH private key that Jenkins will use to execute commands against remote containers running as build slaves
* The Docker certificate directory where we will store Docker Certs for our Docker host

## SET UP SSH PRIVATE KEY
If you’re familiar with Jenkins, you’ve done this many times to create credential entries for SSH. If you’re newish to secure Jenkins configuration, this is for you.

* First copy to clipboard your id_rsa private key you made earlier. It will be in: jenkins-slave/files/id_rsa
* On the Jenkins landing page click on “Credentials”
* Click on “Global credentials”
* Click on “Add credentials”
* From the drop down choose “SSH username with a private key”
* In the “username” field type “jenkins”
* Add a description of your choice (I like “Jenkins user private key for ephemeral build slaves”)
* In the Private Key field, select “Enter directly” and paste in your id_rsa private key
* Click “OK”

## SETUP DOCKER CERTIFICATE DIRECTORY
Earlier we made sure the Docker TLS certs we use to talk to our local Docker Host were in our Jenkins master server. So this is where we tell Jenkins where we put those files.

* On the jenkins landing page click on “Credentials”
* Click on “Global credentials”
* Click on “Add credentials”
* From the drop down choose “Docker Certificates Directory”
* Add a description
* In the path field enter: /usr/local/etc/jenkins/certs
* Click “OK”

We’re now ready to configure our Dockerhost and first ephemeral slave on Jenkins so let’s get started. On the Jenkins landing page do the following:

* Click on “Manage Jenkins”
* Click on “Configure System”
* Scroll down until you find “Add new cloud” as a drop down (this comes from the Jclouds plugin)
* Select “Docker” from the drop down
A new form pops. This form is the high level information you need to enter about your Dockerhost. Please note, you can create many Dockerhosts if you want. This is one way you can manage which build images run on which machines. For this tutorial, we’ll stick with one.

1. In the “Name” field enter “Local Dockerhost”
1. In the Docker URL field enter: “https://yourlocaldockermachineiphere:2376”
1. In the “Credentials” drop down choose “Docker Certificates Directory”
1. For connection Timeout enter: “5”
1. 1. This gives the docker plugin 5 second timeout when trying to contact your Docker host. Tune as you see fit.
1. For Read Timeout enter: “15”
1. 1. This gives the docker plugin a 15 second window to wait for and get a response from the Docker API, Tune as you see fit.
1. Now click on the “Test Connection” button
1. 1. You should wait a second or two and get a “Version = 1.9.0” response.

If no “Version =” response comes back, something has gone wrong and Jenkins cannot talk to your Dockerhost. I’ve done my best to make sure this walkthrough “just works” but here’s a quick list of things that could be broken and affect this:

* Added the wrong Docker TLS certs to your Jenkins-master image (or they are missing)
* Typos in the path in the Dockerfile to the Cert file location (should be: /usr/local/etc/jenkins/certs)
* Permission errors on the cert path (either not owned by jenkins or the ca/cert pem files are not global read)
* Typos in the Docker Certificates Directory Path
* Virtualbox VM is blocking traffic on port 2376 (check your desktop firewall settings)
Assuming you got a successful version response when testing the connection, we can proceed! We want to add our freshly minted build slave image as a potential build node candidate.

* Click on the “Add Docker Template” drop down
* Select “Docker Template”
* For the Docker Image Field enter: “jenkins_slave”
* Make sure “Remote Filing System Root” is set to “/home/jenkins”
* For “Labels” add “testslave”
* For “usage” change the selection to “Only build jobs with label restrictions matching this node”
* Make sure Launch method is set to “Docker SSH computer launcher”
* For Credentials select “jenkins” (the option you created earlier)
* For “Remote FS root Mapping” make sure it is also “/home/jenkins”
* Click “Save” at the bottom of the configuration page

We have one last thing to do now, and that’s make a build job to test out this setup and confirm everything works.

## CREATE THE TEST JOB
From a Jenkins perspective, nothing changes about making jobs. We want to make sure that the job we create is restricted to the label we set on the Docker image node we configured: “testslave.”

* On the Jenkins landing page click “New Item”
* For Item name enter “testjob”
* Select “Freestyle project”
* Click “OK”
* Make sure “Restrict where this project can be run” is checked
* Enter “testslave” in the Label Expression”
* Scroll down and select “Execute shell” from the “Add build step” drop down
* In the Execute Shell “command” box, enter: ‘ echo "Hello World! This is baby’s first ephemeral build node!" ’
* Click “save”

You’ll now be on your new jobs landing page. It’s the moment of truth.

* Click on “Build Now”

 

The “testjob” will enter the build queue and you might catch “waiting on available executors” while Jenkins goes about provisioning a new build slave. Depending on your system, this can happen very fast—so fast, in fact, that it might provision, run your simple echo command, and exit before you’ve had time watch it. Or it may take 20-30 seconds. I can tell you from personal experience, this is a bit like watching a kettle of water boil.

If something has gone wrong, the job will “hang” in the build queue waiting on a node to provision. Debugging this and other pro-tips could really be another entire blog post, but here’s a few pointers:

* Make sure there are no typo’s in the “label” chosen, either in the Jenkins master configuration or on the job configuration itself.
* Double, triple, quadruple check that when configuring the Docker host a positive response comes back from “Test Connection.”
* Make sure the “image name” entered in the jenkins configuration matches the name of the image you see when you run “Docker images” in your command line for your build slave (it should be “jenkins_slave”).
For deeper analysis you can always go to the jenkins logs and see what the plugin is complaining about. Jenkins Landing Page -> Manage Jenkins -> System Log -> All Jenkins Logs. A lot can be derived from any errors it’s generating.

However, everything should work—if it does, fire up that victory dance.