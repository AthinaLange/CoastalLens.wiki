`combine_images` combines images in sequence from multiple folders given in data_files.

## Syntax
    combine_images(data_files)
    combine_images(data_files, imageDirectory = pwd)

## Description
### Arguments
<table>
<colgroup><col width="25%" /><col width="75%" /></colgroup>
<thead><tr class="header"><th>Variable</th><th>Description</th></tr></thead>
<tbody>

<tr class="odd"><td><code>data_files</code> (structure)</td>
<td> Data (video) files to extract images - requires data_files.folder and data_files.name </td></tr>


<tr class="even"><td><code>varargin:</code></td>
<td></td></tr>

<tr class="odd"><td><code>imageDirectory</code> (string)</td>
<td>Image directory where files should be saved to (default : pwd)</td></tr>

</tbody>
</table>

### Returns 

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
Nov 2023; 















