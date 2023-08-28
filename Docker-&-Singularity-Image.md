# Singularity: Recommended for running on a server/HPC
We recommend using Singularity to run this wrapper if you don't have root/privileged access, such as on a HPC or server. This method also works for personal computers that run on linux. (Note that Singularity only runs on Linux natively.  Macs and Windows can run it through a virtual machine)
### Step 1: Make Sure Singularity is Installed 
Contact your HPC or manually install Singularity:<br>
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

# Docker: Recommended for running on a personal computer
If you cannot install singularity on your computer (Mac or Windows), or have experience using Docker, we suggest running our docker image + mounting the `muri_metabarcoding` directory into that container.  Docker is an extremely effective tool for software deployment, but can have a bit of a learning curve! Below are all of the commands you should need to run the pipeline, but if they aren't clear or you want a deeper understanding of what is happening, here are some resources:

Docker Introduction: <br>
https://docs.docker.com/get-started/overview/

Volumes/Mounting Data onto Docker Containers: <br>
https://docs.docker.com/storage/volumes/ 

Docker for Beginners: <br>
https://towardsdatascience.com/docker-for-absolute-beginners-what-is-docker-and-how-to-use-it-examples-3d3b11efd830

### Step 1: Install Docker
Follow the instructions to install Docker Desktop.  Installing Docker Desktop will install the command line tools (Docker CLI) that you need to run this pipeline.  <a href="https://docs.docker.com/desktop/?_gl=1*pys3ti*_ga*MTgwNjQ4NjY5OS4xNjg5NzE0Nzcy*_ga_XJWPQMJYHQ*MTY5MTYxNTI4NC4xNS4xLjE2OTE2MTUyODUuNTkuMC4w">Link to Docker Desktop</a> 

**Make sure you have opened the Docker Desktop app before moving forward!** To check your installation was successful:
```
docker --help
```

### Step 2: Pull the Docker Image from DockerHub
We've created a docker image with all of the dependencies for this metabarcoding pipeline already installed.  To pull the docker image (similar to pulling a github repository):
```
# for linux
docker pull alexandriaim/muri_image:latest 
# for Macs 
docker pull alexandriaim/muri_image:macV1
```
This docker image should now be saved to your computer.  To check that you successfully pulled the image:
```
docker images
```
This should output a message similar to:
```
REPOSITORY                                 TAG                     IMAGE ID       CREATED       SIZE
alexandriaim/muri_image                    latest                  7a47a74211e2   4 days ago    3.75GB
```

### Step 3: Create the muri_metabarcoding Filesystem
Before we start using our docker image, we must create the muri_metabarcoding filesystem that is necassary for the pipeline (this is step 2 on the repo's README).  We can do this using the `config.sh` script:
```
sh config.sh {path where to create muri_metabarcoding}
```
This will create a directory called muri_metabarcoding in the input directory, and the filesystem will be created inside muri_metabarcoding.
For example, if I wanted to create these files on my desktop, I would run:
```
sh config.sh ~/Desktop/
```

### Step 4: Move Raw Fastq's into raw_fastq and Sample Sheet to metadata
Copy your raw fastq's into the raw_fastq directory.  A command that would do this would look like:

```
cp /path/to/fastqs/* /path/to/muri_metabarcoding/raw_fastqs
```
Then, copy your Miseq Sample Sheet (which is produced after Illumina sequencing) to the metadata file.
```
cp /path/to/SampleSheetUsed.csv /path/to/muri_metabarcoding/metadata
```

### Step 5: Run Docker Image and Mount Your Data
Now, we will use our docker image to create a container with all of our dependencies installed. We will also mount our `muri_metabarcoding` directory and `metabarcoding_QAQC_pipeline` cloned repository into the container, so your data, scripts, and metadata will be accessible:

```
docker run -it -v "{path to muri_metabarcoding}":/muri_metabarcoding -v "{path to metabarcoding_QAQC_pipeline}":/metabarcoding_QAQC_pipeline alexandriaim/muri_image:latest bash
```

**Notice that you will need to input the *abosolute* paths to muri_metabarcoding and metabarcoding_QAQC_pipeline in this command.**  This command will run our docker image as a new container.  The `-it` flag and `bash` command at the end will run an interactive `bash` shell in the container.  The `-v` flags mount the `muri_metabarcoding` directory and `metabarcoding_QAQC_pipeline` cloned repository into the container, with the same directory names.

For example, if I were to run this on my laptop, I would run the command:\
```
docker run -it -v "/Users/alexandriaim/Desktop/muri_metabarcoding":/muri_metabarcoding -v "/Users/alexandriaim/git/metabarcoding_QAQC_pipeline":/metabarcoding_QAQC_pipeline alexandriaim/muri_image:latest bash
```

When you run this command, you should see a screen similar to:
```
root@8986128bd812:/# ls
bin   dev  home  lib    lib64    libx32  metabarcoding_QAQC_pipeline  muri_metabarcoding  proc            root  sbin  sys  usr
boot  etc  init  lib32  libexec  media   mnt                          opt                 rocker_scripts  run   srv   tmp  var
root@8986128bd812:/#
```

### Step 6: Change Directories into metabarcoding_QAQC_pipeline and Run the Pipeline
Change directories into `metabarcoding_QAQC_pipeline`:
```
cd metabarcoding_QAQC_pipeline
```
You can change directories and work in the docker container, similar to your own computer. When you want to exit the docker container, run:
```
exit
```
Now, you can run the rest of the pipeline starting from <a href="https://github.com/MMARINeDNA/metabarcoding_QAQC_pipeline/tree/main#step-4-run-metabarcoding_wrappersh">**Step 4**</a>.