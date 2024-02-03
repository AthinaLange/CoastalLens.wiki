`plot_ytransects` plots along-shore transects on oblique image as specified output from `define_ytransect`.
## Syntax
    plot_ytransects(Products, I, intrinsics, worldPose)
## Description

### Args
<table>
<colgroup><col width="25%" /><col width="75%" /></colgroup>
<thead><tr class="header"><th>Variable</th><th>Description</th></tr></thead>
<tbody>

<tr class="odd"><td><code>Products</code> (structure)</td>
<td> Single Products object. All necessary variables given in <code>define_ytransects</code> </td></tr>
<tr class="even"><td><code>I</code> (uint8 image)</td>
<td> Oblique image</td></tr>
<tr class="odd"><td><code>intrinsics</code> (cameraIntrinsics)</td>
<td> camera intrinsics as calibrated in the cameraCalibrator tool</td></tr>
<tr class="even"><td><code>worldPose</code> (rigidtform3d)</td>
<td> worldPose of oblique image</td></tr>

</tbody>
</table>

### Returns 


### Function Dependencies
`getCoords` <br/>
`ll_to_utm`

## Example 1
    plot_ytransects(Products(1), R.I, R.intrinsics, R.worldPose)
 

## Citation Info 
github.com/AthinaLange/UAV_automated_rectification <br/>
Nov 2023;
