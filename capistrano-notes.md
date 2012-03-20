## install capistrano

    gem install capistrano

For reasons I can't tell, people seem not to add capistrano to their Gemfiles. 

    capify .

Will add some default capistrano configuration files, notably ./config/deploy.rb

## for rails asset precompile

In ./Capfile, uncomment `load 'deploy/assets'` to get asset precompile behavior

## for bundler
In ./Capfile, add:

   require "bundler/capistrano" 

## your server

I only have one server. In `./config.rb`, replace all the  "role" lines with a single:

    server "your.server", :app, :web:, :db, :primary => true

Note, I do have my db running on a different server. You might think you need a role :db pointing to that server. However, with built-in capistrano tasks, there's only one thing (as far as I can tell) with role :db -- a server with role :db, if and only if it also has `:primary => true` is used to run your migrations. If you're like me, you don't actually want cap to try to run the migrations on the db server -- the db server does not allow ssh logins and does not have a rails stack, it's a db server!  The migrations should be run on one of the app servers, in my case the only app server. 

This :db thing is confusing. Perhaps advanced cap usage actually wants to do something with your actual db servers, but typical cap only uses the :primary => true one for migrations, which you probably don't actually want to run on an actual db server. 