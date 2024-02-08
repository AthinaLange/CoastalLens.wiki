`plot_rectified_image_rotation` plots the 1st rectified image in world and local coordinates.
## Syntax
    plot_rectified_image_rotation(Products(1))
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
<td>Single Products object.</td>
</tr>
<tr class="odd"><td> </td><td><code>angle</code> (double)</td>
<td> shorenormal angle of origin grid (deg CW from North) </td></tr>

<tr class="odd"><td> </td><td><code>localX</code> (double)</td>
<td> [m x 3] (x,y,z) world coordinates for Products. Rotated according to Product.angle. </td></tr>

<tr class="odd"><td> </td><td><code>localY</code> (double)</td>
<td> [y x x] local X coordinates (+x is offshore, m) </td></tr>

<tr class="odd"><td> </td><td><code>Eastings</code> (double)</td>
<td> [y x x] Eastings coordinates (m) </td></tr>

<tr class="odd"><td> </td><td><code>Northings</code> (double)</td>
<td> [y x x] Northings coordinates (m) </td></tr>

<tr class="odd"><td> </td><td><code>Irgb_2d</code> (uint8 image)</td>
<td> [m x y_length x x_length x 3] timeseries of pixels extracted according to dimensions of xlim and ylim </td></tr>

</tbody>
</table>

### Returns

### Example
An example of the rectified grid:
Grid projected into Northings, Eastings versus the local coordinate frame (rotated to the shorenormal angle).
![rotated grid example](https://github.com/AthinaLange/UAV_automated_rectification/blob/main/docs/Grid_rotation.png)


## Citation Info 
github.com/AthinaLange/UAV_automated_rectification <br/>
Jan 2024;
