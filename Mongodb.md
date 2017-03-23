### Mongodb on AWS Server Note 👍 
-- How do I access mongo shell? 
+ mongo -> error: Failed global initialization: BadValue Invalid or no user locale set. Please ensure LANG and/or LC_* environment variables are set correctly.
+ run this on your terminal "export LC_ALL=C"

-- Mongodb shell
+ db : To display the database you are using
+ use <database> : To switch databases
+ show dbs : To list the available databases
+ db.getCollection("users").find(); ...

-- Connect server with pem file 👍 
+ http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/AccessingInstancesLinux.html
+ ssh -i /Users/admin/Downloads/gamesns.pem ec2-user@52.196.182.63

-- [Log on AWS Server using PM2 logs](https://futurestud.io/tutorials/pm2-log-handling)

-- Complex Aggregate 
var game_ids = [];

db.getCollection('games').aggregate([
    {
      $lookup:
        {
          from: "users",
          localField: "user_id",
          foreignField: "_id",
          as: "users_docs"
        }
   },
   {
      $match: { "users_docs": [] }
   }
]).forEach( function(myDoc) { 
    game_ids.push(myDoc._id);
} );

db.getCollection('games').remove({_id:{$in: game_ids}});  


