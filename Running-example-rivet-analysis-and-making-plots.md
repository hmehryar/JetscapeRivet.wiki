Once you've created the JETSCAPE+rivet docker container, the next step is to produce a HEPMC3 output from JETSCAPE to feed into the rivet analysis. There is a example analysis directory called `jetscape-rivet-example` which contains 3 files:

1. _JetScapeTest.cc_ **Main cc file which fills example histograms.**
2. _JetScapeTest.info_ **Mock info file which in theory should tell the user what the .cc file does and which dataset it runs over.**
3. _RunAnalysis.sh_ **Runs stand alone analysis once there is a HEPMC3 file to feed in. You might not need this but is included to provide an example for future uses.**

 