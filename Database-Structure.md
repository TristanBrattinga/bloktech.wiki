# Database Structure 

## Datatypes 
The only datatypes that my application uses are strings. Everything the user sends is information about themselves. The input types are made up of text, date, email and password. All these input types will be converted into strings which will be sent to the database. In my case there is no use of integers, booleans or other datatypes.

Here you can see my registration form. This is an EJS template being rendered to the client.

<img width="569" alt="Schermafbeelding 2023-04-13 002327" src="https://user-images.githubusercontent.com/96078643/231599274-0127ca9c-6181-4dd1-be90-905e537dd89b.png">


## Mongoose 
I did some research about datamodels and I found out that mongoose is really good for the moddeling of your data. You can perform more actions on the data and specify a lot of requirements. Mongoose also has simplified data modeling through built-in validation,easy schema definition, middleware support, and a powerful querying API. These features can help to improve data quality, organize and manage data more effectively, add custom logic, and extract insights from data.

Down below you can see the mongoose [userSchema.js](https://github.com/TristanBrattinga/bloktech/blob/main/models/userModel.js) file I am using to model the data filled in by the user on the client-side.

<img width="332" alt="Schermafbeelding 2023-04-13 000819" src="https://user-images.githubusercontent.com/96078643/231598370-b4ccd48b-1740-4219-88ee-019cb2aab7e4.png">


## Collections

<img width="209" alt="Schermafbeelding 2023-04-13 001216" src="https://user-images.githubusercontent.com/96078643/231597603-3c54cc2f-d9f0-4a56-bbf3-87e48d94c049.png">

I have used two different collections for my application. I made a user collection and a sessions collection. In the user collection the user information is being stored and in the sessions collection the session of the logged in user is being stored.

## MongoDB overview

### Document structure

Below you can see how the documents are structured in MongoDB using mongoose. Here you can see that everything in the database is a string.

<img width="514" alt="Schermafbeelding 2023-04-13 000726" src="https://user-images.githubusercontent.com/96078643/231597385-57fefb01-97ca-47ee-85a6-6ca25447316b.png">
