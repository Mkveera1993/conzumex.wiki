
<table style="width:100%">
  <tr>
    <th>URL</th>
    <th>METHOD</th> 
    <th>Login Required</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>http://localhost:3000/api/v1/users/</td>
    <td>GET</td>
    <td>Yes</td>
    <td>it will return all users based on query</td>
  </tr>
    <tr>
    <td>http://localhost:3000/api/v1/users/{{_id}}</td>
    <td>GET</td>
    <td>Yes</td>
    <td>it will return a user based _id </td>
  </tr>
    <tr>
    <td>http://localhost:3000/api/v1/users/</td>
    <td>POST</td>
    <td>No</td>
    <td>it will update User and fields are [username,password,age] </td>
  </tr>
 <tr>
    <td>http://localhost:3000/api/v1/users/{{_id}}</td>
    <td>DELETE</td>
    <td>YES</td>
    <td>it will delete  User based on _id  </td>
  </tr>
 <tr>
    <td>http://localhost:3000/api/v1/hotels/</td>
    <td>GET</td>
    <td>Yes</td>
    <td>it will return all hotels based on query </td>
  </tr>
    <tr>
    <td>http://localhost:3000/api/v1/hotels/{{_id}}</td>
    <td>GET</td>
    <td>Yes</td>
    <td>it will return a hotel based _id </td>
  </tr>
    <tr>
    <td>http://localhost:3000/api/v1/hotels/</td>
    <td>POST</td>
    <td>Yes</td>
    <td>it will create new Hotel and fields are [name,user,place] </td>
  </tr>
<tr>
    <td>http://localhost:3000/api/v1/hotels/{{_id}}</td>
    <td>PUT</td>
    <td>Yes</td>
    <td>it will update Hotel and fields are [name,user,place] </td>
  </tr>
 <tr>
    <td>http://localhost:3000/api/v1/hotels/{{_id}}</td>
    <td>DELETE</td>
    <td>Yes</td>
    <td>it will delete  Hotel based on _id  </td>
  </tr>
<tr>
    <td>http://localhost:3000/api/v1/dishes/</td>
    <td>GET</td>
    <td>Yes</td>
    <td>it will return all Dishes based on query </td>
  </tr>
    <tr>
    <td>http://localhost:3000/api/v1/dishes/{{_id}}</td>
    <td>GET</td>
    <td>Yes</td>
    <td>it will return a Dish based on  _id </td>
  </tr>
    <tr>
    <td>http://localhost:3000/api/v1/dishes/</td>
    <td>POST</td>
    <td>Yes</td>
    <td>it will create new Dish and fields are [name,user,hotel,price] </td>
  </tr>
<tr>
    <td>http://localhost:3000/api/v1/dishes/{{_id}}</td>
    <td>PUT</td>
    <td>Yes</td>
    <td>it will update Dish based on _id and fields are [name,user,hotel,price] </td>
  </tr>
 <tr>
    <td>http://localhost:3000/api/v1/dishes/{{_id}}</td>
    <td>DELETE</td>
    <td>Yes</td>
    <td>it will delete  Dish based on _id  </td>
  </tr>
</table>