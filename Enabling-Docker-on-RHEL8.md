Red Hat wants you to use their Podman Container Runtime instead of Docker. As a result the following workaround is available to run Docker on RHEL8:

sudo yum-config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo
sudo yum repolist
sudo yum-config-manager --disable docs.docker.com_engine_install_centos   (in case I get a 404 error with conflicting repos)
sudo yum install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

