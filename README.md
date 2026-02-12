OVERVIEW: This tool automates the extraction, cleaning, and analysis of furnace run data from EXP and Eng_Analog_Mean data from a temperature calibra. It takes experimental setup files and raw cRIO data to generate:

Linear Regression Plots: Comparing every thermocouple against the Control TC.

Temperature Profiles: A millimeter-by-millimeter interpolation of the furnace temperature gradient.

PREREQUISITES

Python 3.x

Jupyter Notebook or JupyterLab

Required Libraries: pandas, numpy, matplotlib, ipywidgets

Dropbox Access: You must have the "ENG-MATSGroup" folder synced to your local machine. Note: Ensure the "MATS\cRIO\RunData\Completed" folder is available offline (Smart Sync issues may prevent data loading).

HOW TO USE

Step 1: Experiment Setup (Load EXP)

Click "Browse EXP" and select your experiment configuration CSV.

The CSV must contain these columns: "NI LV Channel", "Shorthand Tag", and "IO Type".

Click "1. Load EXP".

Click "Filter TCs" to remove non-thermocouple channels.

Step 2: Data Retrieval (Load Data)

Enter the Run ID in the text box. Format: YYMMDDXX (e.g., 250911A1)

Click "2. Find & Load Data". The script automatically locates the folder in your Dropbox (handling Lehigh University Dropbox paths automatically).

Step 3: Analysis & Export

Click "3. Extract Data". This aligns the EXP file channels with the massive raw data file. Check the output: It will warn you if specific sensors are missing from the raw data.

Export Plots: Generates a scatter plot for every sensor vs. the Control TC. Saves images to a timestamped folder.

Export Profile: Calculates a linear regression for all sensors at 180 degrees (Top Dead Center). Interpolates the slope (m) and intercept (b) between sensors to create a continuous profile. Generates a lookup table (Matrix) of Temperature vs. Position.

OUTPUT STRUCTURE: All files are saved in a "Temperature Profiles" folder located in the same directory as this notebook.

Temperature Profiles/ RunID_YYMMDD_HHMMSS/ <-- Unique folder for each run session CV1-TC01.png <-- Individual Plot Images CV1-TC02.png RunID_Profile.csv <-- The Final Temperature Matrix

TROUBLESHOOTING

Error: Dropbox folder not found Cause: The script cannot find "Lehigh University Dropbox" or standard "Dropbox" in your User folder. Ensure Dropbox is installed in the default location.

Error: LinAlgError / SVD did not converge Cause: A sensor has constant data (e.g., reading 0.00 C forever) or infinite values. The script attempts to skip these automatically.

Error: Folder not found Cause: Check your Run ID. The script looks for: .../Completed/YY/YYMM/RunID.

Error: Profile CSV is empty Cause: Ensure you have at least two sensors tagged with (180) in your EXP file to allow for interpolation.

PROFILE CALCULATION LOGIC The "Export Profile" feature uses Linear Interpolation of Linear Regressions.

It calculates T = m * T_control + b for every sensor at 180 degrees.

It linearly interpolates the m and b values for every millimeter between physical sensors.

It outputs a matrix where: Rows = Control Setpoint (15 C to 1300 C) Columns = Axial Position (mm)
