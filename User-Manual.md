## GUI-for-fortran-programs
"GUI-for-Fortran-programs" software allows users to modify parameter values and run Fortran programs with the ease of a click. Here you can generate plots and take important insights from the data. The graphs are fully scalable and you can easily edit the parameters stored in the dat file with the GUI. This manual will help you get familiar with the software.

## Initial Window:

![Initial Window](https://user-images.githubusercontent.com/43175862/100077222-1ba1d800-2e68-11eb-880b-65d6d6812921.png)

Provides 2 options:
1. **Forward Modelling**- To get insights and references from the data, the user can select this mode.
2. **Parameter Estimation**- To estimate parameters from given data, the user can go with this mode.

## Forward Modelling:

![Forwarding Modelling Screen](https://user-images.githubusercontent.com/45865775/99934456-0784aa80-2d84-11eb-82d1-a33102afd2a7.png)

The window provides a list of all the parameters to be used for forwarding modelling, the user can modify the value of a given parameter by changing the value in the corresponding input field.

![Parameters](https://user-images.githubusercontent.com/45865775/99934492-22571f00-2d84-11eb-8d75-40b23dc7f97e.png)

It also provides 3 buttons:

![Buttons](https://user-images.githubusercontent.com/45865775/99934553-516d9080-2d84-11eb-8bfc-3c1c7ce63646.png)

1. **Save Button:** It will save the parameter values which are currently displayed in the table corresponding to each parameter.
2. **Run Button:** To run the executables of the Fortran program.
3. **Plot Button:** This button will plot the concentration vs time graph for different distances with the option to display one at a time to all at a time. The user will also have the choice to view the graph for experimental data, simulated data, and combined data, 

![Sample Graph](https://user-images.githubusercontent.com/45865775/99954310-8ab7f780-2da8-11eb-89be-8382388bdec5.png)

## Parameter Estimation:

![Parameter Estimation](https://user-images.githubusercontent.com/45865775/99951931-d9fc2900-2da4-11eb-9ece-1f8bacb50303.png)

The window provides a list of all the parameters to be used for forwarding modelling, the user can modify the value of a given parameter by changing the value in the corresponding input field.

![Parameters](https://user-images.githubusercontent.com/45865775/99952057-116ad580-2da5-11eb-83c2-ebe84de5e260.png)

At the bottom of the screen there are 3 buttons:

![Screenshot from 2020-11-23 16-02-24](https://user-images.githubusercontent.com/45865775/99952244-568f0780-2da5-11eb-90d2-361173ec08be.png)

1. **Save Button:** It will save the parameter values which are currently displayed in the table corresponding to each parameter.
2. **Plot Button:** This button will plot the concentration vs time graph for different distances with the option to display one at a time to all at a time. The user will also have the choice to view the graph for experimental data, simulated data, and combined data, 

![Sample Graph](https://user-images.githubusercontent.com/45865775/99954582-01ed8b80-2da9-11eb-8324-c19c772a0573.png)


3. **Parameter Estimation Button:** This button will open a new window with 3 options Guess Window, K-L Information Statistics and Optimisation Results.

### Parameter Estimation Window:

![Parameter Estimation Window](https://user-images.githubusercontent.com/45865775/99952486-c1404300-2da5-11eb-835f-a7a4819ae451.png)

There are 3 buttons in the parameter estimation window.

1. **Guess Window Button:** Here the user can make guess about the parameters and save them for later use. 

**NOTE:** Fields are not necessary and unfilled fields will have a default value in guess window.

![Guess Window](https://user-images.githubusercontent.com/45865775/99952913-6e1ac000-2da6-11eb-91e4-9a2bb28be3e5.png)

2. **K-L Information Statistics Button:** This button displays the values of parameters AIC, AICC, BIC, and KIC.

![K-L Information Statistics:](https://user-images.githubusercontent.com/45865775/99953054-a9b58a00-2da6-11eb-861a-4e7d2be5de9a.png)

3. **Optimisation Results Button:** This button displays the values of parameters qf1, qfs, alphaim, alphais and alpha. It displays values with their 95% percent confidence limits. 

![Optimisation Results](https://user-images.githubusercontent.com/45865775/100076401-2c058300-2e67-11eb-9134-a1f6347cb82f.jpeg)

**NOTE:** Only the parameters that were estimated in the guess window will be displayed in the optimization results table.

This was the overview and working of the software. For any queries, you can email us at b18030@students.iitmandi.ac.in