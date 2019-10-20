## Programmer Reference
This page contains random notes on how to add new features

### Routers
General pattern to add a new router (Handler for a specific URL), is to create a new .go file under routers. This file should follow the pattern
```
package routers

import (
	"go-image-board/logging"
	"net/http"

	"github.com/gorilla/mux"
)

//ResourceRouter handles requests to /xxx
func XxxRouter(responseWriter http.ResponseWriter, request *http.Request) {
	urlVariables := mux.Vars(request)
	logging.LogInterface.WriteLog("ContentRouter", "GetCoreResource", "*", "SUCCESS", []string{"Someone accessed xxx"})
	//etc
}
```
Then activate the router function by adding it to gib.go's main() under the //Add routers comment
```
requestRouter.HandleFunc("/xxx", routers.XxxRouter)
```

### Images/Thumbnails
All functions that generate a thumbnail or serve an uploaded image are stored in resourcesrouters.go. To add a new image format to support, add it's handler to the import of resourcesrouters.go.
```
import (
...
_ "golang.org/x/image/webp"
...
)
```

### Add new database function
First update the dbinterface in dbinterface.go. Then implement the new interface in /plugins/mariadbplugin. That folder contains all the functions for directly communicating with the MariaDB. The files are named after and loosely contain functions based on which section of the database they interact with. MariaDBPlugin.go contains the database install/upgrade code and versioning. 

Since the database is based on an interface someone could program another database that implements the interface and replace MariaDB. After a new implementation of the interface is created, swap out the database in the main() function under the `//Initialize DB Connection` comment.

### Update Database Schema
1. In MariaDBPlugin.go, update the performFreshDBInstall() function to reflect new schema.
2. Increment database version number in performFreshDBInstall() as well, and the currentDBVersion variable in same file
3. Update InitDatabase() to add schema update code to upgrade a pre-existing database to the new schema
4. Update GetPluginInformation() to a new display version
5. If schema update code could not be added and schema changes are not backwards compatible, increment minSupportedDBVersion variable. This will prompt user action.

### To add a new metatag

Metatags come in 2 varieties. Plain and complex. These tags can also be limited to collection queries and image queries. 

For plain image metatags:
These queries tend to query the Images table. Things like score, rating, etc.
1. Update parseMetaTags() in TagQueryFunctions.go, note that the tag.Name should be the same name used in the database, not the name used in the query
As long as the limitations are adhered to, then this is the only change necessary outside of the schema changes.
2. To add to a form though so the value can be changed, you need to update ImageInformation struct and add a new property for the metatag
3. Update GetImage() function to return new information as part of ImageInformation object it returns
4. Edit Image.html template, and add a new form to change the metatag
5. Update database interface and add a function to change the column in the images table for the tag
6. Implement the new interface in MariaDBPlugin
7. Update the relevant router that the form will send the change request to

For complex image metatags:
1. Update parseMetaTags() in TagQueryFunctions.go. Mark the tag as complex and ensure the comparator used is valid. If you need to convert the value of the user input, ensure you do so. (ToAdd.MetaValue)
2. Update SearchImages in ImageSearchFunctions.go to support your new tag.

Context:
The parseMetaTags() function has a CollectionContext. This is set to true, if the user is querying for a collection. This can be used to validate certain tags that only work for one queries that only work either against images or collections.