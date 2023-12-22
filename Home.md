# Welcome to the DataRepProject2023 wiki!

***

This is a project I had to work on for my Data Representation and Querying Module.
This is a MERN application. MERN = (Mongo, Express, React, Node).

The application I made was a ripoff Amazon website called NotAmazon. 
This app allows you to create, read, update and delete (CRUD) data to and from an external MongoDB database.
All data is sent and received from a database in https://www.mongodb.com/atlas/database.

***

## Home Page
When the user first starts up the app they are greeted to this page.
![homepage](https://github.com/EoinConcannon/DataRepProject2023/assets/101334026/1adbd28a-2119-4ee4-b05e-f2d2ba298f3f)
There is nothing really of note here except for the navbar which allows the user to navigate to other parts of the single page application.

***

## Catalogue
The catalogue page displays data from the MongoDB database. 
<br>
The product name, image of product, price and stock are all displayed. The ID of the object is also displayed here, the ID being the ID MongoDB assigns to it.
<br>
There is a purchase button which should decrement the stock by one.
![catalogue](https://github.com/EoinConcannon/DataRepProject2023/assets/101334026/4fc7da6b-c139-4457-81c2-f027251dca4b)

***

## Edit Catalogue
The edit catalogue page has a similar layout to the catalogue page.
<br>
In this page you can edit and delete data from the database.
![editCatalogue](https://github.com/EoinConcannon/DataRepProject2023/assets/101334026/a8a6a862-c806-4b8e-a00b-b9cdad6e4df8)
<br>
### Clicking On Edit
Clicking on edit takes you to the "update" page. This page allows you to edit and change the values of data.
![update](https://github.com/EoinConcannon/DataRepProject2023/assets/101334026/dcaa7c90-6cea-41e1-b490-0c6fa55b12bf)

![updated](https://github.com/EoinConcannon/DataRepProject2023/assets/101334026/65785017-206f-4d9f-af88-0a96df7be1e2)
<br>
### Clicking On Delete
Clicking on delete button deletes the data from the mongoDB database.
![deleted](https://github.com/EoinConcannon/DataRepProject2023/assets/101334026/aadb05d6-422f-4a3b-8789-b4daddb7fe33)
<br>
Coca-cola was deleted from the database.

***

## Add Products
The add products page allows you to create and send data to the database.
<br>
![addProduct](https://github.com/EoinConcannon/DataRepProject2023/assets/101334026/04fde952-d142-4603-8c69-e880f3b25dba)
![added](https://github.com/EoinConcannon/DataRepProject2023/assets/101334026/29014848-43f2-4942-85e4-b79b66f5a1cf)
<br>
Coca cola was added to the database. All new data will appear at the bottom of the catalogue.

***

![database](https://github.com/EoinConcannon/DataRepProject2023/assets/101334026/47655a69-aa10-4940-8890-e375b532b35a)
<br>
### This is what the database looks like over at https://www.mongodb.com/atlas/database.

