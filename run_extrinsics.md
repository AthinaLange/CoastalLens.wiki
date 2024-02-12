`run_extrinsics` returns the 2D projective transformation of the image to improve image stabilization through flight.

A feature detection and matching algorithm is applied to obtain the projective transformation of subsequent images. An optional mask (defined in `input_day_flight_data`) is applied to all images to reduce processing time of the feature detection algorithm. By default, the algorithm chooses scale invariant feature transform (`SIFT`) features, but a number of other features are allowed. The unique pairs of matching features in subsequent images are used to estimate the 2D geometric transformation that maps the most matching features using the M-estimator sample consensus (`MSAC`) algorithm to best exclude outliers (this helps avoid any bad matched features). The use of projective transformations allows for good estimates to be obtained even in cases of large azimuthal drift of the UAV. 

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

<tr class="odd"><td> </td><td><code>mask</code>(logical) (optional) </td>
<td> mask over ocean region (same dimension as I) - used to speed up computational time</td></tr>

<tr class="odd"><td> </td><td><code>feature_method</code>(string) (optional) </td>
<td> feature type to use in feature detection algorithm (default: `SIFT`, must be `SIFT`, `SURF`, `BRISK`, `ORB`, `KAZE`)</td></tr>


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

<tr class="odd"><td> </td><td><code>feature_method</code>(string)</td>
<td> feature type to use in feature detection algorithm (default: `SIFT`, must be `SIFT`, `SURF`, `BRISK`, `ORB`, `KAZE`) (optional) </td></tr>

<tr class="odd"><td> </td><td><code>frameRate</code>(double)</td>
<td> frame rate of extrinsics (Hz)</td></tr>

<tr class="odd"><td> </td><td><code>t</code>(datetime array)</td>
<td> [1 x m] datetime of images at various extraction rates in UTC </td></tr>

<tr class="odd"><td> </td><td><code>extrinsics_2d</code>(projtform2d)</td>
<td> [1 x m] 2d projective transformation of m images. </td></tr>

</tbody>
</table>



For each extraction frame rate:
* extract features in first frame
* for all subsequent images:
    * detect SIFT (or other) features
    * find matching features between current frame and previous frame
    * find projective 2D transformation of current frame

Allowed feature types: [[`SIFT`](https://www.mathworks.com/help/vision/ref/siftpoints.html)] (recommended), [[`SURF`](https://www.mathworks.com/help/vision/ref/surfpoints.html)], [[`BRISK`](https://www.mathworks.com/help/vision/ref/briskpoints.html)], [[`ORB`](https://www.mathworks.com/help/vision/ref/orbpoints.html)], [[`KAZE`](https://www.mathworks.com/help/vision/ref/kazepoints.html)]

### Function Dependencies
`get_extrinsics_fd` <br/>
`plot_panorama`

## Citation Info 
github.com/AthinaLange/UAV_automated_rectification <br/>
Jan 2024; 

