# Singularity: Recommended for running on a server/HPC
We recommend using Singularity to run this wrapper if you don't have root/privileged access, such as on a HPC or server. This method also works for personal computers that run on linux. (Note that Singularity only runs on Linux natively.  Macs and Windows can run it through a virtual machine)
### Step 1: Make Sure Singularity is Installed 
Contact your HPC or manually install Singularity:
https://docs.sylabs.io/guides/3.0/user-guide/installation.html#install-on-linux 

Check your singularity installation was successful by running:
```
singularity --help
```

### Step 2: Pull Image from DockerHub and Convert into SIF File
We've created a docker image with all of the dependencies for this metabarcoding pipeline already installed.  We will build a Singularity Image File (sif) that we will run the container off of.
```
singularity build {choose name for .sif file} docker://alexandriaim/muri_image:latest
```

### Step 3: Run a Shell within Singularity Container
Use this command to run a shell within the singularity container we just made

```
singularity shell {choose name for .sif file}
```
Now, you've entered a bourne shell within the singularity container with all of the dependencies already installed.  From here, you can run the rest of the metabarcoding pipeline!  To check if you successfully started the singularity container, run:
```
cutadapt -h
```