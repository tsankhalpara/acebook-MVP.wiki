### Add the Users table
Create the migrate file

> $ bin/rails generate model Users email:string name:string password:string


Note: 
1. we used the string here, as at this moment string works fine, not quite sure varchar is recognised in the rails app. 
2. Timestamps ( created_at and updated_at) is created by default ;

Create the table according to the migrate file. 
> $ bin/rails db:migrate



### Update the Posts Table to introduce foreign key ( Users.id)

.  we don’t manually change the de/schema.rb file

Update table

Referece: [Add a reference column migration in Rails 4 - Stack Overflow](https://stackoverflow.com/questions/22815009/add-a-reference-column-migration-in-rails-4)

> $ rails g migration AddUsersToPosts users:references


