# Deployment
## Context: 
* Demo on the branch: post-feature-test-deploy ( a branch of post-feature-test branch)
* heroku app name: test-acebook


## Steps: 
1. Login heroic and start an app named test-acebook , then run:
```
$ heroku git:remote -a test-acebook
```

2. Add the root ( config/routes.rb)
```
Rails.application.routes.draw do
  # For details on the DSL available within this file, see http://guides.rubyonrails.org/routing.html
  resources :posts, only: [:index, :show, :new, :create, :edit, :update, :destroy]

  root "posts#index"
end
```

3. in config/environments/production.rb file, add if statement:

```
config.public_file_server.enabled = ENV['RAILS_SERVE_STATIC_FILES'].present?

if ENV["RAILS_LOG_TO_STDOUT"].present?
  logger           = ActiveSupport::Logger.new(STDOUT)
  logger.formatter = config.log_formatter
  config.logger = ActiveSupport::TaggedLogging.new(logger)
end

```

4. Git commit

5. Run:
```
$ heroku create
```


6. Git push:
```
$ git push heroku post-feature-test-deploy:master
```


7. According to the warning message
Add following in the Gemfile ( depends on the ruby version used)

```
ruby '2.5.0'
```

8. According to the warning message from step 5
Add an *Procfile* file in the  app root folder and add following in the file:

```
web: bundle exec puma -t 5:5 -p ${PORT:-3000} -e ${RACK_ENV:-development}
```

9. Git commit 
10. Git push 
```
$ git push heroku post-feature-test-deploy:master
```

11. Run 
```
$ heroku run rake db:migrate
```

12. Open  test-acebook app from heroku website


