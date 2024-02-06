`select_timezone` returns timezone from user selection (based on MATLAB timezones)
## Syntax
    [timezone] = select_timezone
## Description

### Args


### Returns 
<table>
<colgroup><col width="25%" /><col width="75%" /></colgroup>
<thead><tr class="header"><th>Variable</th><th>Description</th></tr></thead>
<tbody>

<tr class="odd"><td><code>timezone</code> (string)</td>
<td>user-selected Internet Assigned Numbers Authority (IANA) time zone accepted by the datetime function </td></tr>

</tbody>
</table>

Can be used to define the timezone of a MATLAB datetime variable: datetime_variabel.TimeZone = timezone.
See [MATLAB timezones](https://www.mathworks.com/help/matlab/ref/timezones.html) for list of
timezones.

## Example 1
    [timezone] = select_timezone;
    datetime('now', 'TimeZone', timezone)


### Example of `select_timezone'
![select_timezone_example](https://github.com/AthinaLange/UAV_automated_rectification/blob/main/docs/select_timezone_example.png)


 

## Citation Info 
github.com/AthinaLange/UAV_automated_rectification <br/>
Nov 2023;