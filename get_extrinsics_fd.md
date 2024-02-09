`get_extrinsics_fd` returns 2D projective transformation between image frames using feature detection.

## Syntax
    [extrinsics] = get_extrinsics_fd(images, intrinsic)
    [extrinsics] = get_extrinsics_fd(images, intrinsics, Method = 'SURF')
    [extrinsics] = get_extrinsics_fd(images, intrinsics, mask = R.mask)
    [extrinsics] = get_extrinsics_fd(images, intrinsics, Method = 'SURF', mask = R.mask)


## Description
### Arguments
<table>
<colgroup><col width="25%" /><col width="75%" /></colgroup>
<thead><tr class="header"><th>Variable</th><th>Description</th></tr></thead>
<tbody>

<tr class="odd"><td><code>images</code> (imageDatastore)</td>
<td>Stores file name of m images to process </td></tr>

<tr class="even"><td><code>intrinsics</code> (cameraIntrinsics)</td>
<td>camera intrinsics object to undistort images </td></tr>

<tr class="odd"><td><code>varargin:</code></td>
<td></td></tr>

<tr class="even"><td><code>Method</code> (string)</td>
<td>Feature type (default : 'SIFT')</td></tr>

<tr class="odd"><td><code>mask</code> (logical)</td>
<td>binary mask (same dimensions as images). helps cut down on processing time.</td></tr>


</tbody>
</table>

### Returns 
<table>
<colgroup><col width="25%" /><col width="75%" /></colgroup>
<thead><tr class="header"><th>Variable</th><th>Description</th></tr></thead>
<tbody>

<tr class="odd"><td><code>extrinsics</code> (array)</td>
<td> [1 x m] 2D projective transformation between subsequent frames </td></tr>

</tbody>
</table>


Allowed feature types: [[`SIFT`](https://www.mathworks.com/help/vision/ref/siftpoints.html)] (recommended), [[`SURF`](https://www.mathworks.com/help/vision/ref/surfpoints.html)], [[`BRISK`](https://www.mathworks.com/help/vision/ref/briskpoints.html)], [[`ORB`](https://www.mathworks.com/help/vision/ref/orbpoints.html)], [[`KAZE`](https://www.mathworks.com/help/vision/ref/kazepoints.html)]

### Function Dependencies
`apply_binary_mask` <br/>
`detectFeatures`


## Example 1
    intrinsics = cameraParams.Intrinsics;
    R.I = readimage('DATA/20211215_Torrey/01/DJI_0001.JPG');
    [R.mask] = select_ocean_mask(R.I);
    imageDirectory = './DATA/20211215_Torrey/01/images_2Hz/'
    images = imageDatastore(imageDirectory);
    [extrinsics] = get_extrinsics_fd(images, intrinsics, mask = R.mask)

### Example of `get_extrinsics_fd`
(a) Red: 1st image in DJI_0002.MOV <br/>
Blue: Last image in DJI_002.MOV <br/>
Showing matched features between Frame 1 and Frame 62. <br/>

(b): Composite RGB image showing Frame 1 and Frame 62 overlaid in green and purple respectively. <br/>
Grey region shows agreement between both frames - stable.

![get_extrinsics_fd_example](https://github.com/AthinaLange/UAV_automated_rectification/blob/main/docs/get_extrinsics_fd_example.png)


## Citation Info 
github.com/AthinaLange/UAV_automated_rectification <br/>
Jan 2024; 






