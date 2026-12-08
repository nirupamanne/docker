# Docker roboshop instance

## Docker Installation Steps (RHEL / CentOS)

Follow these steps to install Docker on an AWS EC2 instance running RHEL/CentOS.

### 1. Install Required Plugins

```bash
sudo dnf -y install dnf-plugins-core
```

### 2. Add Docker Repository

```bash
sudo dnf config-manager --add-repo https://download.docker.com/linux/rhel/docker-ce.repo
```

### 3. Install Docker Packages

```bash
sudo dnf install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin -y
```

### 4. Add Your User to the Docker Group

To run Docker commands without using `sudo`:

```bash
sudo usermod -aG docker ec2-user
```

**Note:** After adding your user to the Docker group, log out and log back in for the changes to take effect.

### 5. Verify Docker Installation

Check the Docker version:

```bash
docker --version
```

Check Docker client and server information:

```bash
docker version
```

### 6. Start and Enable Docker Service

```bash
sudo systemctl start docker
sudo systemctl enable docker
```

Verify Docker service status:

```bash
sudo systemctl status docker
```

### 7. Verify Docker Installation by Running a Test Container

```bash
docker run hello-world
```

If Docker is installed successfully, you should see the Hello from Docker message.

---

