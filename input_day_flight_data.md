`input_day_flight_data` returns all user-specified required input data for CoastalLens. 

Requires user input for each day and flight to process. This code requires user input about the video timezone, camera intrinsics, the Products to be generated (e.g. Grid/Rectified Image, xTransect or yTransect), and the ground control points to determine the camera world position (via GPS points or pointcloud). User can load in pre-set values for the day relevant information from a configuration file (see 1st table in [Returns](https://github.com/AthinaLange/CoastalLens/wiki/input_day_flight_data#returns) for required information). This is useful if similar UAV missions are flown repeatedly at the same location. The `R` structure (2nd table) must still be completed for every flight. 

### Potential Errors
The worldPose estimation from GCPs might require a few attempts to obtain the optimal distribution of GCPs required.

## Description
### Inputs
<table>
<colgroup><col width="20%" /><col width="80%" /></colgroup>
<thead><tr class="header"><th>Variable</th><th>Description</th></tr></thead>
<tbody>

<tr class="odd"><td><code>global_dir</code> (string)</td>
<td> global directory - where CODES and (typically) DATA  are located. </td></tr>

<tr class="odd"><td><code>day_files</code> (structure)</td>
<td> folders of the days to process - requires day_files.folder and day_files.name </td></tr>

</tbody>
</table>

### Returns
Returned for every day (stored in `day_config_file.mat`) - this data can also be loaded in as a configuration file:
<table>
<colgroup><col width="20%" /><col width="20%" /><col width="60%" /></colgroup>
  
<thead><tr class="header"><th>Variable</th><th> Fields </th><th>Description</th></tr></thead>
<body>

<tr class="odd"><td><code>cameraParams*</code> (cameraIntrinsics)</td><td> </td>
<td>camera intrinsics as calibrated in the cameraCalibrator tool</td></tr>

<tr class="odd"><td><code>extract_Hz</code> (double)</td><td> </td>
<td>extraction frame rate (Hz) - obtained from Products</td></tr>

<tr class="odd"><td><code>flights</code> (structure)</td>
<td> </td><td>folders of the flights to process - requires flights.folder and flights.name</td></tr>

<tr class="odd"><td><code>drone_type</code> (string)</td>
<td> </td><td>drone type (e.g. DJI) - used for file prefix </td></tr>

<tr class="odd"><td><code>tz</code> (string)</td>
<td> </td><td>user-selected Internet Assigned Numbers Authority (IANA) time zone accepted by the datetime function</td></tr>

<tr class="odd">
<td><code>Products</code>(structure)</td> <td> </td>
<td>Data Products</td>

<tr class="odd"><td> </td><td><code>productType</code> (string)</td>
<td> 'cBathy', 'Timestack', 'yTransect' </td></tr>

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
<td> Elevation (m in standard reference frame). Can be NaN (will be projected to 0)or DEM. </td></tr>

<tr class="even"><td> </td><td><code>tide</code> (double)</td>
<td> Tide level (m in standard reference frame). </td></tr>

</tbody>
</table>

Returned for every flight (stored in `*_IOEO.mat`):
<table>
<colgroup><col width="20%" /><col width="20%" /><col width="60%" /></colgroup>
  
<thead><tr class="header"><th>Variable</th><th> Fields </th><th>Description</th></tr></thead>
<body>

<tr class="odd"><td><code>R</code> (structure)</td>
<td> </td><td>extrinsics & intrinsics information </td></tr>

<tr class="even"><td> </td><td><code>intrinsics</code>(cameraIntrinsics)</td>
<td> camera intrinsic as calibrated in the cameraCalibrator tool</td></tr>

<tr class="even"><td> </td><td><code>I</code> (uint8 image)</td>
<td> undistorted initial frame </td></tr>

<tr class="odd"><td> </td><td><code>image_gcp</code> (double)</td>
<td>[n x 2] ground control location in inital frame </td></tr>

<tr class="even"><td> </td><td><code>world_gcp</code> (double)</td>
<td>[n x 3] ground control location in world coordinate frame (x,y,z) </td></tr>

<tr class="even"><td> </td><td><code>worldPose</code>(rigidtform3d)</td>
<td>orientation and location of camera in world coordinates, based off ground control location (pose, not extrinsic)</td></tr>

<tr class="odd"><td> </td><td><code>mask</code>(logical)</td>
<td> mask over ocean region (same dimension as I) - used to speed up computational time (optional) </td></tr>

<tr class="odd"><td> </td><td><code>feature_method</code>(string)</td>
<td> feature type to use in feature detection algorithm (default: `SIFT`, must be `SIFT`, `SURF`, `BRISK`, `ORB`, `KAZE`)</td></tr>

</tbody>
</table>


### Function Dependencies
`select_timezone` <br/>
`user_input_products` <br/>
`get_metadata` <br/>
`find_file_format_id` <br/>
`select_survey_gcp` <br/>
`select_image_gcp` <br/>
`select_target_gcp` <br/>
`define_ocean_mask` <br/>
`apply_binary_mask` <br/>
`plot_grid` <br/>
`define_grid` <br/>
`plot_xtransect` <br/>
`define_xtransect` <br/>
`plot_transect` <br/>
`define_ytransect` <br/>

## Example 1
Here is the input information required for the DEMO version. We recommend making a similar table to keep track of all the necessary information for your own drone flights.  <br/>

Flight information: 
![Example_input_file](https://github.com/AthinaLange/CoastalLens/blob/main/docs/Flight_info_sheet.png)

Origin information:
![Example_origin_file](https://github.com/AthinaLange/CoastalLens/blob/main/docs/Origin_Info_sheet.png)

Products information:
![Example_products_file](https://github.com/AthinaLange/CoastalLens/blob/main/docs/Products_Info_sheet.png)

## Citation Info 
github.com/AthinaLange/CoastalLens <br/>
Jan 2024; 