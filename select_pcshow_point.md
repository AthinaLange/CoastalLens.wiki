`select_pcshow_point` returns world coordinates of point selected in pointcloud.
## Syntax
     [selectedPoint, zoom_fig] = select_pcshow_point(pc, zoom_fig)

## Description
### Arguments
<table>
<colgroup><col width="25%" /><col width="75%" /></colgroup>
<thead><tr class="header"><th>Variable</th><th>Description</th></tr></thead>
<tbody>

<tr class="odd"><td><code>pc</code> (pointCloud)</td>
<td> pointcloud where user is selecting point</td></tr>
<tr class="even"><td><code>zoom_fig</code> (figure handle)</td>
<td> figure handle where pointcloud will be displayed and point clicked </td></tr>

</tbody>
</table>

### Returns 
<table>
<colgroup><col width="25%" /><col width="75%" /></colgroup>
<thead><tr class="header"><th>Variable</th><th>Description</th></tr></thead>
<tbody>

<tr class="odd"><td><code>selectedPoints</code> (double)</td>
<td> [3 x 1] (x,y,z) coordinates of selected point from pointcloud pc </td></tr>
<tr class="even"><td><code>zoom_fig</code> (figure handle)</td>
<td> figure handle where pointcloud will be displayed and point clicked </td></tr>

</tbody>
</table>

Passing the figure handle is necessary.

## Citation Info 
github.com/AthinaLange/UAV_automated_rectification <br/>
Nov 2023; 
