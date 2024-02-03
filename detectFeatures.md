`detectFeatures` returns method-specified feature points in image.
## Syntax
    [Points] = detectFeatures(I, Method)

## Description
### Arguments
<table>
<colgroup><col width="25%" /><col width="75%" /></colgroup>
<thead><tr class="header"><th>Variable</th><th>Description</th></tr></thead>
<tbody>

<tr class="odd"><td><code>I</code> (uint8 image)</td>
<td>Image to show where mask should be applied </td></tr>
<tr class="odd"><td><code>Method</code> (string)</td>
<td>Feature type (default: 'SIFT') </td></tr>

</tbody>
</table>

### Returns 
<table>
<colgroup><col width="25%" /><col width="75%" /></colgroup>
<thead><tr class="header"><th>Variable</th><th>Description</th></tr></thead>
<tbody>

<tr class="odd"><td><code>Points</code> (SIFTPoints)</td>
<td> stored SIFT interest points (or whichever method chosen)</td></tr>

</tbody>
</table>

Allowed feature types: `SIFT`, `SURF`, `BRISK`, `ORB`, `KAZE`

## Example 1
    I = readimage('DATA/20211215_Torrey/01/DJI_0001.JPG');
    I = im2gray(I);
    [Points] = detectFeatures(I, 'SIFT');

## Citation Info 
github.com/AthinaLange/UAV_automated_rectification <br/>
Jan 2024; 


