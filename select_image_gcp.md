`select_image_gcp` returns pixel coordinates of selected points in image. Minimum required 4. 
## Syntax
     [image_gcp] = select_image_gcp(I, image_fig)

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

</tbody>
</table>

### Returns 
<table>
<colgroup><col width="25%" /><col width="75%" /></colgroup>
<thead><tr class="header"><th>Variable</th><th>Description</th></tr></thead>
<tbody>

<tr class="odd"><td><code>image_gcp</code> (double)</td>
<td> [2 x n] gcp coordinates for n points in image </td></tr>
</tbody>
</table>


Passing the figure handles is necessary. <br/>

## Example 1
Initial undistorted frame is plotted (a). Zoom into 1st GCP point (b) and click GCP (out of zoom mode). Repeat for all GCP/known coordinate points (c). Click outside of the image to exit and it will plot all chosen points (d).

### Example of `select_target_gcp`

![select_image_gcp_example](https://github.com/AthinaLange/UAV_automated_rectification/blob/main/docs/select_image_gcp_example.png)


## Citation Info 
github.com/AthinaLange/UAV_automated_rectification <br/>
Nov 2023; 
