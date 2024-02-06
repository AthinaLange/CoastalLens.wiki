`select_pointcloud_gcp` returns world coordinates (from pointcloud) of selected points.
## Syntax
     [survey_gcp] = select_pointcloud_gcp(pc, gcp_num, main_fig, zoom_fig)

## Description
### Arguments
<table>
<colgroup><col width="25%" /><col width="75%" /></colgroup>
<thead><tr class="header"><th>Variable</th><th>Description</th></tr></thead>
<tbody>

<tr class="odd"><td><code>pc</code> (pointCloud)</td>
<td> PointCloud to pull gcp points from</td></tr>
<tr class="even"><td><code>gcp_num</code> (double)</td>
<td> number of gcp's to select in pointcloud </td></tr>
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
</tbody>
</table>

### Function Dependencies
`select_pc_show_point`

Passing the figure handles is necessary. <br/>
Option to save selected pointcloud points for future use. 

### Example of `select_pointcloud_gcp`
Load in subsampled full pointcloud (a). Choose subsampled box where GCP point is located and click 'Continue'. Zoomed in region at full resolution plotted (b) and user goes to GCP point. Click in pointcloud and press 'Enter'. Closest pointcloud point shown (red dot c). Drag around to check that it is the correct point (check elevation). Click 'See GCP? and user will be prompted if they are happy with the point, or if they want to reselect (goes back to b). This can be repeated until the correct/nearest point has been selected. 
After user is happy with point, will return to (a) and process repeats for all gcps.

![select_pointcloud_gcp_example](https://github.com/AthinaLange/UAV_automated_rectification/blob/main/docs/pc_example.png)

## Citation Info 
github.com/AthinaLange/UAV_automated_rectification <br/>
Nov 2023; 
