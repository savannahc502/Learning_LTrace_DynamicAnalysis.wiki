# Installation

### Install Podman 

Podman is an alternative to docker that runs without root or a service running to manage containers

```
sudo apt install podman
```

### Edit Container Files
At the end of the file `/etc/containers/registries.conf` add:

```
unqualified-search-registries = [“docker.io”]
```

### Install pip 

Pip is useful for installing python packages

```
sudo apt install python3-pip
pip install podman-compose
```

### Clone Linux Container Repo

```
git clone https://github.com/thedunston/LinuxContainerAnalysis
```

### Change to the directory 

You need to be in the correct directory to run the script

```
cd LinuxContainerAnalysis
```

# Running the Container
The first time you run the bash script, it will build the container for you.

```
bash linux_malware_analysis_container samples/test_malware_simulator
```

What the script linux_malware_analysis_container does (written by @thedunston):
* Builds the container image (if not already built)
* Creates a temporary container with network isolation
* Copies the malware sample(s) into the container
* Makes ELF binaries and scripts executable
* Starts file system monitoring
* Opens an interactive bash session
* Cleans up the container after exit

# Running LTrace in the Container 
The test malware is already in the container. To run the test simulator binary within the container: 

```
ltrace-full samples/test_malware_simulator
```

Running the LTrace will result in two output files: 
* Raw ltrace output: /tmp/ltrace_analysis/ltrace_raw_<timestamp>.txt
* Behavioral analysis: /tmp/ltrace_analysis/ltrace_behavior_<timestamp>.txt

--

