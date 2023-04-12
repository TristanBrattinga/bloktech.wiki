Write about how you structured your server and the client / server flow.

How does the client / server flow work in your application?

What data gets send form the client to the server?

What do you do with the data on the server? (clean / filter etc.)

How did you structure your routes (did you mvc)?

# Application Structure 🏢  

For my application structure I have

## Client-server Flow ↔️ 



There are the steps of the client-server flow:

<img src="https://user-images.githubusercontent.com/96078643/231589151-7a27ad66-aecf-466f-8e94-3a5040a35777.png" height="400px">

1. The client sends a request to the server in the form of an HTTP request. This can be registrating, logging in or deleting a user. All of these requests happen through forms on the client-side.
2. The server receives the request and processes it, performing any necessary actions and returning a response to the client.
3. The client receives the response and processes it, displaying the result to the user or taking some other action based on the response.

## Data 🔢 

With my feature you can register, login and delete a user. With HTTP requests a user can send data to the database. This happens through forms on the client-side. 

## File structure & MVC ♻️ 

Down below you can see my file structure. I am using [MVC](https://developer.mozilla.org/en-US/docs/Glossary/MVC)(Model-View-Control) for the file structure of my application. 

<img src="https://user-images.githubusercontent.com/96078643/231580895-419d1e60-9638-46e0-a0e7-88cd1a5f5987.jpg" height="500px">


