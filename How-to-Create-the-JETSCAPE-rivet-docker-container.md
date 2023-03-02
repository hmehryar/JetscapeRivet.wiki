The default docker container for JETSCAPE does not have all the required dependencies to run rivet and make plots. This documentation demonstrates how to create/run the JETSCAPE docker container and install rivet and its dependencies within the JETSCAPE docker container. If you do not already have docker installed and yourself added as a 'jetscape-user' then please refer to the set-up tutorial from the JETSCAPE summer school 2022: https://github.com/JETSCAPE/SummerSchool2022.

**The remaining documentation will assume you've named your container myJetscapeBeta. If this is not the case, please replace myJetscapeBeta with your selected name, or keep in mind to replace your custom docker name with myJetscapeBeta in the entire tutorial.**

Once you've set up docker you need to initialize the following JETSCAPE container:

`docker run -it -v ~/jetscape-docker:/home/jetscape-user --name myJetscapeBeta -p 8888:8888 --user $(id -u):$(id -g) jetscape/base:v1.8-beta`

Make sure you can open the docker container:

`docker start -ai myJetscapeBeta`

**If the container does not open to `I have no name!@...:~$` then please check that you've installed docker correctly.**

Now that the docker container is working, rivet and it's dependencies must be installed within myJetscapeBeta. The following instructions should install all necessary programs and their dependencies. 

**With the myJetscapeBeta container running in one terminal, open a new terminal and exec into the running container for sudo-access. All these instructions must be excivuted in the new terminal.**

* In the new terminal run `docker exec -it -u 0 myJetscapeBeta bash`. **If you do not see `root@a57eebac1799:~#` then you do not have root privilege and therefore cannot apt-get packages.**

Run the following commands in the exec shell:
* `apt-get update`
* `apt-get install python-dev`
* `wget https://gitlab.com/hepcedar/rivetbootstrap/raw/3.1.6/rivet-bootstrap`
* `chmod +x rivet-bootstrap`
* `./rivet-bootstrap` **This will take ~30 minutes. Please read the following paragraph before executing this line**

This will create an executable `rivet-bootstrap` that will install and build rivet into `$PWD/local` whenever executed:
'./rivet-bootstrap'. If you wish to install rivet in another directory run add the following line, for example to install to ~/software/rivet:
`INSTALL_PREFIX=$HOME/software/rivet MAKE="make -j8" ./rivet-bootstrap`. For more information on installing and building rivet see the installation documentation, https://gitlab.com/hepcedar/rivet/-/blob/release-3-1-x/doc/tutorials/installation.md. 


**Optional**
**Now that rivet has been installed, if you want to make plots later latex needs to be added to the docker container**
To add latex run the following commands within the root-privileged docker container:

* `apt-get update`
* `apt-get install texlive-full`


 
