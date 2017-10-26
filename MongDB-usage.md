How to use Mongodb

===install Mongodb===
```
brew update
brew install mongodb
mkdir -p /data/db
```
===use Mongodb
```
sudo mongod &
mongo
>show dbs
>use test  //create database
>db.restaurants.insert(    //insert document into collection:restaurants
		{
			"Employeeid" : 1,
			"EmployeeName" : "Martin"
		}
	)
>db.restaurants.find()    //query data
```

