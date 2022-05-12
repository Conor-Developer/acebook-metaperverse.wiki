The database created in MongoDB was not accessible on the Heroku server as they were locally stored on the computer. In order to get around this we needed to use MongoDB Atlas, a cloud database hosting software created by MongoDB. The process of migrating the databases and connecting MongoDB Atlas to [Acebook Metaperverse](https://acebook-metaperverse.herokuapp.com/) included the following steps.

**1. Create an account with MongDB Atlas and configure the cloud server**

To create a MongoDB cluster (server) in Atlas, follow these steps.

1. Log in to your MongoDB Atlas account at https://cloud.mongodb.com.
2. Click on the “Create” button.
3. Choose your cluster type (dedicated, serverless, shared).
4. Choose your cloud provider and region.
5. Click on “Create cluster.”

**2. Export the MongoDB database**

In the command line of your project repo you must use the following code to export the MongoDB collections (tables) user and posts:

`mongoexport –db acebook-test –collection=users –out=users.json`

`mongoexport –db acebook-test –collection=posts –out=posts.json`

This creates the files users.json and posts.json in a folder called 'dump' in the root directory.

**3. Import the database to MongoDB**

On the command line run (this will need to be edited base in your file path):

`mongoimport --uri mongodb+srv://rupertpople:rupert56@cluster0.a9zs1.mongodb.net/acebook-test --collection Facebook-test --type json --file /Users/rupertpople/week8/acebook-metaperverse/dump/acebook_test/users.metadata.json`

`mongoimport --uri mongodb+srv://rupertpople:rupert56@cluster0.a9zs1.mongodb.net/acebook-test --collection Facebook-test --type json --file /Users/rupertpople/week8/acebook-metaperverse/dump/acebook_test/posts.metadata.json`

This pushes the tables to the database on the MongoDB Atlas server.

**4. Pointing the database towards Heroku**

In Heroku, go to the settings page tab on the acebook-metaperverse dashboard. Click Reveal Config Vars and create a key called MONGODB_URL with the value: `mongodb+srv://<username>:<password>@cluster0.a9zs1.mongodb.net/acebook-test?retryWrites=true&w=majority.`

Then your database should be set up on the cloud!

Edit: As our databases were initially empty, it may not have been necessary to export and import the database. If the local database had data that you wanted available on Heroku, then it would be needed.