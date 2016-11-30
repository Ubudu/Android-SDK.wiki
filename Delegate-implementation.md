The application may implement a delegate object to intercept the processing and notifications upon area entered or exited events.

There is one delegate interface:

    UbuduAreaDelegate             UbuduAreaManager

An `UbuduAreaDelegate` can be configured with the

    com.ubudu.sdk.UbuduAreaManager#setAreaDelegate

method, for all the managers. Then this delegate will receive generic `com.ubudu.sdk.UbuduArea` classes which can be casted to `UbuduBeaconRegion` or `UbuduGeofence`.

### Operation modes

<table>
<colgroup>
<col width="34%" />
<col width="19%" />
<col width="46%" />
</colgroup>
<thead>
<tr class="header">
<th align="left">automatic notification sending is enabled</th>
<th align="left">delegate</th>
<th align="left">result</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td align="left"><blockquote>
<p>false</p>
</blockquote></td>
<td align="left"><blockquote>
<p>null</p>
</blockquote></td>
<td align="left"><blockquote>
<p>actions can't be taken</p>
</blockquote></td>
</tr>
<tr class="even">
<td align="left"><blockquote>
<p>false</p>
</blockquote></td>
<td align="left"><blockquote>
<p>delegate</p>
</blockquote></td>
<td align="left"><blockquote>
<p>actions are forwared to the delegate</p>
</blockquote></td>
</tr>
<tr class="odd">
<td align="left"><blockquote>
<p>true</p>
</blockquote></td>
<td align="left"><blockquote>
<p>null</p>
</blockquote></td>
<td align="left"><blockquote>
<p>actions are taken automatically</p>
</blockquote></td>
</tr>
<tr class="even">
<td align="left"><blockquote>
<p>true</p>
</blockquote></td>
<td align="left"><blockquote>
<p>delegate</p>
</blockquote></td>
<td align="left"><blockquote>
<p>actions are taken automatically</p>
</blockquote></td>
</tr>
</tbody>
</table>
