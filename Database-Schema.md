# users

|**Column Name**|**Data Type**|**Details**|
|---|---|---|
|```id```|integer|not null, primary key|
|```username```|string|not null, unique|
|```img_url```|string|not null|
|```password_digest```|string|not null|
|```session_token```|string|not null, unique, indexed|
|```created_at```|datetime|not null|
|```updated_at```|datetime|not null|

* Associations:

```ruby
has_many :authored_stories,
  class_name: 'Story',
  foreign_key: :author_id,
  primary_key: :id

has_many :authored_comments,
  class_name: 'Comments',
  foreign_key: :author_id,
  primary_key: :id

has_many :liked_stories,
  class_name: 'Like',
  foreign_key: :user_id,
  primary_key: :id

has_many :following,
  class_name: 'Follow',
  foreign_key: :follower_id,
  primary_key: :id

has_many :followees,
  through: :following,
  source: :followees

has_many :follows,
  class_name: 'Follow',
  foreign_key: :followee_id,
  primary_key: :id

has_many :followers,
  through: :follows,
  source: :follower
```

# **stories**

|**Column Name**|**Data Type**|**Details**|
|---|---|---|
|```id```|integer|not null, primary key|
|```title```|string|not null|
|```body```|text|not null|
|```img_url```|string| |
|```author_id```|integer|not null, indexed|
|```created_at```|datetime|not null|
|```updated_at```|datetime|not null|

* indexed on ```[:title, :author_id], unique: true```
* ```author_id``` references ```users```
* Associations:

```ruby
belongs_to :author,
  class_name: 'User',
  foreign_key: :author_id,
  primary_key: :id

has_many :comments,
  class_name: 'Comments',
  foreign_key: :story_id,
  primary_key: :id

has_many :likes,
  class_name: 'Like',
  foreign_key: :story_id,
  primary_key: :id
```

# **comments**

|**Column Name**|**Data Type**|**Details**|
|---|---|---|
|```id```|integer|not null, primary key|
|```body```|text|not null|
|```story_id```|integer|not null, indexed|
|```author_id```|integer|not null, indexed|
|```created_at```|datetime|not null|
|```updated_at```|datetime|not null|

* ```story_id``` references ```stories```
* ```author_id``` references ```users```
* Associations: 
```ruby
belongs_to :story,
  class_name: 'Story',
  foreign_key: :story_id,
  primary_key: :id

belongs_to :user,
  class_name: 'User',
  foreign_key: :author_id,
  primary_key: :id
```

# **likes**

|**Column Name**|**Data Type**|**Details**|
|---|---|---|
|```id```|integer|not null, primary key|
|```user_id```|integer|not null, indexed|
|```story_id```|integer|not null, indexed|
|```created_at```|datetime|not null|
|```updated_at```|datetime|not null|

* indexed on ```:likes, [:user_id, :story_id], unique: true```
* model validation: ```:story, uniqueness: { scope: :user }```
* ```author_id``` references ```users```
* ```story_id``` references ```stories```
* Associations:
```ruby
belongs_to :user,
  class_name: 'User',
  foreign_key: :user_id,
  primary_key: :id

belongs_to :story,
  class_name: 'Story',
  foreign_key: :story_id,
  primary_key: :id
```

# **follows**

|**Column Name**|**Data Type**|**Details**|
|---|---|---|
|```id```|integer|not null, primary key|
|```follower_id```|integer|not null, indexed|
|```followee_id```|integer|not null, indexed|
|```created_at```|datetime|not null|
|```updated_at```|datetime|not null|

* indexed on ```:follows, [:follower_id, :followee_id], unique: true```
* validations: ```:follower, uniqueness: { scope: :followee }```
* ```follower_id``` references ```users```
* ```followee_id``` references ```users```
* Associations: 
```ruby
belongs_to :follower,
  class_name: 'User',
  foreign_key: :follower_id,
  primary_key: :id

belongs_to :followee,
  class_name: 'User',
  foreign_key: :followee_id,
  primary_key: :id
```
