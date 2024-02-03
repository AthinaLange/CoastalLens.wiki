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

<tr class="odd"><td><code>select_timezone</code></td>
<td>  select_timezone returns timezone from user selection (based on MATLAB timezones) </td></tr>

<tr class="even"><td><code>user_input_products</code></td>
<td>  </td></tr>

<tr class="odd"><td><code>get_metadata</code></td>
<td> get_metadata returns table C and saves .csv of metadata from images and videos. </td></tr>

<tr class="even"><td><code>find_file_format_id</code></td>
<td> find_file_format_id returns id of files (listed in table C) matching specified file format. </td></tr>

<tr class="odd"><td><code>select_survey_gcp</code></td>
<td>   select_survey_gcp returns world coordinates (from pointcloud) and pixel coordinates of selected points in image.</td></tr>

<tr class="even"><td><code>select_image_gcp</code></td>
<td> select_image_gcp returns pixel coordinates of selected points in image. </td></tr>

<tr class="odd"><td><code>select_target_gcp</code></td>
<td>  select_target_gcp returns selected corresponding coordinates for the points that were chosen in <code>select_image_gcp</code>.</td></tr>

<tr class="even"><td><code>select_ocean_mask</code></td>
<td> select_ocean_mask returns a binary mask between two selected edge points - suitable for removing the ocean from oblique coastal imagery</td></tr>

<tr class="odd"><td><code>apply_binary_mask</code></td>
<td>  apply_binary_mask returns a masked image. </td></tr>

<tr class="even"><td><code>plot_grid</code></td>
<td>  plot_grid plots grid points on oblique image as specified output from <code>define_grid</code>.</td></tr>

<tr class="odd"><td><code>define_grid</code></td>
<td> define_grid returns structure with dimensions needed for a cBathy-type grid. </td></tr>

<tr class="even"><td><code>plot_xtransects</code></td>
<td>  plot_xtransects plots cross-shore transects on oblique image as specified output from <code>define_xtransect</code>.</td></tr>

<tr class="odd"><td><code>define_xtransect</code></td>
<td> define_xtransect returns structure with dimensions needed for a  cross-shore transect (timestack). </td></tr>

<tr class="even"><td><code>plot_ytransects</code></td>
<td>  plot_ytransects plots along-shore transects on oblique image as specified output from <code>define_ytransect</code>.</td></tr>
<tr class="odd"><td><code>define_ytransect</code></td>
<td>  define_ytransect returns structure with dimensions needed for an  along-shore transect.</td></tr>

<tr class="even"><td><code>extract_images</code></td>
<td> extract_images extracts images from given data files at specified frame rate </td></tr>

<tr class="odd"><td><code>combine_images</code></td>
<td> combine_images combines images in sequence from multiple folders given in data_files. </td></tr>

<tr class="even"><td><code>get_extrinsics_fd</code></td>
<td>  </td></tr>
<tr class="odd"><td><code>plot_panorama</code></td>
<td>  plot_panorama returns a panorama image from image sequence and corresponding extrinsics.</td></tr>

<tr class="even"><td><code>getCoords</code></td>
<td> getCoords returns the (x,y,z) world coordinates for the dimensions specified in Products. </td></tr>
<tr class="odd"><td><code>select_data_from_text_file</code></td>
<td>  select_data_from_text_file returns user-selected data from a comma-separated table in a text file.</td></tr>

<tr class="even"><td><code>load_pointcloud</code></td>
<td>  load_pointcloud returns a pointCloud object from user-selected .las file. </td></tr>

<tr class="odd"><td><code>select_pointcloud_gcp</code></td>
<td> select_pointcloud_gcp returns world coordinates (from pointcloud) of selected points. </td></tr>

<tr class="even"><td><code>select_pcshow_point</code></td>
<td>  select_pcshow_point returns world coordinates of point selected in pointcloud.</td></tr>
</tbody>
</table>