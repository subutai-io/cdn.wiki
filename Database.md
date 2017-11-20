![db](https://user-images.githubusercontent.com/5517490/32818664-d029e574-c9ee-11e7-9b86-60ce3121ae9f.png)

Gorjun uses [bolt](https://github.com/boltdb/bolt). [Bolt](https://godoc.org/github.com/boltdb/bolt) an embedded key/value database for Go. Bucket is table in bolt. 

Gorjun database directory is /opt/gorjun/data/db/my.db. If it not exist it will created automatically. Before create directory opt/gorjun.

* **MyBucket** - store information about all files in Gorjun. _**Here key - is a file UUID.**_ 
* **Users** - store all users registered in the system. **_Key is a username, the value is a bucket with_** multiple GPG-keys. 
* **SearchIndex** - store a search index for fast accessing artifacts. **_Key - filename, value - bucket with files UUIDs._** 
* **Tokens** - store authentication tokens for user sessions. **_Key - token, value bucket with username and date of creation._** 
* **AuthID** - store AuthID(random string) that user should sign to get token. **_Key - authID, value - username._**
* **Tags** - another search index that is used to group templates by tags. _**Key - tag, value - template UUIDs**_

**Working with Tokens**