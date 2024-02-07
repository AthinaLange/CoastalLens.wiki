`save_rectified_image` saves the RGB images in Products as PNGs.
## Syntax
    save_rectified_image(oname, save_dir, Products)

## Description
### Args
<table>
<colgroup><col width="20%" /><col width="20%" /><col width="60%" /></colgroup>
<thead><tr class="header"><th>Variable</th><th> Field </th><th>Description</th></tr></thead>
<tbody>

<tr class="odd"><td><code>oname</code> (string)</td><td> </td>
<td> file name - typically 'YYYYMMDD_Location_Flight_#' </td></tr>

<tr class="odd"><td><code>save_dir</code> (string)</td><td> </td>
<td> folder location where rectified images will be saved</td></tr>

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

## Example 1
    oname = '20211215_Torrey_Flight_04'
    odir = fullfile(global_dir, 'DATA', '20211215_Torrey', 'Flight_04')
    save_dir = fullfile(odir, 'Rectified_images')
    load(fullfile(odir, 'Processed_data', [oname '_Products.mat']), 'Products)
    save_rectified_image(oname, save_dir, Products)

### Example of `save_rectified_image`

![rectified_image](https://github.com/AthinaLange/UAV_automated_rectification/blob/main/DATA/20211215_Torrey/Flight_04/Rectified_images/Grid/20211215_Torrey_Flight_04_Grid_datetime_06-Feb-2024_23%3A31%3A43_xlim_500_0m_ylim_-200_200m_dx_1m_dy_1m.png)
![rectified_image2](https://github.com/AthinaLange/UAV_automated_rectification/blob/main/DATA/20211215_Torrey/Flight_04/Rectified_images/Grid/20211215_Torrey_Flight_04_Grid_datetime_06-Feb-2024_23%3A31%3A44_xlim_500_0m_ylim_-200_200m_dx_1m_dy_1m.png)


## Citation Info 
github.com/AthinaLange/UAV_automated_rectification <br/>
Jan 2024; 

