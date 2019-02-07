* ### Start the rails console
  **docker-compose exec web rails console**
 
* ###  List contents of table use command Tablename.all in the rails console
    ex. User.all in rails console will display all of the rows for the User table

  _irb(main):001:0>_  **User.all**

  **User Load (1.3ms)  SELECT  "users".* FROM "users" LIMIT**

  => #<ActiveRecord::Relation #<User id: 1, email: "joe@domain.com", created_at: "2019-01-20 09:34:41", updated_at: "2018-01-20 09:34:41", username: "Joe@RLC", first_name: "Bob", last_name: "Domain", profile_photo: nil, interests: nil, is_admin: false>,
  #<User id: 2, email: "bob@domain.com", created_at: "2018-04-27 09:34:41", updated_at: "2018-04-27 09:34:41", username: "Bob@RLC", first_name: "Bob", last_name: "Domain", profile_photo: nil, interests: nil, is_admin: false>

* ### List columns of table
  _irb(main):004:0>_  **User.new**

   => #<User id: nil, email: "", created_at: nil, updated_at: nil, username: nil, first_name: nil, last_name: nil, profile_photo: nil, interests: nil, is_admin: false>

* ### Display number of rows in table
  _irb(main):006:0>_ **User.count**

   _(0.6ms)_ _SELECT COUNT(*) FROM "users"_
    => 2

* ### Display row with specific userid
  _irb(main):008:0>_ **User.find(2)**

  _User Load(0.3ms)_  _SELECT  "users".* FROM "users" WHERE "users"."id" = $1 LIMIT $2  [["id", 2], ["LIMIT", 1]]_

  => #<User id: 2, email: "joe@domain.com", created_at: "2019-01-20 09:34:41", updated_at: "2018-01-20 09:34:41", username: "Joe@RLC", first_name: "Bob", last_name: "Domain", profile_photo: nil, interests: nil, is_admin: false>

