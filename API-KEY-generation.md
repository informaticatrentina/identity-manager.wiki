In order to use the Identity Manager, an app needs its own API KEY. 
The API KEY needs to be added in the Identity Manager in the `apps` collection.
This can be done in different ways

`$ mongoimport -d identity_manager -c apps --username user --password pass --jsonArray --file apikey.json`

`apikey.json` file content needs to be something like:

```json
{
  "name" : "pianosalute",
  "token" : "aRanDomSTring",
  "description" : "pianosalute.partecipa.tn.it"
}
```

or in Mongo shell (easier):

```
> use identity_manager
> db.apps.insert({"name" : "pianosalute", "token" : "aRanDomSTring", "description" : "pianosalute.partecipa.tn.it"})
```

### Utilities

* random string generation

  `$ cat /dev/urandom | tr -dc 'a-zA-Z0-9' | fold -w 16 | head -n 10`

* timestamp generation

  `$ date +%s`