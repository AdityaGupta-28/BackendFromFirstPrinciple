#### workflow of request 

first request reach to dns server(if chaching is not available) then dns resolution is done as a result we get ip-address correspondance to that domain or hostname;

Step-2- 
The request reach Aws to firewall (security groups) which determines which ports are allowed to be accessible.

step -3
After on ward request reach to ec2 instance then afterward reverse proxy (nignix) comes in to role

step - 4
At the end server serves the files, like html, javascript, json, css and many more;


#### Why not we can put backend logic along with frontend ?
1. Security reason ( it might be possible some logic is there in the backend which might fetch our data).

2. Cors ( browser allows to call api within same ip address)

3. Database ( server maintains persistant connection to database using database pool which is not possible for frontend to maintain and again and again establishing connection overwhelmed the )

4. Computational power

5. often server need to access files,and underlying architectur  which is not possible using frontend.