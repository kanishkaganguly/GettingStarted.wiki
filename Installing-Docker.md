# Installing Docker and Portainer

The following instructions assume a Debian based system, such as Ubuntu, Mint, etc. For other installs, check the [official Docker instructions](https://docs.docker.com/engine/install/).

### Docker

1. Uninstall old versions:
```bash
 sudo apt-get remove docker docker-engine docker.io containerd runc

``` 
It’s OK if `apt-get` reports that none of these packages are installed.

2. Set up the repository
```bash
sudo apt-get update
sudo apt-get install \
     apt-transport-https \
     ca-certificates \
     curl \
     gnupg \
     lsb-release
```

3. Add Docker's official GPG Key
```bash
 curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg
```

4. Install the stable repository (AMD64 arch)
Replace `$(lsb_release -cs)` with the correct Ubuntu codename, if not using Ubuntu. Example: Ubuntu 18.04 is codenamed `bionic`.
```bash
echo \
  "deb [arch=amd64 signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu \
  $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```

5. Install Docker Engine
```bash
sudo apt update
sudo apt-get install docker-ce docker-ce-cli containerd.io
```

6. Verify installation using `hello-world`
```bash
sudo docker run hello-world
```
This command downloads a test image and runs it in a container. When the container runs, it prints a message and exits.

---
### Post-Installation Steps
The following steps will ensure you don't need `sudo` to run Docker containers.

1. Create the `docker` group
```bash
sudo groupadd docker
```

2. Add your user to the group
```bash
sudo usermod -aG docker $USER
```

3. Log out and log back in to re-evaluate group memberships.

4. Run the following successfully
```bash
docker run hello-world
```
If it runs without `sudo`, then you are all set.

5. If you get any error that looks similar to `Got permission denied while trying to connect to the Docker daemon socket at unix:///var/run/docker.sock: Get http://%2Fvar%2Frun%2Fdocker.sock/v1.40/containers/json: dial unix /var/run/docker.sock: connect: permission denied` then run the following:
```bash
sudo chmod 666 /var/run/docker.sock
sudo systemctl restart docker
```

---
### Portainer

This installs Portainer, a small web management tool for Docker on your system. Allows easy management of images and containers without messing with the command line.

1. Create a volume
```bash
docker volume create portainer_data
```

2. Launch a new Portainer container
```bash
docker run -d -p 8000:8000 -p 9000:9000 --name=portainer --restart=always -v /var/run/docker.sock:/var/run/docker.sock -v portainer_data:/data portainer/portainer-ce
```

3. Go to [localhost:9000](http://localhost:9000) on any browser.