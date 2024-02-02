Load in user-selected pointcloud (from .las file).
## Syntax
    [pc] = load_pointcloud

## Description
### Arguments

### Returns 
<table>
<colgroup><col width="25%" /><col width="75%" /></colgroup>
<thead><tr class="header"><th>Variable</th><th>Description</th></tr></thead>
<tbody>

<tr class="odd"><td><code>pc</code> (pointcloud)</td>
<td>User-selected pointcloud</td></tr>

</tbody>
</table>

## Example 1
    I = readimage('DATA/20211215_Torrey/01/DJI_0001.JPG');
    [mask] = select_ocean_mask(I);
    [I_mask] = apply_binary_mask(I, mask);
    figure
    image(I_mask)


## Citation Info 
github.com/AthinaLange/UAV_automated_rectification <br/>
Nov 2023; 


