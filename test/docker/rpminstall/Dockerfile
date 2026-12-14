# original https://hub.docker.com/r/bwits/rundeck-build/
FROM rdpro-rhel8-util:latest
RUN dnf -y update
# Grails 8: Java 21+ required (the war is Java 21 bytecode; UBI8 already
# provides chkconfig/initscripts/openssh/openssl via BaseOS/AppStream, no EPEL needed)
RUN dnf -y install java-21-openjdk java-21-openjdk-devel initscripts openssh openssl
RUN useradd rundeck
#USER rundeck

ENV USERNAME=rundeck \
    USER=rundeck \
    HOME=/home/rundeck \
    LOGNAME=$USERNAME \
    TERM=xterm-256color

ENV EDITION=$EDITION
ENV JAVA_HOME=/etc/alternatives/java_sdk

ADD entry.sh /entry.sh
RUN chmod +x /entry.sh

VOLUME $HOME/rundeck
WORKDIR $HOME/rundeck


EXPOSE 4440
ENTRYPOINT ["/entry.sh"]
