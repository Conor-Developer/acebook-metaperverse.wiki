This wiki page is here to give a brief idea of MongoDB Compass, Mongoose & how we use both to save data for our Acebook website.

## MongoDB Compass ##

To view our local changes we used MongoDB Compass since tablePlus was not built for viewing Mongo (currently in beta), this can can be downloaded [here](https://www.mongodb.com/try/download/compass). Once downloaded & opened, it prompts you to create a new connection with a **URI** (Uniform Resource Identifier), ours being the following:

`mongodb://127.0.0.1/acebook_test`

Navigate using the left column of the app to view different collections (equivalent of database table).


## Mongoose ##

Mongoose is an **ODM** (Object Data Modeling) library for MongoDB and Node. js.

It is used to translate between objects in code and the representation of those objects in MongoDB. Mongoose makes editing a document-oriented database easy, directly through your software files. If we wanted to set this up from scratch, [this guide](https://mongoosejs.com/docs/index.html) covers the basics.

### Schemas ###

A schema is an object that defines the the structure and contents of our data & collections. For example our User collection schema currently looks like this within the model:

![schema](https://i.imgur.com/uATq4Nm.png)

Once Mongoose is setup and required within the code, a collection can be added and edited through this block and will be visible on any future objects added. 


## Resources ##

- [schema example](https://kb.objectrocket.com/mongo-db/a-nodejs-mongoose-schema-example-1204)