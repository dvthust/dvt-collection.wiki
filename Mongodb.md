### Tutorial
* [MongoDB – Allow remote access](https://www.mkyong.com/mongodb/mongodb-allow-remote-access/)

### Mongodb on AWS Server Note 👍 
-- How do I access mongo shell? 
+ mongo -> error: Failed global initialization: BadValue Invalid or no user locale set. Please ensure LANG and/or LC_* environment variables are set correctly.
+ run this on your terminal "export LC_ALL=C"
##### mongodump & mongorestore
+ dump from server : mongodump --archive=echat.20173107.gz --gzip --db echat
+ restore from local : /Applications/mongodb/bin/mongorestore --gzip --archive=/Users/admin/Desktop/echat.20173107.gz --db echat
+ restore 1 bjson file: /Applications/mongodb/bin/mongorestore -d echat -c chats /Users/admin/Desktop/echat/chats.bson 

##### Mongodb shell
+ db : To display the database you are using
+ use <database> : To switch databases
+ show dbs : To list the available databases
+ db.getCollection("users").find(); ...

-- Connect server with pem file 👍 
+ http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/AccessingInstancesLinux.html
+ ssh -i /Users/admin/Downloads/gamesns.pem ec2-user@52.196.182.63

-- [Log on AWS Server using PM2 logs](https://futurestud.io/tutorials/pm2-log-handling)


