# Workflow
Current workflow code: [UAV_rectification_v01_2024.m](https://github.com/AthinaLange/UAV_automated_rectification/blob/main/UAV_rectification_v01_2024.m) < br/>

Within the main script, 4 scripts will be run. These can be run independently from each other, but requires the directories and days to process that are user-specified at the beginning of the main script. The 3 scripts (_extract_images_from_UAV.m_, _run_extrinsics.m_, _get_products.m_) require data that is generated and saved in _input_day_flight_data.m_, and won't execute without the data having been previously saved. 


![Workflow PNG](https://github.com/AthinaLange/UAV_automated_rectification/blob/main/Workflow.png)