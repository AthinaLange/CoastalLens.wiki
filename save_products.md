`save_products` saves rectified image products from Products in `Rectified_images` folder.

## Description
### Inputs
<table>
<colgroup><col width="20%" /><col width="20%" /><col width="60%" /></colgroup>
<thead><tr class="header"><th>Variable</th><th> Field </th><th>Description</th></tr></thead>
<tbody>

<tr class="odd"><td><code>global_dir</code> (string)</td><td> </td>
<td> global directory - where CODES and (typically) DATA  are located. </td></tr>

<tr class="odd"><td><code>day_files</code> (structure)</td><td> </td>
<td> folders of the days to process - requires day_files.folder and day_files.name </td></tr>

<tr class="odd"><td><code>flights</code> (structure)</td><td> </td>
<td> folders of the flights to process - requires flights.folder and flights.name </td></tr>

<tr class="odd">
<td><code>Products</code> (structure)</td><td> </td>
<td>Products folder that contains uint8 images to be saved.</td>
</tr>

<tr class="odd"><td> </td><td><code>type</code> (string)</td>
<td> 'Grid', 'xTransect', 'yTransect' </td></tr>

<tr class="odd"><td> </td><td><code>Irgb_2d</code> (uint8 image)</td>
<td> [m x y_length x x_length x 3] timeseries of pixels extracted according to dimensions of xlim and ylim </td></tr>

<tr class="odd"><td> (optional) </td><td><code>frameRate</code> (double)</td>
<td> frame rate of product (Hz) </td></tr>

<tr class="odd"><td> (optional) </td><td><code>xlim / ylim</code> (double)</td>
<td>cross-/along-shore limits (+ is offshore of origin / right of origin looking offshore) (m)</td></tr>

<tr class="even"><td> (optional) </td><td><code>dx/dy</code> (double)</td>
<td> Cross-/along-shore resolution (m) </td></tr>

<tr class="odd"><td> (optional) </td><td><code>x / y</code> (double) </td>
<td> Cross-/along-shore distance from origin (m). Used for transects. </td></tr>

<tr class="even"><td> (optional) </td><td><code>t</code> (datetime)</td>
<td> [1 x m] datetime of images at given extraction rates in UTC </td></tr>

</tbody>
</table>

### Returns

### Function Dependencies
`save_rectified_images` <br/>

## Citation Info 
github.com/AthinaLange/UAV_automated_rectification <br/>
Jan 2024; 

