`define_grid` returns structure with dimensions needed for a cBathy-type grid.
## Syntax
     [Product] = define_grid([lat lon angle])
## Description

### Args
<table>
<colgroup><col width="25%" /><col width="75%" /></colgroup>
<thead><tr class="header"><th>Variable</th><th>Description</th></tr></thead>
<tbody>

<tr class="odd"><td><code>origin_grid</code> (double)</td>
<td> [1 x 3 array] origin_grid definition [Latitude, Longitude, Angle] </td></tr>

</tbody>
</table>
 Angle: Shorenormal angle of the locally defined grid (CW from North) <br/>

See [Coordinate Description](https://github.com/AthinaLange/UAV_automated_rectification/wiki/Equations-&-Coordinate-System-Definitions#coordinate-system-definitions) for an example of the coordinate definitions.

### Returns 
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


 <tr class="odd"><td><code>Product</code> (structure)</td><td> </td>
<td>Data Product </td></tr>

<tr class="even"><td> </td><td><code>productType</code>(string)</td>
<td> 'cBathy' </td></tr>

<tr class="odd"><td> </td><td><code>type</code> (string)</td>
<td> 'Grid' </td></tr>

<tr class="even"><td> </td><td><code>frameRate</code> (double) </td>
<td> Frame rate of product (Hz) </td></tr>

<tr class="odd"><td> </td><td><code>lat</code> (double)</td>
<td> Latitude of origin grid </td></tr>

<tr class="even"><td> </td><td><code>lon</code> (double)</td>
<td> Longitude of origin grid </td></tr>

<tr class="odd"><td> </td><td><code>angle</code> (double)</td>
<td> Shorenormal angle of origin grid (deg CW from North) </td></tr>

<tr class="odd"><td> </td><td><code>xlim / ylim</code> (double)</td>
<td> Cross-/along-shore limits (+ is offshore of origin / right of origin looking offshore) (m)</td></tr>

<tr class="even"><td> </td><td><code>dx/dy</code> (double)</td>
<td> Cross-/along-shore resolution (m) </td></tr>

<tr class="even"><td> </td><td><code>z</code> (double)</td>
<td> Elevation (m in standard reference frame). Can be NaN (will be projected to 0) or DEM. </td></tr>


</tbody>
</table>

### Example of `define_grid`
Frame Rate : 1Hz <br/>
Cross-shore Distance: between 25m behind origin and 500m offshore <br/>
Along-shore Distance: 200m on either side of origin <br/>
Cross-shore and Along-shore Resolution: both 1m <br/>
Tide level: 1.04 NAVD88m <br/>
<img src ='https://github.com/AthinaLange/UAV_automated_rectification/blob/main/docs/define_grid_example.png' width="150">



## Citation Info 
github.com/AthinaLange/UAV_automated_rectification <br/>
Jan 2024;
