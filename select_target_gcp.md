`select_target_gcp` returns selected corresponding coordinates for the points that were chosen in `select_image_gcp`.
## Syntax
    [target_gcp] = select_target_gcp

## Description
### Arguments

Format of data in data file: # Eastings Northings Elevation
Assumes target coordinates in world coordinates (UTM)

### Returns 
<table>
<colgroup><col width="25%" /><col width="75%" /></colgroup>
<thead><tr class="header"><th>Variable</th><th>Description</th></tr></thead>
<tbody>

<tr class="odd"><td><code>target_gcp</code> (array)</td>
<td>[2 x n] gcp coordinates for n points as pulled from text file</td></tr>

</tbody>
</table>

### Function Dependencies
`select_data_from_text_file`

### Example of `select_target_gcp`

![select_target_gcp_example](https://github.com/AthinaLange/UAV_automated_rectification/blob/main/docs/select_target_gcp_example.png)


## Citation Info 
github.com/AthinaLange/UAV_automated_rectification <br/>
Nov 2023; 







