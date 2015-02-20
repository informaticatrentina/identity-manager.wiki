In order to use the Identity Manager, an app needs its own API KEY
The API KEY needs to be added in the Identity Manager in the `apps` collection:
This can be done in different ways

`$ mongoimport -d identity-manager -c apps --username user --password pass --jsonArray --file apikey.json`

`apikey.json` file content needs to be something like:
`
{
  "name" : "New site",
  "token" : "ylk4fgweaadbdsnb",
  "description" : "new site"
}
`

{
  "_id" : ObjectId("5462cfecc7513a4f52369578"),
  "name" : "sanita",
  "token" : "ylk4fgweaadbdsnb",
  "description" : "sanita"
}



or in Mongo shell:
`> db.apps.insert({"name" : "New site", "token" : "ylk4fgweaadbdsnbakjsksjaksjak", "description" : "new site"})`