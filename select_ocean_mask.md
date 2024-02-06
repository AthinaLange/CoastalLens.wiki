`select_ocean_mask` returns a binary mask between two selected edge points - suitable for removing the ocean from oblique coastal imagery
## Syntax
    [mask] = select_ocean_mask(I)

## Description
### Arguments
<table>
<colgroup><col width="25%" /><col width="75%" /></colgroup>
<thead><tr class="header"><th>Variable</th><th>Description</th></tr></thead>
<tbody>

<tr class="odd"><td><code>I</code> (uint8 image)</td>
<td>Image to show where mask should be applied </td></tr>

</tbody>
</table>

### Returns 
<table>
<colgroup><col width="25%" /><col width="75%" /></colgroup>
<thead><tr class="header"><th>Variable</th><th>Description</th></tr></thead>
<tbody>

<tr class="odd"><td><code>mask</code> (logical matrix)</td>
<td>binary mask covering area above user selected points (same dimensions as I)</td></tr>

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


