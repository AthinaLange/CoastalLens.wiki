`find_file_format_id` returns id of files (listed in table C) matching specified file format.

## Syntax
    [id] = find_file_format_id(C, file_format = 'JPG')
    [id] = find_file_format_id(C, file_format = {'MOV', 'MP4'})


## Description
### Arguments
<table>
<colgroup><col width="25%" /><col width="75%" /></colgroup>
<thead><tr class="header"><th>Variable</th><th>Description</th></tr></thead>
<tbody>

<tr class="odd"><td><code>C</code> (table)</td>
<td>Table of image/video metadata </td></tr>

<tr class="even"><td><code>varargin:</code></td>
<td></td></tr>

<tr class="odd"><td><code>file_prefix</code> (string)</td>
<td>file extensions to search for (default: JPG)
 </td></tr>


</tbody>
</table>

### Returns 
<table>
<colgroup><col width="25%" /><col width="75%" /></colgroup>
<thead><tr class="header"><th>Variable</th><th>Description</th></tr></thead>
<tbody>

<tr class="odd"><td><code>id</code> (array)</td>
<td>list of ids that match file format </td></tr>

</tbody>
</table>



## Citation Info 
github.com/AthinaLange/UAV_automated_rectification <br/>
Nov 2023; 
