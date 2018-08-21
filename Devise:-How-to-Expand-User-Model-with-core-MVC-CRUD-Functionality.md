## Model 

#### First run a command to create a migration file and then run rake to update schema 
```
Rails generate migration Add[DescriptionOfWhatYou'reDoing]ToUsers [key_name]:[data_type]

rake db:migrate
```

## View 

#### An example of how to add a field with a new table column as a field
##### It may be helpful to look into how to create form fields with HTML.ERB (embedded ruby). 
```
<div class="field">
    <%= f.label :user_name %><br />
    <%= f.text_field :user_name, autofocus: true, autocomplete:"user_name" %>
</div>
```

## Controller 

#### Go to the project's parent controller (controllers/application_controller.rb)
#### Make sure to permit the new param (i.e. form field, table column, object key) to ensure that it's accepted when the application is requested to create (:sign_up) or update (:account_update) an object 
```
def configure_permitted_parameters
	  devise_parameter_sanitizer.permit(:sign_up) do |user_params|
	    user_params.permit(:user_name, :first_name, :last_name, :email, :profile_photo, :interests, :password)
	  end
	  devise_parameter_sanitizer.permit(:account_update, keys: [:user_name, :first_name, :last_name, :email, :profile_photo, :interests, :password])
          end 
end	
```