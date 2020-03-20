The following list contains some helpful terminal commands to interface with a rails app.



# **Create a new rails app:** 

```rails new app_name -G --database=postgresql```

   * `-G`: does not create `.git` repo
   * `--database=postgresql`: sets database to be postgresql not sqlite

# **Create a new rails app with a specific version**

```rails _5.2.3_ new app_name -G --database=postgresql```

# **Create your rails app database**

```rails db:create```

# **Generate a migration**

```rails g migration MigrationName```

# **Generate a model**

```rails g model ModelName```

   * generates a model and migration file
   * ModelName should be singular

# **Run your migrations**

```rails db:migrate```

# **Check migration status**

```rails db:migrate:status```

# **Drop your database! BE CAREFUL**

```rails db:drop```

   * Will get rid of all data stored in database

# **Seed your database based on `seeds.rb` file**

```rails db:seed```

# **Setup your database**

```rails db:setup```

   * runs `rails db:create`, `rails db:schema:load`, `rails db:seed`

# **Generate a controller**

```rails g controller ControllerName```

   * Controller name should be plural

# **See your routes**

```rails routes```

# **Start your rails server**

```rails s```

# **Access rails console**

```rails c```