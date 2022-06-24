# Introduction
This repository has the objetive to help to the semi-automation of running models of Simulink since reading the necessary values from external files until saving the simulation results and creating a report. 

# How to use
To use this method, there can be encountered 3 main files: readingCSV.m, script_modelV2.m and save_xls.m. Please make sure that all the files are in the same path and that are part of the active directory of Matlab.

### readingCSV.m

This file is oriented to read a CSV with all the parameters that are going to be used in the iteration process of the Simulink model. To specify the CSV file to be read, change the name of filename with the one of your file. Please make sure that this file is in the same directory of this functions. 

if your CSV file contain headers, this code is going to create automatically the 'variable_names' array with them. If there are not headers, you have to comment the line 'variable_names = opts.VariableNames;' and create manually an array with the headers of the column data. Please make sure to maintain the same name 'variable_names'. 


![readingCSV](https://github.com/Almero01/Simulink_Running_Reporting/blob/main/images/readingCSV.png)


### script_modelV2.m

This file is oriented to run a Simulink model in an iterative way using the previous loaded data and save the results in the workspace. Technically, there you do not have to change the settings. There is only one parameter that can be needed if your CSV file does not contain it and it is the simulation time. The CSV can contain a column with the simulation time for each row of parameters. This column must be named 'time_sim' and it can be the same or a different value for each row. If your file not contain this column and each row of parameters are going to be runned by the same time, uncomment the line '%%time_sim = 1000;' and replace with the time you need. If there is necessary a different time for each row, there must be included in the CSV. 

![](https://github.com/Almero01/Simulink_Running_Reporting/blob/main/images/script.png) 

All the results of each simulation are going to be saved in a structure called 'results_msd'

### save_xls.m

This file is oriented to save all the results of the simulations into a xls file. Technically, if the previous two functions run without problem, this should not have any problem neither. This function does not have optional parameters. 


# Running all together
If the functions are checked and right, you can use, for example, a brief script as 'All_function.m' to run the three function together. 