`get_products` returns extracted image pixel for coordinates of Products and saves Timex, Brightest and Darkest image products.

The image pixels corresponding to the Products points are obtained. These image pixels are extracted from every image frame after the appropriate projective transformation is applied.

## Description
### Inputs
<table>
<colgroup><col width="20%" /><col width="20%" /><col width="60%" /></colgroup>
<thead><tr class="header"><th>Variable</th><th> Field </th><th>Description</th></tr></thead>
<tbody>

<tr class="odd"><td><code>global_dir</code> (string)</td><td> </td>
<td> global directory - where CODES and (typically) DATA  are located. </td></tr>

<tr class="odd"><td><code>day_files</code> (structure)</td><td> </td>
<td> folders of the days to process - requires day_files.folder and day_files.name </td></tr>

<tr class="odd"><td><code>flights</code> (structure)</td><td> </td>
<td> folders of the flights to process - requires flights.folder and flights.name </td></tr>

<tr class="odd"><td><code>extract_Hz</code> (double)</td><td> </td>
<td> extraction frame rate (Hz) - obtained from Products</td></tr>


<tr class="even"><td> </td>
<td><code>intrinsics</code>(cameraIntrinsics)</td>
<td> camera intrinsic as calibrated in the cameraCalibrator tool</td>
</tr>
<tr class="even"><td> </td>
<td><code>worldPose</code>(rigidtform3d)</td>
<td>orientation and location of camera in world coordinates, based off ground control location (pose, not extrinsic)</td>
</tr>

<tr class="odd"><td> </td><td><code>t</code>(datetime array)</td>
<td> [1 x m] datetime of images at various extraction rates in UTC </td></tr>
<tr class="odd"><td> </td>
<td><code>extrinsics_2d</code>(projtform2d)</td>
<td> [1 x m] 2d projective transformation of m images (with respect to 1st frame). </td>
</tr>

  
<tr class="odd">
<td><code>Products</code> (structure)</td><td> </td>
<td>Single Products object. All necessary variables given in <code>define_grid</code>, <code>define_xtransect</code> or <code>define_ytransect</code>.</td>
</tr>

<tr class="odd"><td> </td><td><code>type</code> (string)</td>
<td> 'Grid', 'xTransect', 'yTransect' </td></tr>

<tr class="odd"><td> </td><td><code>frameRate</code> (double)</td>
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
</tbody>
</table>

### Returns

<table>
<colgroup>
<col width="20%" />
<col width="20%" />
<col width="60%" />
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
<td><code>Products</code>(structure)</td> <td> </td>
<td>Data Products (stored in *_Products.mat)</td>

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


For each extraction frame rate:
* use 2D projective transformation to warp image, and extract pixel value from full panorama image

### Function Dependencies
`getCoords` <br/>

## Citation Info 
github.com/AthinaLange/CoastalLens <br/>
Jan 2024; 

