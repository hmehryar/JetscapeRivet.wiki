
# How to use JETSCAPE for making Rivet Analysis

# How to do Rivet Analysis by Jetscape HepMC output
### This instruction assumes you have a jetscape version on a running last version of jetscape container 
### For doing Rivet analysis you'll need to install Rivet in the jetscape container
1. Start docker container normally: docker start -ai myJetScapeBeta bash
2. Open another terminal
3. Open same docker shell with root access: docker exec -it -u 0 myJetScapeBeta
4. Run the following commands in the exec shell
5. apt-get update
6. apt-get install python-dev
7.  wget https://gitlab.com/hepcedar/rivetbootstrap/raw/3.1.6/rivet-bootstrap
8.   chmod +x rivet-bootstrap
9. ./rivet-bootstrap
