## install capistrano

    gem install capistrano

For reasons I can't tell, people seem not to add capistrano to their Gemfiles. 

    capify .

Will add some default capistrano configuration files, notably ./config/deploy.rb

## for rails asset precompile

In ./Capfile, uncomment `load 'deploy/assets'` to get asset precompile behavior

## for bundler

