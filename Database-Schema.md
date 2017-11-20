**users**

|**Column Name**|**Data Type**|**Details**|
|---|---|---|
|```id```|integer|not null, primary key|
|```username```|string|not null, unique|
|```img_url```|string|not null|
|```password_digest```|string|not null|
|```session_token```|string|not null, unique, indexed|
|```created_at```|datetime|not null|
|```updated_at```|datetime|not null|

* Associations: TBD

**posts, aliased as Stories**

|**Column Name**|**Data Type**|**Details**|
|---|---|---|
|```id```|integer|not null, primary key|
|```title```|string|not null|
|```body```|text|not null|
|```img_url```|string| |
|```author_id```|integer|not null, indexed|
|```created_at```|datetime|not null|
|```updated_at```|datetime|not null|

* indexed on ```ruby[:title, :author_id], unique: true```
* ```author_id``` references ```users```
* Associations: TBD

**comments**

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
* Associations: TBD

**likes**

|**Column Name**|**Data Type**|**Details**|
|---|---|---|
|```id```|integer|not null, primary key|
|```user_id```|integer|not null, indexed|
|```story_id```|integer|not null, indexed|
|```created_at```|datetime|not null|
|```updated_at```|datetime|not null|

* ```author_id``` references ```users```
* ```story_id``` references ```stories```
* Associations: TBD

**follows**

|**Column Name**|**Data Type**|**Details**|
|---|---|---|
|```id```|integer|not null, primary key|
|```follower_id```|integer|not null, indexed|
|```followee_id```|integer|not null, indexed|
|```created_at```|datetime|not null|
|```updated_at```|datetime|not null|

* ```follower_id``` references ```users```
* ```followee_id``` references ```users```
* Associations: TBD
