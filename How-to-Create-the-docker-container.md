The default docker container for JETSCAPE does not have all the required dependencies to run rivet and make plots. This documentation demonstrates how to create the docker container, install rivet and its dependencies within the JETSCAPE docker container. If you do not already have docker installed and yourself added as a 'jetscape-user' than please refer to the set-up tutorial from the JETSCAPE summer school 2022: https://github.com/JETSCAPE/SummerSchool2022.


**Note: The remaining documentation will assume you've named your container myJetscapeBeta. If this is note the case, please replace myJetscapeBeta with your selected name. **

Once you've set up docker you need to initialize the following JETSCAPE container:

`docker run -it -v ~/jetscape-docker:/home/jetscape-user --name myJetscapeBeta -p 8888:8888 --user $(id -u):$(id -g) jetscape/base:v1.8-beta`

Make sure you can open the docker container:

`docker start -ai myJetscapeBeta`

**If the container does not open to I have no name!@...:~$ then please check that you've installed docker correctly.**

Now that the docker container is working, rivet and it's dependencies must be installed within myJetscapeBeta. The following instructions should install all necessary programs and their dependencies. 

**With the myJetscapeBeta container running in one terminal, open a new terminal and exec into the running container for sudo-access**



 
