### Creating a UX/UI flow governed by authorization 

```
<% if user_signed_in? %>

#CODE FOR AUTHORIZED USER HERE

<% else %>

#CODE FOR UNAUTHORIZED USER HERE
```

### Requesting user data
```
<% user_session %>

<h1><%= current_user.[object_key] %></h1>

```
### Rendering the current user's profile data 
```
<h1>Hey there, <%= current_user.[object_key] %></h1>
```

### Editing a user 
```
<li><%= link_to current_user.[object_key], edit_user_registration_path %></li>
```

### Creating a new user 
```
<%= link_to "Sign Up", new_user_registration_path %></li>
```

### Logging in a user
```
<%= link_to "Login", new_user_session_path %>
```

### Signing out a user 
```
<%= link_to 'Sign out', destroy_user_session_path, :method => :delete %></li>
```

### Deleting a user
```
<h3>Cancel my account</h3>

<p>Unhappy? <%= button_to "Cancel my account", registration_path(resource_name), data: { confirm: "Are you sure?" }, method: :delete %></p>
```