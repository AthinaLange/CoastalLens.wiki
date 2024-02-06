`save_rectified_image` saves the RGB images in Products as PNGs.
## Syntax
    save_rectified_image(oname, save_dir, Products)

## Description
### Inputs
<table>
<colgroup><col width="20%" /><col width="20%" /><col width="60%" /></colgroup>
<thead><tr class="header"><th>Variable</th><th> Field </th><th>Description</th></tr></thead>
<tbody>

<tr class="odd"><td><code>oname</code> (string)</td><td> </td>
<td> file name - typically 'YYYYMMDD_Location_Flight_#' </td></tr>

<tr class="odd"><td><code>save_dir</code> (string)</td><td> </td>
<td> folder location where rectified images will be saved</td></tr>

<tr class="odd">
<td><code>Products</code> (structure)</td><td> </td>
<td>Products folder that contains uint8 images to be saved.</td>
</tr>

<tr class="odd"><td> </td><td><code>type</code> (string)</td>
<td> 'Grid', 'xTransect', 'yTransect' </td></tr>

<tr class="odd"><td> </td><td><code>Irgb_2d</code> (uint8 image)</td>
<td> [m x y_length x x_length x 3] timeseries of pixels extracted according to dimensions of xlim and ylim </td></tr>

<tr class="odd"><td> (optional) </td><td><code>frameRate</code> (double)</td>
<td> frame rate of product (Hz) </td></tr>

<tr class="odd"><td> (optional) </td><td><code>xlim / ylim</code> (double)</td>
<td>cross-/along-shore limits (+ is offshore of origin / right of origin looking offshore) (m)</td></tr>

<tr class="even"><td> (optional) </td><td><code>dx/dy</code> (double)</td>
<td> Cross-/along-shore resolution (m) </td></tr>

<tr class="odd"><td> (optional) </td><td><code>x / y</code> (double) </td>
<td> Cross-/along-shore distance from origin (m). Used for transects. </td></tr>

<tr class="even"><td> (optional) </td><td><code>t</code> (datetime)</td>
<td> [1 x m] datetime of images at given extraction rates in UTC </td></tr>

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
<td> Elevation (m in standard reference f rame). Can be NaN (will be projected to 0), tide level or DEM. </td></tr>

<tr class="even"><td> </td><td><code>t</code> (datetime array)</td>
<td> [1 x m] datetime of images at given extraction rate in UTC. </td></tr>

<tr class="odd"><td> </td><td><code>localX / localY / localZ</code> (double)</td>
<td> X,Y,Z coordinates of data product in local reference frame (m) </td></tr>

<tr class="even"><td> </td><td><code>Irgb_2d</code> (uint8 image)</td>
<td> [m x y_length x x_length x 3] timeseries of pixels extracted according to dimensions of xlim and ylim</td></tr>

</tbody>
</table>


For each extraction frame rate:
* use 2D projective transformation to warp image, and extract pixel value from full panorama image

### Function Dependencies
`getCoords` <br/>

## Citation Info 
github.com/AthinaLange/UAV_automated_rectification <br/>
Jan 2024; 

