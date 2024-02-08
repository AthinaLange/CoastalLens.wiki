`getCoords` returns the (x,y,z) world coordinates for the dimensions specified in Products.
## Syntax
    [xyz] = getCoords(Products)
## Description

### Args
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
  
<tr class="odd">
<td><code>Products</code> (structure)</td><td> </td>
<td>Single Products object. All necessary variables given in <code>define_grid</code>, <code>define_xtransect</code> or <code>define_ytransect</code>.</td>
</tr>

<tr class="odd"><td> </td><td><code>type</code> (string)</td>
<td> 'Grid', 'xTransect', 'yTransect' </td></tr>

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

</tbody>
</table>

### Returns 
<table>
<colgroup><col width="25%" /><col width="75%" /></colgroup>
<thead><tr class="header"><th>Variable</th><th>Description</th></tr></thead>
<tbody>

<tr class="odd"><td><code>xyz</code> (double)</td>
<td> [m x 3] (x,y,z) world coordinates for Products. Rotated according to Product.angle. </td></tr>

<tr class="odd"><td><code>localX</code> (double)</td>
<td> [m x 3] (x,y,z) world coordinates for Products. Rotated according to Product.angle. </td></tr>

<tr class="odd"><td><code>localY</code> (double)</td>
<td> [y x x] local X coordinates (+x is offshore, m) </td></tr>

<tr class="odd"><td><code>localZ</code> (double)</td>
<td> [y x x] local Y coordinates (+y is right of origin, m). </td></tr>

<tr class="odd"><td><code>Eastings</code> (double)</td>
<td> [y x x] Eastings coordinates (m) </td></tr>

<tr class="odd"><td><code>Northings</code> (double)</td>
<td> [y x x] Northings coordinates (m) </td></tr>

</tbody>
</table>


## Citation Info 
github.com/AthinaLange/UAV_automated_rectification <br/>
Jan 2024;
