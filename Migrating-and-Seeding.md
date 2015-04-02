## What is the method that creates the initial values in the database? 
The Seed method

## Why is it important to ensure that records are added only when they do not already exist? Under what conditions would records already exist?
If you did not check if a record already existed you would add duplicate records. You would have pre-existing records if you were updating an existing database. 

## What are two methods you must run to migrate your database both forward and backward?
Seed() & AddOrUpdate()

