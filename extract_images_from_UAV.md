`extract_images_from_UAV` extracts images from video files at specified frame rates for all flights on specified processing days.

## Description
### Inputs
<table>
<colgroup><col width="25%" /><col width="75%" /></colgroup>
<thead><tr class="header"><th>Variable</th><th>Description</th></tr></thead>
<tbody>

<tr class="odd"><td><code>global_dir</code> (string)</td>
<td> global directory - where CODES and (typically) DATA  are located. </td></tr>

<tr class="odd"><td><code>day_files</code> (structure)</td>
<td> folders of the days to process - requires day_files.folder and day_files.name </td></tr>

<tr class="odd"><td><code>flights</code> (structure)</td>
<td> folders of the flights to process - requires flights.folder and flights.name </td></tr>

<tr class="odd"><td><code>extract_Hz</code> (double)</td>
<td> extraction frame rate (Hz) - obtained from Products</td></tr>

<tr class="odd"><td><code>C</code> (table)</td>
<td> gC (table) : Table of image/video metadata (from get_metadata) </td></tr>

<tr class="odd"><td><code>mov_id</code> (array)</td>
<td> list of ids that match videos (MOV, MP4, TS) in metadata table (from find_file_format_id) </td></tr>


</tbody>
</table>


Requires [ffmpeg](https://ffmpeg.org) </br>

For each extraction frame rate:
* make Hz directory for images
* for every movie to be extracted: extract images from video at extraction frame rate using ffmpeg (into separate folders initially)
* move images from movie folders into group folder and rename sequentially

### Function Dependencies
`extract_images`  <br/>
`combine_images`

## Citation Info 
github.com/AthinaLange/UAV_automated_rectification <br/>
Sept 2023; 















