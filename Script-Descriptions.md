# Script Descriptions

<table>
<colgroup>
<col width="17%" />
<col width="82%" />
</colgroup>
<thead>
<tr class="header">
<th>Scripts</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><code> UAV_rectification </code></td>
<td>The main code. Used to rectify and generate data products for user-selected days. </td>
</tr>
<tr class="odd">
<td><code>input_day_flight_data</code></td>
<td>Requires user input. Obtains camera intrinsics and initial extrinsics and grid locations to extract products. Requires exiftool. </td>
</tr>
<tr class="even">
<td><code>extract_images_from_UAV</code></td>
<td><code>extract_images_from_UAV</code> extracts images from video files at specified frame rates for all flights on specified processing days. Requires ffmpeg.</td>
</tr>
<tr class="odd">
<td><code>run_extrinsics</code></td>
<td>Determines changing camera projection using feature detection algorithms (default: SIFT Features). </td>
</tr>
<tr class="even">
<td><code>get_products</code></td>
<td>Extracts pixels at grid locations from camera projection to generate data products. </td>
</tr>
</tbody>
</table>