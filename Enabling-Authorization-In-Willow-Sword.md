## Steps to authorize all incoming requests to the sword engine

1. Enable the feature

    Enable this feature by setting `config.authorize_request = true` in your sword config file. See [configuration options](https://github.com/CottageLabs/willow_sword/wiki/Configuring-willow-sword).

2. Add api_key to the user model

    The user model in your rails application needs the column api_key to store the api keys. Run a rails migration to add this column and then migrate the database
    ```
    bundle exec rails generate migration add_api_key_to_users api_key:string
    bundle exec rails db:migrate
    ```

3. Allow users to use Sword 
    Generate an api key for users to whom you would like to grant access to the sword endpoint. For example
    ```
    require 'securerandom'
    u = User.find_by_email('hyrax@testinstance')
    u.api_key = SecureRandom.uuid
    u.save!
    ```

4. 

, using the Api-key header, 


