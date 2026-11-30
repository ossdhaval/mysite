# Containerisation Notes

tutorials :

docker :

https://app.pluralsight.com/library/courses/docker-kubernetes-big-picture/table-of-contents

https://app.pluralsight.com/library/courses/docker-getting-started/table-of-contents



Openshift :

https://app.pluralsight.com/library/courses/deploy-applications-red-hat-openshift-container-platform/table-of-contents



### Installing Docker on Linux (Ubuntu 20)

```bash
sudo wget -qO- https://get.docker.com | sh
```

Add your user to docker group:

```bash
sudo usermod -aG docker dhaval
```

after this, you have to log out and log back in for group command to take effect

Project :

it is a logical grouping of apps that are part of one. Like front-end app and back-end app of one application.

Pod :

Pod represents one 
