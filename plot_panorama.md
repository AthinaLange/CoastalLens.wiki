`plot_panorama` returns a panorama image from image sequence and corresponding extrinsics.
## Syntax
     [panorama] = plot_panorama(images, intrinsics, extrinsics)
     [panorama] = plot_panorama(images, intrinsics, extrinsics, extract_Hz = 2)
## Description

### Args
<table>
<colgroup><col width="25%" /><col width="75%" /></colgroup>
<thead><tr class="header"><th>Variable</th><th>Description</th></tr></thead>
<tbody>

<tr class="odd"><td><code>images</code> (imageDatastore)</td>
<td> image dataset (m images) to use to construct panorama </td></tr>
<tr class="even"><td><code>intrinsics</code> (cameraIntrinsics)</td>
<td> camera intrinsics as calibrated in the cameraCalibrator tool</td></tr>
<tr class="odd"><td><code>extrinsics</code> (projtform2d)</td>
<td> [1 x m] projection for m images</td></tr>
<tr class="even"><td><code>varargin:</code></td>
<td></td></tr>

<tr class="odd"><td><code>extract_Hz</code> (double)</td>
<td>extraction frame rate - used to only plot every 30sec of data (Hz).
 </td></tr>

</tbody>
</table>

### Returns 
<table>
<colgroup><col width="25%" /><col width="75%" /></colgroup>
<thead><tr class="header"><th>Variable</th><th>Description</th></tr></thead>
<tbody>

<tr class="odd"><td><code>panorama</code> (uint8 image)</td>
<td> stitched panorama image </td></tr>

</tbody>
</table>

## Example 1
    imageDirectory = './DATA/20211215_Torrey/Flight_04/images_1Hz/'
    images = imageDatastore(imageDirectory);
    [extrinsics] = get_extrinsics_fd(images, R.intrinsics, mask=R.mask);
    [panorama] = plot_panorama(images, R.intrinsics, extrinsics);

### Example of `plot_panorama`

![plot_panorama_example](https://github.com/AthinaLange/UAV_automated_rectification/blob/main/docs/plot_panorama_example.png)



## Citation Info 
github.com/AthinaLange/CoastalLens <br/>
Jan 2024;
