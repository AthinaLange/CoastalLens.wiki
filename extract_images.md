`extract_images` extracts images from given data files at specified frame rate

## Syntax
    extract_images(data_files)
    extract_images(data_files, frameRate = 2)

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

<tr class="odd"><td><code>frameRate</code> (double)</td>
<td>Extraction frame rate in Hz (default: 2Hz)</td></tr>

</tbody>
</table>

### Returns 


REQUIRES: ffmpeg installation (https://ffmpeg.org/)

## Example 1
    data_files = dir('DATA/20211215_Torrey/Flight_04');
    extract_images(data_files, frameRate = 1)
    combine_images(data_files, imageDirectory = 'DATA/20211215_Torrey/Flight_04/images_1Hz')

## Citation Info 
github.com/AthinaLange/UAV_automated_rectification <br/>
Nov 2023; 


