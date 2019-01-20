* ###  List contents of table use command Tablename.all in the rails console
    ex. User.all will display all of the rows for the User table
    docker-compose exec web rails console
      Running via Spring preloader in process 172
      Loading development environment (Rails 5.2.2)
  ###  irb(main):001:0>** User.all
  ###  User Load (1.3ms)  SELECT  "users".* FROM "users" LIMIT   [["LIMIT", 11]]
`=> #<ActiveRecord::Relation [#**<User id: 1,** email: "joe@domain.com", created_at: "2019-01-20 09:34:41", updated_at: "2018-01-20 09:34:41", username: "Joe@RLC", first_name: "Bob", last_name: "Domain", profile_photo: nil, interests: nil, is_admin: false>, #**<User id: 2,** email: "bob@domain.com", created_at: "2018-04-27 09:34:41", updated_at: "2018-04-27 09:34:41", username: "Bob@RLC", first_name: "Bob", last_name: "Domain", profile_photo: nil, interests: nil, is_admin: false>]>`

