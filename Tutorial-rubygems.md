# Integrating Acra with RubyGems

This tutorial shows a typical process for integrating Acra into Ruby web app. More specifically, an app running on Ruby on Rails framework. It is based on popular example many Ruby users start their development learning with - [rubygems.org repository](https://github.com/rubygems/rubygems.org).

Here we will integrate AcraWriter to protect gem descriptions.

This tutorial implies that you have AcraServer up'n'running and PostgreSQL up and running.

You may browse the modified repository [here](https://github.com/cossacklabs/rubygems.org).

## Step 1. Clone repo
```
git clone https://github.com/cossacklabs/rubygems.org.git
```
## Step 2. Install acrawriter
[Install acrawriter how-to](https://github.com/cossacklabs/acra/wiki/Acrawriter-installation#ruby)

## Step 2-bis. Install activerecord_acrawriter
This gem adds new type to active record for transparent encryption

*Note: works only with ruby > 2.2 because active record has such requirement*
```
sudo apt install ruby ruby-dev
git clone https://github.com/cossacklabs/acra.git
cd acra/wrappers/ruby/activerecord_acrawriter
gem build activerecord_acrawriter.gemspec
gem install --user-install activerecord_acrawriter-1.0.0.gem
cd -
```

## Step 3. Add AcraServer public key to config/secrets.yml
```
development:
  secret_key_base: 01ade4a4dc594f4e2f1711f225adc0ad38b1f4e0b965191a43eea8a658a97d8d5f7a1255791c491f14ca638d4bbc7d82d8990040e266e3d898670605f2e5676f
  acra_public_key: VUVDMgAAAC1w3M1uArNP+AWNhmOi6+bR6SXadlPbAh3XFnBuOnLziPeHn70T # base64
```

## Step 4. Use AcraType on fields that you want to encrypt

Encrypt unresolved_name field in Dependency model
```
# app/models/dependency.rb
require 'activerecord_acrawriter'
. . .
class Dependency < ActiveRecord::Base
    . . .
    attribute :unresolved_name, AcraType.new
    . . .
```

Encrypt authors, description and summary fields in Version model
```
require 'activerecord_acrawriter'
. . .
class Version < ActiveRecord::Base
    . . .
    class AuthorType < AcraType
      def cast_value(value)
         if value.is_a?(Array)
            value = value.join(', ')
            super(value)
        else
          super
        end
      end
    end
 
    attribute :authors, AuthorType.new
    attribute :description, AcraType.new
    attribute :summary, AcraType.new
```

## Step 5. Add activerecord_acrawriter to Gemfile
```
. . .
gem 'sprockets-rails', '~> 3.1.0'
gem 'rack-attack'
gem 'activerecord_acrawriter'

group :development, :test do
  gem 'rubocop', require: false
  gem 'toxiproxy', '~> 0.1.3'
end
. . .
```
# Done