## GUI-for-fortran-programs
"GUI-for-Fortran-programs" software allows users to modify parameter values and run Fortran programs with the ease of a click. Here you can generate plots and take important insights from the data. The graphs are fully scalable and you can easily edit the parameters stored in the dat file with the GUI. This manual will help you get familiar with the software.

## Initial Window:

![Initial Window](https://user-images.githubusercontent.com/43175862/100077222-1ba1d800-2e68-11eb-880b-65d6d6812921.png)

Provides 2 options:
1. **Forward Modelling**- To get insights and references from the data, the user can select this mode.
2. **Parameter Estimation**- To estimate parameters from given data, the user can go with this mode.

## Forward Modelling:

![Forwarding Modelling Screen](https://user-images.githubusercontent.com/45865775/100570560-0a891900-32f7-11eb-8121-b91d24e4b804.png)

The window provides a list of different buttons which will open a window for the corresponding model parameters to be used for forwarding modeling, the user can modify the value of a given parameter by changing the value in the corresponding input field.
It also provides upload experimental data, plot, and run buttons. Functions of each button are defined below-

1. **Equilibrium service transport model button:** 

![Eq](https://user-images.githubusercontent.com/43175862/100547158-35d61e80-328b-11eb-8524-c0cdfb43d487.png)

2. **Dual Porosity Single Permeability model button:** 

![Screenshot from 2020-11-29 21-05-57](https://user-images.githubusercontent.com/45865775/100546311-b5152380-3286-11eb-8ebe-f09c00884b88.png)

3. **Dual Porosity Single Permeability two-site model button:** 

![picture](https://user-images.githubusercontent.com/43175862/100547026-9fa1f880-328a-11eb-93ff-583ae152677f.png)

4. **Single Porosity Dual Permeability two-site model button:** 

![Screenshot from 2020-11-29 21-06-51](https://user-images.githubusercontent.com/45865775/100546328-d413b580-3286-11eb-998a-6acc45e77068.png)

5. **Triple Porosity Dual Permeability three-site model button:** 

![Screenshot from 2020-11-29 21-07-32](https://user-images.githubusercontent.com/45865775/100546343-eee62a00-3286-11eb-8949-ca9de90bccd1.png)

**Note:** The buttons in 1-5 will save the parameter values which are currently displayed in the table corresponding to each parameter.

5. **Upload Experimental Data Button:** This button will window to select files for uploading experimental data, 

![Screenshot from 2020-11-30 10-33-10](https://user-images.githubusercontent.com/45865775/100570756-808d8000-32f7-11eb-8145-3da10a90c4cd.png)

6. **Plot Button:** This button will plot the concentration vs time graph for different distances with the option to display one at a time to all at a time. The user will also have the choice to view the graph for experimental data, simulated data, and combined data, 

![Sample Graph](https://user-images.githubusercontent.com/45865775/99954310-8ab7f780-2da8-11eb-89be-8382388bdec5.png)

8. **Run Button:** To run the executables of the Fortran program.

## Parameter Estimation:

![Screenshot from 2020-11-30 10-32-59](https://user-images.githubusercontent.com/45865775/100570853-ba5e8680-32f7-11eb-8621-34c228766474.png)

The window provides a list of different buttons which will open a window for the corresponding model parameters to be used for forwarding modeling, the user can modify the value of a given parameter by changing the value in the corresponding input field.
It also provides upload experimental data and estimate parameter button. Functions of each button are defined below-

1. **Equilibrium service transport model button:** 

2. **Dual Porosity Single Permeability model button:** 

3. **Dual Porosity Single Permeability two-site model button:** 

4. **Single Porosity Dual Permeability two-site model button:** 

5. **Triple Porosity Dual Permeability three-site model button:** 

**Note:** The buttons in 1-5 will save the parameter values which are currently displayed in the table corresponding to each parameter.

6. **Upload Experimental Data Button:** This button will window to select files for uploading experimental data, 

![Screenshot from 2020-11-30 10-33-10](https://user-images.githubusercontent.com/45865775/100570756-808d8000-32f7-11eb-8145-3da10a90c4cd.png)

7. **Parameter Estimation Button:** This button will open a new window with 3 options Guess Window, K-L Information Statistics and Optimisation Results and plot button.

There are 4 buttons in the parameter estimation window.

1. **Guess Window Button:** Here the user can make guess about the parameters and save them for later use. 

**NOTE:** Fields are not necessary and unfilled fields will have a default value in guess window.

![Guess Window](https://user-images.githubusercontent.com/45865775/99952913-6e1ac000-2da6-11eb-91e4-9a2bb28be3e5.png)

2. **K-L Information Statistics Button:** This button displays the values of parameters AIC, AICC, BIC, and KIC.

![K-L Information Statistics:](https://user-images.githubusercontent.com/45865775/99953054-a9b58a00-2da6-11eb-861a-4e7d2be5de9a.png)

3. **Optimisation Results Button:** This button displays the values of parameters qf1, qfs, alphaim, alphais and alpha. It displays values with their 95% percent confidence limits. 

![Optimisation Results](https://user-images.githubusercontent.com/45865775/100076401-2c058300-2e67-11eb-9134-a1f6347cb82f.jpeg)

**NOTE:** Only the parameters that were estimated in the guess window will be displayed in the optimization results table.

4. **Plot Button:** This button will plot the concentration vs time graph for different distances with the option to display one at a time to all at a time. The user will also have the choice to view the graph for experimental data, simulated data, and combined data,

![Screenshot from 2020-11-29 21-14-53](https://user-images.githubusercontent.com/45865775/100546552-fd811100-3287-11eb-959a-db8f1bf18aec.png)

This was the overview and working of the software. For any queries, you can email us at b18030@students.iitmandi.ac.in