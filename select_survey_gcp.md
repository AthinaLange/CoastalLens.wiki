`select_survey_gcp` returns world coordinates (from pointcloud) and pixel coordinates of selected points in image. Minimum required 4. 
## Syntax
     [survey_gcp, image_gcp] = select_survey_gcp(I, image_fig,main_fig, zoom_fig)

## Description
### Arguments
<table>
<colgroup><col width="25%" /><col width="75%" /></colgroup>
<thead><tr class="header"><th>Variable</th><th>Description</th></tr></thead>
<tbody>

<tr class="odd"><td><code>I</code> (uint8 image)</td>
<td> image to select gcp points in</td></tr>
<tr class="even"><td><code>image_fig</code> (figure handle)</td>
<td> figure handle for image to load in </td></tr>
<tr class="odd"><td><code>main_fig</code> (figure handle)</td>
<td> figure handle where pointcloud will be displayed and zoom area chosen </td></tr>
<tr class="even"><td><code>zoom_fig</code> (figure handle)</td>
<td> figure handle where zoomed in pointcloud will be displayed and point clicked </td></tr>

</tbody>
</table>

### Returns 
<table>
<colgroup><col width="25%" /><col width="75%" /></colgroup>
<thead><tr class="header"><th>Variable</th><th>Description</th></tr></thead>
<tbody>

<tr class="odd"><td><code>survey_gcp</code> (double)</td>
<td> [3 x n] gcp coordinates for n points in pointcloud coordinate system </td></tr>
<tr class="even"><td><code>image_gcp</code> (double)</td>
<td> [2 x n] gcp coordinates for n points in image </td></tr>

</tbody>
</table>


### Function Dependencies
`load_pointcloud` <br />
`select_image_gcp` <br/>
`select_pointcloud_gcp` <br/>

Passing the figure handles is necessary. <br/>
If Image first: click as many GCP as you want. In pointCloud, will find the same amount <br/>
If LiDAR/SfM first: set number of GCPs you want to find.


### Example of `select_image_gcp`
Initial undistorted frame is plotted (a). Zoom into 1st GCP point (b) and click GCP (out of zoom mode). Repeat for all GCP/known coordinate points (c). Click outside of the image to exit and it will plot all chosen points (d).

![select_image_gcp_example](https://github.com/AthinaLange/UAV_automated_rectification/blob/main/docs/select_image_gcp_example.png)

### Example of `select_pointcloud_gcp`
Load in subsampled full pointcloud (a). Choose subsampled box where GCP point is located and click 'Continue'. Zoomed in region at full resolution plotted (b) and user goes to GCP point. Click in pointcloud and press 'Enter'. Closest pointcloud point shown (red dot c). Drag around to check that it is the correct point (check elevation). Click 'See GCP? and user will be prompted if they are happy with the point, or if they want to reselect (goes back to b). This can be repeated until the correct/nearest point has been selected. 
After user is happy with point, will return to (a) and process repeats for all gcps.

![select_pointcloud_gcp_example](https://github.com/AthinaLange/UAV_automated_rectification/blob/main/docs/pc_example.png)


## Citation Info 
github.com/AthinaLange/UAV_automated_rectification <br/>
Nov 2023; 



