
## Known information
* timezone of videos (can also select UTC)
* camera intrinsics from [cameraCalibrator tool](https://www.mathworks.com/help/vision/ref/cameracalibrator-app.html) or in [CIRN format](https://github.com/Coastal-Imaging-Research-Network/CIRN-Quantitative-Coastal-Imaging-Toolbox/wiki/5.-Equation-and-Coordinate-System-Definitions:-Intrinsics) <br/>
If you have both a distorted and undistorted version, know which to use for which flight.
* video file prefix (e.g. all DJI images/videos begin with 'DJI_') - limits files that you pull metadata from to only relevant images/videos (OPTIONAL)
* image/video file extension (set up for image: JPG, PNG and video: MOV, MP4, TS). 
* [exiftool](https://exiftool.org) installed or metadata .csv file ([See below](https://github.com/AthinaLange/UAV_automated_rectification/wiki/Input-Requirements/#metadata))



## Camera Intrinsics
* If camera intrinsics coming straight from cameraCalibrator tool: please save the camera intrinsics or parameter object as `cameraParams`.
* If camera intrinsics coming straight from cameraCalibrator tool and you have a distortion-corrected and a non-distortion-corrected version: please save the camera intrinsics or parameter object as `cameraParams_undistorted` (distortion-corrected) and `cameraParams_distorted` (non-distortion-corrected). This is an option on DJI drones, but might not be relevant to all UAV systems. 
* If coming from the [CIRN intrinsics](https://github.com/Coastal-Imaging-Research-Network/CIRN-Quantitative-Coastal-Imaging-Toolbox/wiki/5.-Equation-and-Coordinate-System-Definitions:-Intrinsics): please save the [1 x 11] array as `intrinsics`.




## File Extension
If image/video file extension something other than JPG, PNG, MOV, MP4 or TS, please add it to the lists in `input_day_flight_data.m`
```
[jpg_id] = find_file_format_id(C, file_format = {'JPG', 'PNG'});
[mov_id] = find_file_format_id(C, file_format = {'MOV', 'MP4', 'TS'});
```
Please submit a pull request or open an issue if you find an additional file extension, to include it in the toolbox. 


## Metadata
Either 
* download and install [exiftool](https://exiftool.org) OR 
* have metadata in .csv file. <br/>
Including a csv file avoids having to install exiftool. 
<br/>
.csv file must be named `YYYYMMDD_Location_Flight#.csv` <br/>
Each image/video file in separate row. <br/>
Requires: FileName, CreateData and Duration headers. <br/>
* FileName must include file extension. <br/>
* CreateDate must be in YYYY:MM:DD HH:MI:SS in timezone you have selected <br/>
* Duration must be in HH:MM:SS for videos and empty for images. <br/>

See below for an [example](https://github.com/AthinaLange/UAV_automated_rectification/blob/main/docs/20201014_SIO_04.csv) of the metadata .csv file. 


![metadata csv file example](https://github.com/AthinaLange/UAV_automated_rectification/blob/main/docs/20201014_SIO_04.png)


