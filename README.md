# Install mini kube on wsl 2

system requiremets to install wsl2 on windows

Operating System
Windows 10: Version 2004 or higher (Build 19041+).

Windows 11: Fully supported.

Windows Server 2022: Supported.

Install wsl2 on windows:
  - Open windows powershell as a adminstrator and run wsl.exe --install this will install ubuntu latest version
  - create username and password for using ubuntu box
  - we need to have docker engine to minikube to be able to use as container runtime
Install docker engine on wsl2:
  - update the packages  sudo apt update && sudo apt upgrade -y
  - install dependencies sudo apt install -y ca-certificates curl gnupg lsb-release(These allow apt to use HTTPS repositories.)
  - add gpg key for source package verification curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg
  -  echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
  - update the packages without this previously added packgaes will not be available for docker engine installation sudo apt update
  - now install docker engine packages sudo apt install docker-ce docker-ce-cli containerd.io -y
  - add home user to docker group this is required for minikube to be able to run as home user to start using docker run time we cannot run minikube as root user
  -  sudo usermod -aG docker $USER && newgrp docker
  -  check docker installation using docker ps and docker version commands you should not face any errors as below
  -  permission denied while trying to connect to the docker API at unix:///var/run/docker.sock
  -  once you are good with docker engine setup we can proceed with minikube installation

Minikube installation:
 - run following commands to download and install minikube on wsl2
 - curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube_latest_amd64.deb && sudo dpkg -i minikube_latest_amd64.deb
 - start mini kube as non root user which is your home user which has been added in docker group previously
 - minikube start --driver=docker
 - you should be able to get following output
 -  Want kubectl v1.34.0? Try 'minikube kubectl -- get pods -A'
🏄  Done! kubectl is now configured to use "minikube" cluster and "default" namespace by default
check installation:
 - kubectl get nodes it should show following output
 -  kubectl get nodes
    NAME       STATUS   ROLES           AGE     VERSION
    minikube   Ready    control-plane   5m31s   v1.34.0
 - check minikube container is running using docker ps
 - docker ps
CONTAINER ID   IMAGE                                 COMMAND                  CREATED         STATUS         PORTS                                                                                                                                  NAMES
f7ca56bf7ead   gcr.io/k8s-minikube/kicbase:v0.0.48   "/usr/local/bin/entr…"   5 minutes ago   Up 5 minutes   127.0.0.1:32768->22/tcp, 127.0.0.1:32769->2376/tcp, 127.0.0.1:32770->5000/tcp, 127.0.0.1:32771->8443/tcp, 127.0.0.1:32772->32443/tcp   minikube



 - 

