# LargeTimeStepforGeneralizedSemiLagrangian
This is the Python code and CPP code that reproduce the results presented in the manuscript  "A Large-Time-Step Criterion for the Generalized semi-Lagrangian Scheme and Its Use in Correcting the Displacement of Geophysical Fields"

The data will be available at Zenodo.

(To save time, step 1 and step 2 can be skipped.)
(The C++ code is written and executed in Qtcreator.)


1(SKIPPABLE), GENERATE ENSEMBLE MEMBERS           : run ./code/getens_doublevortex_256.py

2(SKIPPABLE), GENERATE THE TRUTH                  : run ./code/gettruth_doublevortex_256.py

3, DATA PREPARATION                               : run ./code/get_dataens.py 
                                                    run ./code/get_dataobs.py 
                                                    run ./code/GSL/transfer_data_to_diffforms.py

4, MORPH USING 4TH-ORDER LAX-WENDROFF:            : run ./code/Euler/exp/get_morphed.py

5, MORPH USING GSL1-f AND GSL1-a                  : execute ./code/GSL/C++code/C++code/main.cpp 

6, GENERATE FIGURES:                              : run ./code/plt_morphed_member4.py 
                                                    run ./code/plt_dnit2.py

7, CHECK CONSERVATION                             : run ./code/calc_conservation.py 


