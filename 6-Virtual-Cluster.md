## Motivation: Running Melissa on a Virtual Cluster

We show here how to setup a virtual cluster on your local machine, and how to run 
the Melissa heat example. The  virtual cluster enables you to run various nodes, through Docker containers,
managed by the [OAR batch scheduler](http://oar.imag.fr)  on  your local machine. 

This is a very handy intermediate step to validate your developments without having the burden to 
confront directly with the supercomputer environment. 


## Virtual Cluster Installation

It relies on [OAR-docker](https://oar.imag.fr/wiki:oar-docker). And so far only the OAR batch scheduler is supported. 

Go  into the directory 

```bash
share/melissa/examples/heat_example/study_OAR
```

### Docker Installation

```bash
sudo apt-get install docker.io 
```

Add your user to the docker group:

```bash
sudo usermod -aG docker $USER
```
   
logout/login for  the changes to be activated.

To check the groups your user id is associated to:

```bash
id
```

### Oar-docker Installation

Oar-docker requires Python 3.5 or higher.
To get the correct Python environment we advice to rely on virtualenv:

```bash
virtualenv -p python3.5 env3.5
```

The environment is created in the env3.5 directory.
Activate it. It needs to be executed each time starting a new session - new terminal for instance:

```bash
source env3.5/bin/activate
```

Proceed with Oar-docker installation:

```bash
git clone https://github.com/oar-team/oar-docker.git
cd oar-docker
git checkout dev
pip install -e .
cd ..
```

Now, init a Docker image with a minimal Debian Stretch:

```bash
oardocker init -e stretch
```

The image is initialized in 

```
.oardocker/images
```

As the minimal Debian does not come with some dependencies needed by Melissa, we provide a Melissa
compliant Dockerfile to replace the base Dockerfile of the images.  Copy this file to the base image:

```bash
cp ./scripts/Dockerfile .oardocker/images/base/Dockerfile
```

Now build the image:

```bash
oardocker build
```

Install OAR on the cluster from the web:

```bash
oardocker install http://oar-ftp.imag.fr/oar/2.5/sources/testing/oar-2.5.8+rc5.tar.gz
```

The cluster is ready to run.

## Start the Virtual Cluster

Start a virtual cluster of 3 nodes. You can share the Melissa directory with the host machine to avoid having to download and install melissa everytime you start the cluster: 
 
```bash
oardocker start -n 3  -v ~/path/to/melissa/on/host/machine:/home/docker/melissa
```

Connect to the frontend:

```bash
oardocker connect frontend
```

You are now on the cluster frontend. If you shared the Melissa folder like shown above, you should find it in 

```
/home/docker/melissa
```

## Compile Melissa  for the Virtual Cluster

Go to melissa directory and recompile in specific build and install directories, to avoid  mixing  it with your local host install: 

```bash
cd ~/melissa/Melissa
mkdir build-oardocker
cd build-oardocker
cmake ../source -DBUILD_DOCUMENTATION=OFF -DINSTALL_ZMQ=ON -DCMAKE_INSTALL_PREFIX=/home/docker/melissa/Melissa/install-oardocker
make install
source ../install-oardocker/bin/melissa_set_env.sh
```    

## Compile the Study for the Virtual Cluster


Compile the heat example solver:

```bash
cd /home/docker/melissa/Melissa/install-oardocker/share/melissa/examples/heat_example/
mkdir build
cd build
cmake ../solver
make
make install
cd ..
```    

You are ready to launch a sensitivity analysis !

## Run the Study

Go to the installed heat example directory in the OAR specific directory:

```bash
cd /home/docker/melissa/Melissa/install-oardocker/share/melissa/examples/heat_example/study_OAR
```
and run:

```bash
melissa_launcher -o options.py &
```

To monitor job execution:

```bash
oarstat
```

At the end of the study, the results are in 

```
/home/docker/melissa/Melissa/install-oardocker/share/melissa/examples/heat_example/OAR/STATS
```

## Monitoring tools

You can see the status of your virtual cluster in your favorite web browser using the Monica web service:

```
http://localhost:40080/monika/
```
And the Gantt chart of the jobs using the Drawgantt tool:
```
http://localhost:40080/drawgantt-svg/
```
