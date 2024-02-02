# Welcome to the UAV Automated Rectification Toolbox wiki!

This is based on the [CIRN Qualitative Coastal Imaging Toolbox](https://github.com/Coastal-Imaging-Research-Network/CIRN-Quantitative-Coastal-Imaging-Toolbox). 

# Workflow
Current workflow code: [UAV_rectification_v01_2024.m](https://github.com/AthinaLange/UAV_automated_rectification/blob/main/UAV_rectification_v01_2024.m)

Within the main script, 4 scripts will be run. These can be run independently from each other, but requires the directories and days to process that are user-specified at the beginning of the main script. Other scripts (_run_extrinsics.m_, _get_products.m_) require data that is generated and saved in _input_day_flight_data.m_, and won't execute without the data having been previously saved. 


![Workflow PNG](https://github.com/AthinaLange/UAV_automated_rectification/blob/main/Workflow.png)