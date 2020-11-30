## GUI-For-Fortran-Programs Design Document
**Verison <2.0>**

**Lap Group No. 13**

**23 November,2020**

## Revision History
| Date  | Version | Description |
|--------|--------|--------|
|09/11/2020| 1.0 | Release 1 |
|24/11/2020| 2.0 | Release 2 |

## Introduction
"GUI-for-fortran-programs" software allows users to modify parameters values and run Fortran programs with an ease of a click. Here you can generate plots and take important insights from the data. The graphs are fully scalable and you can easily edit the parameters stored in the dat file with the GUI. 

## System Overview
The purpose of building this software is to get the visual representation of chemical solutions data and estimate parameters from the given data. This can be used by students or faculty for research purposes etc.

## Design Consideration
The software provides the user with two options:<br>
1. **Forward Modelling:** To get necessary insights from the data and visualise it using a scalable graph.

> **Expected Output for Forward Modelling**

The program will generate a plot of time vs. data and display necessary insights. The displayed graph will have features such as custom scaling etc. for better user experience.

2. **Parameter estimation:**  To estimate the values of the parameters from the given data. 

> **Expected Output for Parameter Estimation**

The program will estimate the parameter values and will generate the graph as in forward modelling from the given data.

### Flow Diagram of the software
![Untitled Diagram (4)](https://user-images.githubusercontent.com/45865775/100570002-a87be400-32f5-11eb-8326-4b0ddaeae514.jpg)


### Assumptions and Dependencies

It is assumed the given data files will be in prescribed format and the format will be as per the [Input File Formats Document](https://github.com/tushargoyal22/GUI-for-fortran-programs/wiki/Input-File-Formats)

**Environment**<br>
The implementation will be in Python 3, with Tkinter for the GUI.

**Technologies Used**<br>
1. [Python 3 ](https://www.python.org/download/releases/3.0/)
2. [Tkinter GUI Framework](https://docs.python.org/3/library/tkinter.html)
3. [Pandas library](https://pandas.pydata.org/)
4. [Matplotlib Library](https://matplotlib.org/)
5. [Pillow Library](https://pillow.readthedocs.io/en/stable/)

**System Requirements**<br>
The program will run on Windows PC since the Fortran program executables are expected to be of .exe format.



## References
1. [Sample documentation by Timothy A. Gonsalves](https://students.iitmandi.ac.in/moodle/mod/folder/view.php?id=26353)