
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
<tr>
    <td>GET</td>
    <td>/people</td>
    <td>none</td>
    <td>Returns an array of all people within the database. </td>
   </tr>
<tr>
    <td>GET</td>
    <td>/people/known</td>
    <td>none</td>
    <td>Returns an array of all known people within the database. </td>
   </tr>
<tr>
    <td>GET</td>
    <td>/people/unknown</td>
    <td>none</td>
    <td>Returns an array of all unknown people within the database. </td>
   </tr>
<tr>
    <td>POST</td>
    <td>/people/known</td>
    <td><pre> json <br/> { <br/>     "name": "name", <br/>     "img": "path-to-file" <br/>     "npy": "npy", <br/>  } 
              </pre></td>
    <td>Given a name, path to a file and npy, create a new known person in the database </td>
   </tr>
<tr>
    <td>POST</td>
    <td>/people/unknown</td>
    <td><pre> json <br/> { <br/>"img": "path-to-file" <br/>     "npy": "npy", <br/>  } 
              </pre></td>
    <td>Given a path to a file and npy, create a new unknown person in the database </td>
   </tr>
<tr>
    <td>GET</td>
    <td>/seen/<s_time>/<f_time></td>
    <td>"s_time": string <br/>     "f_time": string, <br/> </td>
    <td>Given a starting and finishing time, return a list of all people seen in that time frame</td>
   </tr>
<tr>
    <td>PUT</td>
    <td>/seen/<ref_id></td>
    <td><pre> json <br/> { <br/>    "ref_id": string <br/>} 
              </pre></td>
    <td>Given a reference id, add a new seen node in the database with the id and current time stamp</td>
   </tr>
<tr>
    <td>GET</td>
    <td>/seen</td>
    <td>none</td>
    <td>Return a list of all the seen nodes</td>
   </tr>
<tr>
    <td>POST</td>
    <td>/authorized</td>
    <td><pre> json <br/> { <br/>    "data": string <br/>     "ref_id": string, <br/>  } 
              </pre></td>
    <td>Given a date and reference id, create a new authorized node in the database</td>
   </tr>
<tr>
    <td>DELETE</td>
    <td>/authorized/<ref_id></td>
    <td>"ref_id": string</td>
    <td>Given a reference id, delete that node from the database of authorized people</td>
   </tr>
<tr>
    <td>GET</td>
    <td>/authorized</td>
    <td>none</td>
    <td>Return a list of all authorized </td>
   </tr>
<tr>
    <td>POST</td>
    <td>/unauthoirzed</td>
    <td><pre> json <br/> { <br/>    "data": string <br/>     "ref_id": string, <br/>  } 
              </pre></td>
    <td>Given a json object with data and a reference id, add a new unauthorized node to the database</td>
   </tr>
<tr>
    <td>DELETE</td>
    <td>/unauthorized/<ref_id></td>
    <td>"ref_id": string</td>
    <td>Given a reference id, delete that node from the database of unauthorized people</td>
   </tr>
<tr>
    <td>GET</td>
    <td>/unauthorized</td>
    <td>none</td>
    <td>Return a list of all unauthorized </td>
   </tr>
<tr>
    <td>GET</td>
    <td>/unauthorized/<ref_id></td>
    <td>ref_id: string</td>
    <td>Given a reference id, search the unauthorized database for the reference id. Return true if found, else false</td>
   </tr>
<tr>
    <td>GET</td>
    <td>/alerts/<s_time>/<f_time></td>
    <td>s_time: string, f_time: string</td>
    <td>Given a start and finish time, return alerts created within the time interval</td>
   </tr>
<tr>
    <td>PUT</td>
    <td>/alerts/$(<ref_id>)</td>
    <td>"ref_id": string</td>
    <td>Given a reference id, create a new alert for that id and store it in the database. Return the alert.</td>
   </tr>

</table>

