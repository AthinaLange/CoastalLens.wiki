`define_xtransect` returns structure with dimensions needed for a cross-shore transect (timestack).
## Syntax
     [Product] = define_xtransect([lat lon angle])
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
 Angle: Shorenormal angle of the locally defined grid (CW from North)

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
<td> 'Timestack'</td></tr>

<tr class="odd"><td> </td><td><code>type</code> (string)</td>
<td> 'xTransect'</td></tr>

<tr class="even"><td> </td><td><code>frameRate</code> (double) </td>
<td> Frame rate of product (Hz) </td></tr>

<tr class="odd"><td> </td><td><code>lat</code> (double)</td>
<td> Latitude of origin grid </td></tr>

<tr class="even"><td> </td><td><code>lon</code> (double)</td>
<td> Longitude of origin grid </td></tr>

<tr class="odd"><td> </td><td><code>angle</code> (double)</td>
<td> Shorenormal angle of origin grid (deg CW from North) </td></tr>

<tr class="odd"><td> </td><td><code>xlim </code> (double)</td>
<td> Cross-shore limits (+ is offshore of origin) (m)</td></tr>

<tr class="even"><td> </td><td><code>dx</code> (double)</td>
<td> Cross-shore resolution (m) </td></tr>

<tr class="odd"><td> </td><td><code>y</code> (double) </td>
<td> Along-shore distance from origin (+ is to the right of the origin looking offshore) (m). </td></tr>

<tr class="even"><td> </td><td><code>z</code> (double)</td>
<td> Elevation (m in standard reference frame). Can be NaN (will be projected to 0) or DEM. </td></tr>


</tbody>
</table>

### Example of `define_xtransect`
Frame Rate : 1Hz <br/>
Cross-shore Distance: between 25m behind origin and 500m offshore <br/>
Along-shore Locations: Every 50m between -100 and 100m from origin <br/>
Cross-shore Resolution: 1m <br/>
<img src ='https://github.com/AthinaLange/UAV_automated_rectification/blob/main/docs/define_xtransects_example.png' width="150">


## Citation Info 
github.com/AthinaLange/UAV_automated_rectification <br/>
Jan 2024;
