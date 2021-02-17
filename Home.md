CUPS Roadmap
============

This page documents the plans for future OpenPrinting CUPS feature releases. The following high level changes are currently under consideration:

- [Removal of Deprecated Features](#removal-of-deprecated-features)
- [libcups Changes](#libcups-changes)
- [cupsd Changes](#cupsd-changes)

<table summary="CUPS Feature Roadmap">
<caption>CUPS Feature Roadmap</caption>
<thead>
  <tr><th>Feature</th><th>v2.4</th><th>v3.0</th><th>vFUTURE</th></tr>
</thead>
<tbody>
  <tr><td>Kerberos Authentication</td> <td>DEPRECATE</td>  <td>REMOVE</td>   <td></td></tr>
  <tr><td>OAuth Authentication</td>    <td>ADD</td>        <td></td>         <td></td></tr>
  <tr><td>PPD API</td>                 <td>deprecated</td> <td>REMOVE</td>   <td></td></tr>
  <tr><td>Printer Drivers</td>         <td>deprecated</td> <td>REMOVE</td>   <td></td></tr>
  <tr><td>Raw Queues</td>              <td>deprecated</td> <td>REMOVE</td>   <td></td></tr>
  <tr><td>cups-config</td>             <td>DEPRECATE</td>  <td>REMOVE</td>   <td></td></tr>
  <tr><td>pkg-config support</td>      <td>ADD</td>        <td></td>         <td></td></tr>
  <tr><td>Local Server</td>            <td></td>           <td>ADD</td>      <td></td></tr>
  <tr><td>Sharing Server</td>          <td></td>           <td>ADD</td>      <td></td></tr>
  <tr><td>New Web Interface</td>       <td></td>           <td>ADD</td>      <td></td></tr>
  <tr><td>OpenSSL support</td>         <td>consider</td>   <td>consider</td> <td>consider</td></tr>
  <tr><td>GNU TLS support</td>         <td>consider</td>   <td>consider</td> <td>consider</td></tr>
  <tr><td>X.509 for containers</td>    <td>consider</td>   <td>consider</td> <td>consider</td></tr>
</tbody>
</table>


Removal of Deprecated Features/API
----------------------------------

- `cups-config` script (replaced by pkg-config in 2.4.0)
- Printer drivers and raw queues (replaced by Printer Applications)
- PPD API functions
- Kerberos support


libcups Changes
---------------

- Investigate using OpenSSL in addition to/instead of GNU TLS
- Better support for X.509 certificates with snaps?


cupsd Changes
-------------

- Rewrite/update for use as the local (per-user) spooler
- Update web interface to be in-process for the sharing spooler
- All IPP job processing
- Maybe use PAPPL?

