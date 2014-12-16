**NITRO**Competitions is a [Ruby on Rails][1] (RoR) application, so installation isn't much different than other RoR applications. However, there are a few additional steps that are required, which we'll go over here.

## Setup database 

Rather than store database credentials in source control, **NITRO**Competitions uses a symbolic link in place of the standard Rails file, `config/database.yml`.

To connect your deployment to your database, create a symbolic link called `config/database.yml` and point it to your config file.

Take a look at [`config/database.yml.example`][2] if you want an example of what your database config file should contain.

## Minimal database entries

Certain database entries must be present in **NITRO**Competitions before the application can work.

**For development/test work**
* Add users and at least one sponsor
  * `bundle exec rake setup:create_users`
  * `bundle exec rake setup:create_sponsor`

## Customizing for your institution

See the file `config/initializers/nucats_assist.rb` for all the settings/branding options available for your installation.

  [1]: http://rubyonrails.org/
  [2]: https://github.com/NUBIC/nitro-competitions/blob/master/config/database.yml.example