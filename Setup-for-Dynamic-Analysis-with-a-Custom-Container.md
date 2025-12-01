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
bash linux_malware_analysis_container.sh samples/test_malware_simulator
```

<img width="682" height="472" alt="image" src="https://github.com/user-attachments/assets/1261d96f-6ebc-4f4f-b116-19b311c944b4" />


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

<img width="681" height="515" alt="image" src="https://github.com/user-attachments/assets/2bf3f3d3-d715-4041-8983-0b91bb0bc593" />

### Exporting the output files
Since this is a dynamic analysis of malware, the analysis must occur in a secluded environment. In this case, the analysis was run using LTrace within a container within a VM. 

In order to export the output files of the LTrace to the local VM for examination, we can use the built in `podman cp` command: 

```
podman cp <container_name_or_id>:<container_path> <local_path>
```

<img width="902" height="129" alt="image" src="https://github.com/user-attachments/assets/c0e4d9fc-9933-4f8d-b0f2-99d802ba89a8" />

--

If the container name or ID is unknown, on the local machine hosting the container this will list all running containers:
 
```
podman ps
```

<img width="577" height="147" alt="image" src="https://github.com/user-attachments/assets/507dbf7d-7a60-4052-84ba-b508abd31b04" />





