
<table>
  <tr font="bold">
    <th>Method</th>
    <th>Route</th>
    <th>Params</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>POST</td>
    <td>/user</td>
    <td><pre> json <br/> { <br/>     "name": "name", <br/>     "image": "path-to-file" <br/> } </pre></td>
    <td>creates a new user</td>
  </tr>
<tr>
    <td>GET</td>
    <td>/allUsers</td>
    <td>none</td>
    <td>returns all users</td>
  </tr>
<tr>
    <td>GET</td>
    <td>/user/[user_id]</td>
    <td>user_id</td>
    <td>given user_id, returns user</td>
  </tr>
</table>

