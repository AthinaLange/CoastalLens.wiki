
## Required Input Information
* timezone of videos (can also select UTC)
* camera intrinsics from [cameraCalibrator tool](https://www.mathworks.com/help/vision/ref/cameracalibrator-app.html) or in [CIRN format](https://github.com/Coastal-Imaging-Research-Network/CIRN-Quantitative-Coastal-Imaging-Toolbox/wiki/5.-Equation-and-Coordinate-System-Definitions:-Intrinsics) <br/>
If you have both a distorted and undistorted version, know which to use for which flight.
* Products you want to generate ([See below](https://github.com/AthinaLange/UAV_automated_rectification/wiki/Input-Requirements/#Products))
    * origin latitude, longitude and shorenormal angle (deg CW from North)
* [exiftool](https://exiftool.org) installed or metadata .csv file ([See below](https://github.com/AthinaLange/UAV_automated_rectification/wiki/Input-Requirements/#metadata))
* Ground control point (GCP) coordinates you want to use  ([See below](https://github.com/AthinaLange/UAV_automated_rectification/wiki/Input-Requirements/#GCP))

### Optional Input Information
* video file prefix (e.g. all DJI images/videos begin with 'DJI_') - limits files that you pull metadata from to only relevant images/videos 
* image/video file extension (if different from image: JPG, PNG and video: MOV, MP4, TS). 
* Feature type method - [[`SIFT`](https://www.mathworks.com/help/vision/ref/siftpoints.html)] (recommended), [[`SURF`](https://www.mathworks.com/help/vision/ref/surfpoints.html)], [[`BRISK`](https://www.mathworks.com/help/vision/ref/briskpoints.html)], [[`ORB`](https://www.mathworks.com/help/vision/ref/orbpoints.html)], [[`KAZE`](https://www.mathworks.com/help/vision/ref/kazepoints.html)]

Here is the input information required for the DEMO version. We recommend setting up some sort of table to keep track of all the relevant information for every drone flight you do. <br/>
Flight information: 
![Example_input_file](https://github.com/AthinaLange/UAV_automated_rectification/blob/main/docs/Flight_info_sheet.png)

Origin information:
![Example_origin_file](https://github.com/AthinaLange/UAV_automated_rectification/blob/main/docs/Origin_Info_sheet.png)

Products information:
![Example_products_file](https://github.com/AthinaLange/UAV_automated_rectification/blob/main/docs/Products_Info_sheet.png)
***


## Camera Intrinsics
* If camera intrinsics coming straight from cameraCalibrator tool: please save the camera intrinsics or parameter object as `cameraParams`.
* If camera intrinsics coming straight from cameraCalibrator tool and you have a distortion-corrected and a non-distortion-corrected version: please save the camera intrinsics or parameter object as `cameraParams_undistorted` (distortion-corrected) and `cameraParams_distorted` (non-distortion-corrected). This is an option on DJI drones, but might not be relevant to all UAV systems. 
* If coming from the [CIRN intrinsics](https://github.com/Coastal-Imaging-Research-Network/CIRN-Quantitative-Coastal-Imaging-Toolbox/wiki/5.-Equation-and-Coordinate-System-Definitions:-Intrinsics): please save the [1 x 11] array as `intrinsics`.

## Products
Constructing the domain for cBathy-type grids, xTransects and yTransects. <br/>

**Requires**: 
* origin latitude (decimal degrees < 90), 
* origin longitude (decimal degrees < 180) and 
* origin shorenormal angle (degrees CW from North, between 0 and 360) 
* frame rate for each product. Can extract multiple of the same products at different frame rates. 
* tide level

[Grid](https://github.com/AthinaLange/UAV_automated_rectification/wiki/define_grid):
* Cross-/Along-shore Extent (m)
* Cross-/Along-shore Resolution (m)
* z elevation - can be empty or DEM (future) (double array)

[xTransect](https://github.com/AthinaLange/UAV_automated_rectification/wiki/define_xtransect):
* Cross-shore Extent (m)
* Along-shore Locations of transects (m from origin)
* Cross-shore Resolution (m)
* z elevation - can be empty or DEM (future) (double array)

[yTransect](https://github.com/AthinaLange/UAV_automated_rectification/wiki/define_ytransect):
* Along-shore Extent (m)
* Cross-shore Locations of transects (m from origin)
* Along-shore Resolution (m)
* z elevation - can be empty or DEM (future) (double array)


<br/>

Product coordinates are projected into image in `input_day_flight_data` and user is allowed to correct if inaccurate. <br/>

If no points projected onto image, 
* R.worldPose might not have found a solution because the image was not undistorted -> go back and assess the camera intrinsics. 
* R.worldPose might not have found a solution because not enough correspondence points were found ->go back and select more/different GCP's. 
* Origin grid definition and GCP coordinate system might not match. 
* Origin shorenormal angle might be incorrect

## Metadata
Either 
* download and install [exiftool](https://exiftool.org) OR 
* have metadata in .csv file. <br/>

Including a csv file avoids having to install exiftool. <br/>

.csv file must be named `YYYYMMDD_Location_Flight#.csv` <br/>
Each image/video file in separate row. <br/>
Requires: FileName, CreateData and Duration headers. <br/>
* FileName must include file extension. <br/>
* CreateDate must be in YYYY:MM:DD HH:MI:SS in timezone you have selected <br/>
* Duration must be in HH:MM:SS for videos and empty for images. <br/>

See below for an [example](https://github.com/AthinaLange/UAV_automated_rectification/blob/main/DATA/20211215_Torrey/Flight_04/Processed_data/20211215_Torrey_Flight_04.csv) of the metadata .csv file. 

![metadata csv file example](https://github.com/AthinaLange/UAV_automated_rectification/blob/main/docs/get_metadata_csv_example.png)


## GCP
In order to obtain the inital position and orientation of the camera (worldPose), we use the correspondance between 3D world coordinates to their 2D image coordinate counterpart. [`estworldpose`](https://www.mathworks.com/help/vision/ref/estworldpose.html)  solves the perspective-n-point (PnP) proble using the perspective-three-point (P3P) algorithm. <br/>
This algorithm requires at least 4 known points. <br/>

Currently, there are 2 ways to obtain the 3D-2D correspondence points:
* from a pointcloud, e.g. a LiDAR or Structure-from-Motion (SfM) survey
* from points within the field of view that have known GPS coordinates.  <br/>

All coordinates must be in the same coordinate reference frame as the defined origin used in `Products`.

### LiDAR/SfM
Pointclouds can be used to obtain the world coordinates of specific points in the field of view. <br/>
These pointclouds must be a `.las` file format and can either be a locally-done survey or can be obtained from the [NOAA: Data Access Viewer](https://coast.noaa.gov/dataviewer/#/lidar/search/). <br/>

If using the NOAA: Data Access Viewer, use the draw tool (top left) to select the extent of the LiDAR survey you want to use. Please select the latest Lidar survey and click 'Add to Cart'. <br/>

Your data can have multiple output formats: 
* Change projection to UTM (or State Plane).
* Change to relevant datum (recommend: NAVD83 for horizontal and NAVD88 for vertical) and in units of meters.
* **Output Product: `Point`**
* **Output Format: `Points - LAS`**
* Data Class: (recommend: `All` - this will include pier, cliffs, vegetation, etc.)

See example below:

<img src="https://github.com/AthinaLange/UAV_automated_rectification/blob/main/docs/NOAA_LIDAR_outputs.png" width="500">

You will receive an email where you can download the `.las` file and save it to your `DATA` folder. 

### GPS coordinates in text file
These points can be targets that have been GPS'd in the field (same as the GCP points in the [CIRN QCIT](https://github.com/Coastal-Imaging-Research-Network/CIRN-Quantitative-Coastal-Imaging-Toolbox/wiki/3.-Script-Descriptions:-B_gcpSelection)) OR known buildings/objects that are fixed and have GPS'd before. <br/>
GCP world coordinates can be obtained from a comma-separated text file (example saved as [`GCP_coordinates.txt`](https://github.com/AthinaLange/UAV_automated_rectification/blob/main/DATA/20211215_Torrey/GCP_coordinates.txt)) and user-selection. <br/>
1. User selects the .txt file where coordinates are stored. 
2. User selects the GCP coordinates that were chosen. 

GCP coordinates must be given as #, Eastings, Northings, Elevation. <br/>
When selecting GCP in the image, please do it in sequential order of the text file (e.g click GCP in order # 1,4,6,7, not in order # 1,7,6,4)

<img src="https://github.com/AthinaLange/UAV_automated_rectification/blob/main/docs/select_target_gcp_example.png" width="1000">


### MATLAB v2022a or lower
We use the recommended [`estworldpose`](https://www.mathworks.com/help/vision/ref/estworldpose.html) function which requires MATLAB 2022b or higher.
If you are using an older version of MATLAB, you can use the alternative [`estimateWorldCameraPose`](https://www.mathworks.com/help/vision/ref/estimateworldcamerapose.html). All lines (3 places) that reference `estworldpose` in `input_day_flight_data.m` should go from
```
worldPose = estworldpose(image_gcp,world_gcp, R.intrinsics);
```
to 
```
[worldOrientation,worldLocation] = estimateWorldCameraPose(image_gcp, world_gcp, R.intrinsics);
worldPose = rigid3d(worldOrientation, worldLocation);
```
## File Extension
If image/video file extension something other than JPG, PNG, MOV, MP4 or TS, please add it to the lists in `input_day_flight_data.m`
```
[jpg_id] = find_file_format_id(C, file_format = {'JPG', 'PNG'});
[mov_id] = find_file_format_id(C, file_format = {'MOV', 'MP4', 'TS'});
```
Please submit a pull request or open an issue if you find an additional file extension, to include it in the toolbox. 
