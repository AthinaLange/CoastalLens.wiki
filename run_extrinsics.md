`run_extrinsics` returns the 2D projective transformation of the image to prove image stabilization through flight.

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

<tr class="odd"><td><code>extract_Hz</code> (double)</td><td> </td>
<td> extraction frame rate (Hz) - obtained from Products</td></tr>

<tr class="odd"><td><code>C</code> (table)</td><td> </td>
<td> Table of image/video metadata (from get_metadata) </td></tr>

<tr class="odd"><td><code>mov_id</code> (array)</td><td> </td>
<td> list of ids that match videos (MOV, MP4, TS) in metadata table (from find_file_format_id) </td></tr>


<tr class="odd"><td><code>R</code> (structure)</td><td> </td>
<td>flight-specific extrinsics & intrinsics information (stored in *_IOEO.mat) </td></tr>

<tr class="even"><td> </td><td><code>intrinsics</code>(cameraIntrinsics)</td>
<td> camera intrinsic as calibrated in the cameraCalibrator tool</td></tr>

<tr class="odd"><td> </td><td><code>mask</code>(logical)</td>
<td> mask over ocean region (same dimension as I) - used to speed up computational time (optional) </td></tr>

<tr class="odd"><td> </td><td><code>Feature_Method</code>(string)</td>
<td> Feature Type (default: `SIFT`, must be `SIFT`, `SURF`, `BRISK`, `ORB`, `KAZE`) (optional) </td></tr>


</tbody>
</table>

### Returns
<table>
<colgroup><col width="20%" /><col width="20%" /><col width="60%" /></colgroup>
<thead><tr class="header"><th>Variable</th><th> Field </th><th>Description</th></tr></thead>
<tbody>

<tr class="odd"><td><code>R</code> (structure)</td><td> </td>
<td>extraction rate specific extrinsics & intrinsics information (stored in *_IOEO_*Hz.mat) </td></tr>

<tr class="even"><td> </td><td><code>intrinsics</code>(cameraIntrinsics)</td>
<td> camera intrinsic as calibrated in the cameraCalibrator tool</td></tr>

<tr class="odd"><td> </td><td><code>mask</code>(logical)</td>
<td> mask over ocean region (same dimension as I) - used to speed up computational time (optional) </td></tr>

<tr class="odd"><td> </td><td><code>Feature_Method</code>(string)</td>
<td> Feature Type (default: `SIFT`, must be `SIFT`, `SURF`, `BRISK`, `ORB`, `KAZE`) (optional) </td></tr>

<tr class="odd"><td> </td><td><code>frameRate</code>(double)</td>
<td> frame rate of extrinsics</td></tr>

<tr class="odd"><td> </td><td><code>t</code>(datetime array)</td>
<td> [1 x m] datetime of images at various extraction rates in UTC </td></tr>

<tr class="odd"><td> </td><td><code>extrinsics_2d</code>(projtform2d)</td>
<td> [1 x m] 2d projective transformation of m images. </td></tr>

</tbody>
</table>


Requires [ffmpeg](https://ffmpeg.org) </br>

For each extraction frame rate:
* make Hz directory for images
* for every movie to be extracted: extract images from video at extraction frame rate using ffmpeg (into separate folders initially)
* move images from movie folders into group folder and rename sequentially

### Function Dependencies
`get_extrinsics_fd` <br/>
`plot_panorama`

## Citation Info 
github.com/AthinaLange/UAV_automated_rectification <br/>
Sept 2023; 

