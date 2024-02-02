  Returns table and saves .csv of metadata from images and videos.
## Syntax
          [C] = get_metadata('./DATA/20240101_SIO/01/', '20240101_SIO')
          [C] = get_metadata('./DATA/20240101_SIO/01/', '20240101_SIO', file_prefix = 'DJI')
          [C] = get_metadata('./DATA/20240101_SIO/01/', '20240101_SIO', save_dir = './DATA/20240101_SIO/01/Processed_data/')

## Description
### Arguments
<table>
<colgroup><col width="17%" /><col width="17%" /><col width="64%" /></colgroup>
<thead><tr class="header"><th>Variable</th><th></th><th>Description</th></tr></thead>
<tbody>

<tr class="odd"><td><code>odir</code> (string)</td><td></td>
<td>directory path (full or relative) where images/videos are located </td></tr>

<tr class="odd"><td><code>oname</code> (string)</td><td></td>
<td>file name for metadata csv </td></tr>

<tr class="even"><td><code>varargin:</code></td>
<td></td></tr>

<tr class="odd"><td></td><td><code>file_prefix</code> (string)</td>
<td>prefix of files to extract metadata from,  e.g. 'DJI' for 'DJI_0004.MOV'.  Will get metadata for all files in folder and subfolders if this is empty.
 </td></tr>

<tr class="even"><td></td><td><code>save_dir</code> (string)</td>
<td>save directory, if not the same as odir</td></tr>

</tbody>
</table>

### Returns 
<table>
<colgroup><col width="17%" /><col width="82%" /></colgroup>
<thead><tr class="header"><th>Variable</th><th>Description</th></tr></thead>
<tbody>

<tr class="odd"><td><code>C</code> (table)</td>
<td>Table of image/video metadata </td></tr>

</tbody>
</table>


REQUIRES: exiftool installation (https://exiftool.org/)

## Example 1
 [C] = get_metadata('./DATA/20240101_SIO/01/', '20240101_SIO', file_prefix = 'DJI')


## Citation Info 
github.com/AthinaLange/UAV_automated_rectification
Nov 2023; 


