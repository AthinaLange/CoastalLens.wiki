`apply_binary_mask` returns a masked image.
## Syntax
     [I_mask] = apply_binary_mask(I, mask)

## Description
### Arguments
<table>
<colgroup><col width="25%" /><col width="75%" /></colgroup>
<thead><tr class="header"><th>Variable</th><th>Description</th></tr></thead>
<tbody>

<tr class="odd"><td><code>I</code> (uint8 image)</td>
<td>Image to apply mask to </td></tr>
<tr class="even"><td><code>mask</code> (logical mask)</td>
<td>binary mask to apply to image (same dimensions as I) </td></tr>

</tbody>
</table>

### Returns 
<table>
<colgroup><col width="25%" /><col width="75%" /></colgroup>
<thead><tr class="header"><th>Variable</th><th>Description</th></tr></thead>
<tbody>

<tr class="odd"><td><code>I_mask</code> (uint8 image)</td>
<td> Image with applied mask</td></tr>

</tbody>
</table>

## Example 1
    I = imread('DATA/20211215_Torrey/Flight_04/Processed_data/undistortImage.png');
    [mask] = select_ocean_mask(I);
    [I_mask] = apply_binary_mask(I, mask);
    figure
    imshow(I_mask)

### Example of `select_ocean_mask` (a,b) and `apply_binary_mask` (c)
![select_ocean_mask_example](https://github.com/AthinaLange/UAV_automated_rectification/blob/main/docs/select_ocean_mask.png)

## Citation Info 
github.com/AthinaLange/UAV_automated_rectification <br/>
Nov 2023; 
