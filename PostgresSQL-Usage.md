  ### **docker-compose exec web rails console**
  'will start the rails console'
* ###  List contents of table use command Tablename.all in the rails console
    ex. User.all in rails console will display all of the rows for the User table
  ###  irb(main):001:0> User.all
  ###  User Load (1.3ms)  SELECT  "users".* FROM "users" LIMIT   [["LIMIT", 11]]
  ```=> #<ActiveRecord::Relation #<User id: 1, email: "joe@domain.com", created_at: "2019-01-20 09:34:41", updated_at: "2018-01-20 09:34:41", username: "Joe@RLC", first_name: "Bob", last_name: "Domain", profile_photo: nil, interests: nil, is_admin: false>,
 #<User id: 2, email: "bob@domain.com", created_at: "2018-04-27 09:34:41", updated_at: "2018-04-27 09:34:41", username: "Bob@RLC", first_name: "Bob", last_name: "Domain", profile_photo: nil, interests: nil, is_admin: false>```

* ### List columns of table
  ### irb(main):004:0> User.new
  => #<User id: nil, email: "", created_at: nil, updated_at: nil, username: nil, first_name: nil, last_name: nil, profile_photo: nil, interests: nil, is_admin: false>

* ### Display number of rows in table
  ### irb(main):006:0> User.count
   (0.6ms)  SELECT COUNT(*) FROM "users"
=> 2

* ### Display row with specific userid
  ### irb(main):008:0> User.find(2)
  User Load (0.3ms)  SELECT  "users".* FROM "users" WHERE "users"."id" = $1 LIMIT $2  [["id", 2], ["LIMIT", 1]]
=> #<User id: 2, email: "joe@domain.com", created_at: "2019-01-20 09:34:41", updated_at: "2018-01-20 09:34:41", username: "Joe@RLC", first_name: "Bob", last_name: "Domain", profile_photo: nil, interests: nil, is_admin: false>

