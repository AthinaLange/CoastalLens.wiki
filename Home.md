# Welcome to the CoastalLens wiki!

This is based on the [CIRN Qualitative Coastal Imaging Toolbox](https://github.com/Coastal-Imaging-Research-Network/CIRN-Quantitative-Coastal-Imaging-Toolbox). 

Uncrewed aerial vehicles (UAVs) are an important tool for coastal monitoring with their relatively low-cost and rapid deployment capabilities. To generate scientific-grade image products, the UAV images/videos must be stabilized and rectified into world coordinates. Due to the limited stable region of coastal images suitable for control points, the processing of  UAV-obtained videos can be time-consuming and resource-intensive. The CIRN Qualitative Coastal Imagining Toolbox provided a first-of-its-kind open-sourced code for rectifying these coastal UAV videos. Limitations of the toolbox, however, prompted the development of CoastalLens with an efficient data input procedure, providing capabilities to obtain drone position (extrinsics) from LiDAR surveys, and using a feature detection and matching algorithm to stabilize the video prior to rectification. This framework reduces the amount of human oversight, now only required during the data input processes. Removing the dependency on threshold stability control points can also result in less time in the field. We hope this framework will allow for more efficient processing of the ever-increasing coastal UAV datasets. 


CoastalLens is set up as 4 scripts (with an optional 5th script) run sequentially from a main code (`UAV_rectification`). This allows users to execute parts or all of the full framework as is useful in their workflow. `input_day_flight_data` returns all the user-specified required input data. The user is required to input data for each day and flight to process. This code requires user input about the video timezone, camera intrinsics, the Products to be generated (e.g. Grid/Rectified Image, xTransect or yTransect), and the ground control points to determine the camera world position (via GPS points or pointcloud). Users can load in pre-set values for the relevant day-specific information from a configuration file. This is useful if similar UAV missions are flown repeatedly at the same location. `extract_images_from_UAV` extracts images from the video files at the specified frame rates. This is done via a system command to the ffmpeg command line tool. 
`run_extrinsics` returns the 2D projective transformation of the image to improve image stabilization through flight. A feature detection and matching algorithm is applied to obtain the projective transformation of subsequent images. An optional mask (defined in input_day_flight_data) is applied to all images to reduce processing time of the feature detection algorithm. By default, the algorithm chooses scale invariant feature transform (SIFT) features, but a number of other features are allowed. The unique pairs of matching features in subsequent images are used to estimate the 2D geometric transformation that maps the most matching features using the M-estimator sample consensus (MSAC) algorithm to best exclude outliers (this helps avoid any bad matched features).  The use of projective transformations allows for good estimates to be obtained even in cases of large azimuthal drift of the UAV. 
`get_products` obtains the image pixels corresponding to the world coordinates of the previously defined Products. These image pixels are extracted from every image frame after the appropriate projective transformation is applied. `save_products` is an optional code to save the products as png’s.


# Workflow
Main entry point script: [UAV_rectification.m](https://github.com/AthinaLange/UAV_automated_rectification/blob/main/UAV_rectification.m)

Within the main script, 4 scripts will be run.  <br/>
These can be run independently from each other, but requires the directories and days to process that are user-specified at the beginning of the main script. Other scripts (`run_extrinsics.m`, `get_products.m`) require data that is generated and saved in `input_day_flight_data.m`, and won't execute without the data having been previously saved.  <br/>

`save_products.m` will save all the generated data products (rectified images, timestacks, etc) as png's and is an optional code. 

## Demo / Getting Started
'UAV_rectification_DEMO.m' runs a demo version of the code and can also be used to compare the new algorithm versus the CIRN Stability Control Points method. This method requires stability control points to be visible within the field of view. 

Data to test the code is provided in the DATA folder and the video can be downloaded [here](https://drive.google.com/file/d/1Qk1q1i75eXTYNB92fwHlcD6Yg7p0FV_W/view?usp=drive_link) (716MB). Save this video in DATA/20211215_Torrey/Flight_04/.

Here is the input information required for the DEMO version. We recommend making a similar table to keep track of all the necessary information for your own drone flights.  <br/>

Flight information: 
![Example_input_file](https://github.com/AthinaLange/CoastalLens/blob/main/docs/Flight_info_sheet.png)

Origin information:
![Example_origin_file](https://github.com/AthinaLange/CoastalLens/blob/main/docs/Origin_Info_sheet.png)

Products information:
![Example_products_file](https://github.com/AthinaLange/CoastalLens/blob/main/docs/Products_Info_sheet.png)


User prompts/direction is printed in the Command Window. 

## Data Input
More information is given [here](https://github.com/AthinaLange/CoastalLens/wiki/Input-Requirements/).


* timezone of videos (can also select UTC)
* camera intrinsics from [cameraCalibrator tool](https://www.mathworks.com/help/vision/ref/cameracalibrator-app.html) or in [CIRN format](https://github.com/Coastal-Imaging-Research-Network/CIRN-Quantitative-Coastal-Imaging-Toolbox/wiki/5.-Equation-and-Coordinate-System-Definitions:-Intrinsics) <br/>
If you have both a distorted and undistorted version, know which to use for which flight.
* Products you want to generate ([More info](https://github.com/AthinaLange/CoastalLens/wiki/Input-Requirements/#Products))
    * origin latitude, longitude and shorenormal angle (deg CW from North)
* [exiftool](https://exiftool.org) installed or metadata .csv file ([More info](https://github.com/AthinaLange/CoastalLens/wiki/Input-Requirements/#metadata))
* Ground control point (GCP) coordinates you want to use (minimum 4) ([More info](https://github.com/AthinaLange/CoastalLens/wiki/Input-Requirements/#GCP))

Rectified images can be generated with a 'Grid' product.

## Data Output
<table>
<colgroup>
<col width="17%" />
<col width="17%" />
<col width="66%" />
</colgroup>
  
<thead>
<tr class="header">
<th>Variable</th>
<th> Fields </th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><code>R</code> (structure)</td>
<td> </td>
<td>extrinsics & intrinsics information (stored in *_IOEO_*Hz.mat) </td>
</tr>
<tr class="even"><td> </td>
<td><code>intrinsics</code>(cameraIntrinsics)</td>
<td> camera intrinsic as calibrated in the cameraCalibrator tool</td>
</tr>
<tr class="even"><td> </td>
<td><code>I</code> (uint8 image)</td>
<td> undistorted initial frame </td>
</tr>
<tr class="odd"><td> </td>
<td><code>image_gcp</code> (double)</td>
<td>[n x 2] ground control location in inital frame </td>
</tr>
<tr class="even"><td> </td>
<td><code>world_gcp</code> (double)</td>
<td>[n x 3] ground control location in world coordinate frame (x,y,z) </td>
</tr>
<tr class="even"><td> </td>
<td><code>worldPose</code>(rigidtform3d)</td>
<td>orientation and location of camera in world coordinates, based off ground control location (pose, not extrinsic)</td>
</tr>
<tr class="odd"><td> </td>
<td><code>mask</code>(logical)</td>
<td> mask over ocean region (same dimension as I) - used to speed up computational time (optional) </td>
</tr>
<tr class="odd"><td> </td>
<td><code>feature_method</code>(string)</td>
<td> feature type to use in feature detection algorithm (default: `SIFT`, must be `SIFT`, `SURF`, `BRISK`, `ORB`, `KAZE`)</td>
</tr>
<tr class="odd"><td> </td><td><code>frameRate</code>(double)</td>
<td> frame rate of extrinsics (Hz)</td></tr>
<tr class="odd"><td> </td>
<td><code>extrinsics_2d</code>(projtform2d)</td>
<td> [1 x m] 2d projective transformation of m images. </td>
</tr>

  
<tr class="odd">
<td><code>Products</code>(structure)</td> <td> </td>
<td>Data Products (stored in *_Products.mat)</td>
</tr>
<tr class="even"><td> </td><td><code>productType</code>(string)</td>
<td> 'cBathy' , 'Timestack', 'yTransect'</td></tr>

<tr class="odd"><td> </td><td><code>type</code> (string)</td>
<td> 'Grid', 'xTransect', 'yTransect' </td></tr>

<tr class="even"><td> </td><td><code>frameRate</code> (double) </td>
<td> frame rate of product (Hz) </td></tr>

<tr class="odd"><td> </td><td><code>lat</code> (double)</td>
<td> latitude of origin grid </td></tr>

<tr class="even"><td> </td><td><code>lon</code> (double)</td>
<td> longitude of origin grid </td></tr>

<tr class="odd"><td> </td><td><code>angle</code> (double)</td>
<td> shorenormal angle of origin grid (deg CW from North) </td></tr>

<tr class="odd"><td> </td><td><code>xlim / ylim</code> (double)</td>
<td>cross-/along-shore limits (+ is offshore of origin / right of origin looking offshore) (m)</td></tr>

<tr class="even"><td> </td><td><code>dx/dy</code> (double)</td>
<td> Cross-/along-shore resolution (m) </td></tr>

<tr class="odd"><td> </td><td><code>x / y</code> (double) </td>
<td> Cross-/along-shore distance from origin (m). Used for transects. </td></tr>

<tr class="even"><td> </td><td><code>z</code> (double)</td>
<td> Elevation (m in standard reference frame). Can be NaN (will be projected to 0) or DEM. </td></tr>

<tr class="even"><td> </td><td><code>tide</code> (double)</td>
<td> Tide level (m in standard reference frame). </td></tr>

<tr class="even"><td> </td><td><code>t</code> (datetime array)</td>
<td> [1 x m] datetime of images at given extraction rate in UTC. </td></tr>

<tr class="odd"><td> </td><td><code>localX / localY / localZ</code> (double)</td>
<td> X,Y,Z coordinates of data product in local reference frame (m) </td></tr>

<tr class="odd"><td> </td><td><code>Eastings / Northings </code> (double)</td>
<td> Eastings and Northings coordinates of data product (m) </td></tr>

<tr class="even"><td> </td><td><code>Irgb_2d</code> (uint8 image)</td>
<td> [m x y_length x x_length x 3] timeseries of pixels extracted according to dimensions of xlim and ylim</td></tr>

</tbody>
</table>