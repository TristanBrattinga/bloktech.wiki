Write about how you structured your server and the client / server flow.


How did you structure your routes (did you mvc)?

# Application Structure 🏢  

## Client-server Flow ↔️ 






<img src="https://user-images.githubusercontent.com/96078643/231589151-7a27ad66-aecf-466f-8e94-3a5040a35777.png" height="350px">

<sub>Madooei, A. (z.d.). Client-server Application - OOSE. https://madooei.github.io/cs421_sp20_homepage/client-server-app/</sub>

There are the steps of the client-server flow:

1. The client sends a request to the server in the form of an HTTP request. This can be registrating, logging in or deleting a user. All of these requests happen through forms on the client-side.
2. The server receives the request and processes it, performing any necessary actions and returning a response to the client.
3. The client receives the response and processes it, displaying the result to the user or taking some other action based on the response.

## Data 🔢 

With HTTP requests a client can send, request, modify and delete data from the database. In my application this happens through forms and buttons on the client-side. 

Since my feature is registrating a user there is not much data being sent from the client to the server. The user fills in the required information on the registration page and this data gets sent to the MongoDB database. If the user and their data is succesfully saved to the database, they can go on to logging in. When a user wants to log in to their account, the data from the database is requested and compared to the information filled in by the user in the login form. If the filled in email and password match, the user gets logged in to their account. 

I also made it possible to delete an account. The user must click a button and then will be asked to fill in their password. When the password matches the password in the database, the users account will be deleted. The data will be removed from the MongoDB database.

## File structure & MVC ♻️ 

In my server.js file I configured routes for the index and the user. In the index route I simply handle the index page of my application. From here you can go to the user route where you can register and log in. In the user route I have get and post routes for registrating, logging in and deleting the user. I split up the user routes using controllers. So the registration part and the login part have their own controller.

Down below you can see my file structure. I am using [MVC](https://developer.mozilla.org/en-US/docs/Glossary/MVC)(Model-View-Control) for the file structure of my application. 

<img src="https://user-images.githubusercontent.com/96078643/231580895-419d1e60-9638-46e0-a0e7-88cd1a5f5987.jpg" height="500px">


