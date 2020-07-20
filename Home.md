# Twitter Clone Project - Study Notes

## :memo: Starting the project 

### Part 1: Basic project setup

The best and headache-free way (*with the heroku future in mind*) to start is to rails new with postgresql. 

You will also need to change the username and password in the `database.yml` file.

> For password management, its advisable to use the `figaro` gem. 
> Password will then be `<%= ENV['DB_PASSWORD']` %>
> The application.yml will have the DB_PASSWORD: <pass>entry.
> Don't forget to gitignore the `application.yml` file

```bash=
rails new twitter-clone --database=postgresql
rails db:migrate
```

#### Gem Setup

After Figaro, we also install the following gems:
- [`better errors`](https://rubygems.org/gems/better_errors)- For better error reporting.
- [`guard`](https://rubygems.org/gems/guard)- For file system modifications.
- [`guard-livereload`](https://rubygems.org/gems/guard-livereload)- Reload files on changes to views. Add param `require: false` in the gemfile and `guard init livereload`.
- [`bulma-rails`](https://rubygems.org/gems/bulma-rails) - For CSS.
- [`gravatar_image_tag`](https://rubygems.org/gems/gravatar_image_tag) - For gravatars.
- [`simple_forms`](https://rubygems.org/gems/simple_form) - For forms. Then run `rails generate simple_form:install`
- [`devise`](https://rubygems.org/gems/devise) - For user account management.

#### Scaffolding Setup

Generate a scaffold and run migrations.

```ruby=
rails g scaffold Tweet tweet:text
```

#### Routes Setup

Update the routes config to point to the index.

```ruby=
root => 'tweets#index'
```

#### CSS Setup

Rename `application.css` to `application.scss`. And delete the `scaffold.css`.

In `application.scss` import bulma.

```css=
@import "bulma";
```


#### Devise Setup

```bash=
rails generate devise:install
rails g devise User
#You can open the migration file for extra options before migration
#config/environments/development.rb
config.action_mailer.default_url_options = { host: 'localhost', port: 3000 }
```

If you face any *undefined method* errors with devise. Just follow this [link](https://stackoverflow.com/a/45399536/3630502)

HTML Setup 

```htmlembedded=
    <% if flash[:notice] %>
    <div class="notification is-primary global-notification">
      <p class="notice"><%= notice %></p>
    </div>
    <% end %>  
    <% if flash[:alert] %>
    <div class="notification is-danger global-notification">
      <p class="notice"><%= alert %></p>
    </div>
    <% end %>  
```
Copy devise views 
```bash=
rails g devise:views
```

#### Understanding partials

Partials have the filename prepended with `_` then in the HTML file you want to include the partial in you then insert the partial like this 

```ruby
<%= render '_feed' %>
```

### Part 2: Customising Devise

Lets say we want to add extra fields within `devise`.

>You can edit the before action in the relevant controller to manipulate when and where authentication will happen.

```ruby=
before_action :authenticate_user!, except: [:index, :show]
```

Then after you create a `registration_controller.rb`. It is a devise extension. Now next will be to add the database columns.

>GOTCHA! in the routes you will have to update the routes as below

```ruby=
devise_for :users, :controllers=> {registrations:'registrations'}
```


`rails g migration AddFieldsToUsers`

Within that migration file you can add the relevant columns and then `db:migrate`

```ruby=
  def change
    add_column :users, :name, :string
    add_column :users, :username, :string
    add_index :users, :username, unique: true
  end
```

You can customise the following files

```bash=
#views\devise\registrations\new
#views\devise\registrations\edit
#views\devise\sessions\new
#views\devise\sessions\edit
#views\devise\passwords\new
#views\devise\passwords\edit
#views\devise\confirmations\new
```

### Part 3: Relations : Tying Users to Tweets

I updated the tweet model to have a `belongs_to :user` And the user model to `has_many :tweets`. 

What was lacking now was the ID of the user so I needed to update the user model.

```bash=
rails g migration AddUseridToTweets user_id:integer
```

Then `migrate` afterwards.

>Cool console things! 
> `@user= User`
> User.connection
> @user #We get to see all the things available to us.

I then had to update the `tweet_controller.rb` particularly the #new and #create methods to be as so 

```bash=
#new
@tweet = current_user.tweets.build
#create
@tweet = current_user.tweets.build(params)
```
This was making extensive use of the **devise** helper and filter methods.

