![db](https://user-images.githubusercontent.com/5517490/32818664-d029e574-c9ee-11e7-9b86-60ce3121ae9f.png)

Gorjun uses [bolt](https://github.com/boltdb/bolt). [Bolt](https://godoc.org/github.com/boltdb/bolt) an embedded key/value database for Go. Bucket is table in bolt. 

Gorjun database directory is /opt/gorjun/data/db/my.db. If it not exist it will created automatically. Before create directory opt/gorjun. 

/opt/gorjun/data/files - store all files of project.

Connection timeout of database is 3 seconds. 

Tool for DB administration - [Keylord](https://protonail.com/)

* **MyBucket** - store information about all files in Gorjun. _**Here key - is a file UUID.**_ 
* **Users** - store all users registered in the system. **_Key is a username, the value is a bucket with_** multiple GPG-keys. 
* **SearchIndex** - store a search index for fast accessing artifacts. **_Key - filename, value - bucket with files UUIDs._** 
* **Tokens** - store authentication tokens for user sessions. **_Key - token, value bucket with username and date of creation._** 
* **AuthID** - store AuthID(random string) that user should sign to get token. **_Key - authID, value - username._**
* **Tags** - another search index that is used to group templates by tags. _**Key - tag, value - template UUIDs**_

**Transactions**

`db.Update` - read-write transactions

`db.View` - read-only transactions

**Writing/Deleting records about file in DB**

Gorjun puts all file information to DB and puts all files to /opt/gorjun/data/files.

1. Associate files with user
2. Create new record about file and adding search index for files
3. Add owners, shares and tags to files

**Users**

1. How create bucket to new user?

`b := tx.Bucket(users).Bucket([]byte(user))`

2. How put keys to user?

`b := b.CreateBucketIfNotExists([]byte("keys"))`
`b.Put(key, nil)`

**Working with Tokens**


1. How to get tokens?

`b := tx.Bucket(tokens).Bucket([]byte(token))`

As you see above **tokens** is bucket that store token as key,  value bucket with username and date of creation. **Token** is key.

2. How to put values?

`b.Put([]byte("name"), []byte(name))`

`b.Put([]byte("date"), now)`

3. How to get date and username for token?
After assign bucket to `b`, we can get value by keys.

`b.Get([]byte("date"))`

`b.Get([]byte("name"))`