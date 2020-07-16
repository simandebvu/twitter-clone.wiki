# Twitter Clone Project - Study Notes

## :memo: Starting the project 

### Step 1: Basic project setup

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
#config/environments/development.rb
config.action_mailer.default_url_options = { host: 'localhost', port: 3000 }
```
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
