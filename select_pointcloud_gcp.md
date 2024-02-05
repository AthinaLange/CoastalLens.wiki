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

## Example 1
Place rectangle box over the relevant region for a given GCP to downsample points. <br/>
In zoomed in pointCloud, click on GCP, and hit Enter. Confirm if you like the point, or reclick. <br/>
Repeat for all GCPs to be found

## Citation Info 
github.com/AthinaLange/UAV_automated_rectification <br/>
Nov 2023; 
