# Sub-Function Descriptions

<table>
<colgroup>
<col width="17%" />
<col width="82%" />
</colgroup>
<thead>
<tr class="header">
<th>Scripts</th>
<th>Description</th>
</tr>
</thead>
<body>
<tr class="odd"><td><code>apply_binary_mask</code></td><td>  <code>apply_binary_mask</code> returns a masked image. </td></tr>

<tr class="even"><td><code>combine_images</code></td><td> <code>combine_images</code> combines images in sequence from multiple folders given in data_files. </td></tr>

<tr class="odd"><td><code>define_grid</code></td><td> <code>define_grid</code> returns structure with dimensions needed for a cBathy-type grid. </td></tr>

<tr class="even"><td><code>define_xtransect</code></td><td> <code>define_xtransect</code> returns structure with dimensions needed for a  cross-shore transect (timestack). </td></tr>

<tr class="odd"><td><code>define_ytransect</code></td><td>  <code>define_ytransect</code> returns structure with dimensions needed for an  along-shore transect.</td></tr>

<tr class="odd"><td><code>detectFeatures</code></td><td>  <code>detectFeatures</code> returns method-specified feature points in image. </td></tr>

<tr class="even"><td><code>extract_images</code></td><td> <code>extract_images</code> extracts images from given data files at specified frame rate </td></tr>

<tr class="odd"><td><code>find_file_format_id</code></td><td> <code>find_file_format_id</code> returns id of files (listed in table C) matching specified file format. </td></tr>

<tr class="even"><td><code>get_extrinsics_fd</code></td><td><code>get_extrinsics_fd</code> returns 2D projective transformation between image frames using feature detection.  </td></tr>

<tr class="odd"><td><code>get_metadata</code></td><td> <code>get_metadata</code> returns table C and saves .csv of metadata from images and videos. </td</tr>

<tr class="even"><td><code>getCoords</code></td><td> <code>getCoords</code> returns the (x,y,z) world coordinates for the dimensions specified in Products. </td></tr>

<tr class="odd"><td><code>load_pointcloud</code></td><td>  <code>load_pointcloud</code> returns a pointCloud object from user-selected .las file. </td></tr>

<tr class="even"><td><code>plot_grid</code></td><td>  <code>plot_grid</code> plots grid points on oblique image as specified output from <code>define_grid</code>.</td></tr>

<tr class="odd"><td><code>plot_panorama</code></td><td>  <code>plot_panorama</code> returns a panorama image from image sequence and corresponding extrinsics.</td></tr>
<tr class="odd"><td><code>plot_rectified_image_rotation</code></td><td> <code>plot_rectified_image_rotation</code> plots the 1st rectified image in world and local coordinates.</td></tr>

<tr class="even"><td><code>plot_xtransects</code></td><td>  <code>plot_xtransects</code> plots cross-shore transects on oblique image as specified output from <code>define_xtransect</code>.</td></tr>

<tr class="odd"><td><code>plot_ytransects</code></td><td>  <code>plot_ytransects</code> plots along-shore transects on oblique image as specified output from <code>define_ytransect</code>.</td></tr>

<tr class="odd"><td><code>save_rectified_image</code></td><td>  <code>save_rectified_image</code> saves the RGB images in Products as PNGs..</td></tr>

<tr class="even"><td><code>select_data_from_text_file</code></td><td>  <code>select_data_from_text_file</code> returns user-selected data from a comma-separated table in a text file.</td></tr>

<tr class="odd"><td><code>select_image_gcp</code></td><td> <code>select_image_gcp</code> returns pixel coordinates of selected points in image. </td></tr>

<tr class="even"><td><code>select_ocean_mask</code></td><td> <code>select_ocean_mask</code> returns a binary mask between two selected edge points - suitable for removing the ocean from oblique coastal imagery</td></tr>

<tr class="odd"><td><code>select_pcshow_point</code></td><td>  <code>select_pcshow_point</code> returns world coordinates of point selected in pointcloud.</td></tr>

<tr class="even"><td><code>select_pointcloud_gcp</code></td><td> <code>select_pointcloud_gcp</code> returns world coordinates (from pointcloud) of selected points. </td></tr>

<tr class="odd"><td><code>select_survey_gcp</code></td><td>   <code>select_survey_gcp</code> returns world coordinates (from pointcloud) and pixel coordinates of selected points in image.</td></tr>

<tr class="even"><td><code>select_target_gcp</code></td><td>  <code>select_target_gcp</code> returns selected corresponding coordinates for the points that were chosen in <code>select_image_gcp</code>.</td></tr>

<tr class="odd"><td><code>select_timezone</code></td><td> <code>select_timezone</code> returns timezone from user selection (based on MATLAB timezones) </td</tr>

<tr class="even"><td><code>user_input_products</code></td><td> <code>user_input_products</code> returns structure with dimensions needed to construct cBathy-type grids, cross-shore and along-shore transects. </td></tr>


</tbody>
</table>