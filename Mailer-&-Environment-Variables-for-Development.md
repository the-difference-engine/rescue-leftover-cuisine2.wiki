## Environment Variables for Development

1. Go to the ```config``` folder 

2. Create a new file  ```local_env.yml```

3. Ensure that you add the path to .gitignore ```config/local_env.yml```

4. Create variables in ```local_env.yml```

```
GMAIL_USERNAME: 'YourAccount@gmail.com'
GMAIL_PASSWORD: 'YourPassword'
DEVISE_SECRET_KEY: '000000000000000000.......'
```

## Implement Environment Variables into Development to Enable Mailer

1. Go to the ```config``` folder and ```environments```

2. Inside ```development.rb``` your action mailer settings should be as follows:

```
config.action_mailer.smtp_settings = {
    user_name:      ENV['GMAIL_USERNAME'],
    password:       ENV['GMAIL_PASSWORD'],
    domain:         'gmail.com',
    address:       'smtp.gmail.com',
    port:          '587',
    authentication: :plain,
    enable_starttls_auto: true
  }
```
## Still Not Working?

#### It could be your gmail security settings. 

Go to https://myaccount.google.com/lesssecureapps?pli=1 to allow less secure apps
