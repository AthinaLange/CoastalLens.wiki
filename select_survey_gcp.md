[select_survey_gcp.m](https://github.com/AthinaLange/UAV_automated_rectification/blob/main/CODES/helperFunctions/select_survey_gcp.m)

- Ask user if manual selection  of GCPs should start with LiDAR/SfM survey or image. 
- use [select_image_gcp.m](https://github.com/AthinaLange/UAV_automated_rectification/blob/main/CODES/helperFunctions/select_image_gcp.m) to get image GCP
- use [select_pointcloud_gcp.m](https://github.com/AthinaLange/UAV_automated_rectification/blob/main/CODES/helperFunctions/select_pointcloud_gcp.m) to select points from LiDAR/SfM pointclouds. 
- Image gcps can be moved around if necessary.




### Function Dependencies
`load_pointcloud` <br />
`select_image_gcp` <br/>
`select_pointcloud_gcp` <br/>