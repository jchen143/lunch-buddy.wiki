 **Users**
|column name|data type|details|
|-----------|---------|-------|
|id         | integer | not null, primary key|
|email      | string  | not null, indexed, unique|
|password_digest| string| not null|
|session_token|string|not null|
|location|string|not null|
|created_at|datetime|not null|
|updated_at|datetime| not null|
* index on email, unique: true
* index on session_token, unique: true

 **Lunches**
|column name|data type|details|
|-----------|---------|-------|
|id         | integer | not null, primary key|
|name      | string  | not null|
|description      | string  | not null|
|image_url     | string  | not null|
|size      | string  | not null|
|restaurant_id| string| not null|
|created_at|datetime|not null|
|updated_at|datetime| not null|
* restaurant_id references restaurants
* index on restaurant_id
* size inclusion: {in: [small, medium, large]}

 **Restaurants**
|column name|data type|details|
|-----------|---------|-------|
|id         | integer | not null, primary key|
|name      | string  | not null|
|location      | string  | not null|
|owner_id| string| not null|
|created_at|datetime|not null|
|updated_at|datetime| not null|
* owner_id references users
* index on owner_id 

 **Reservations**
|column name|data type|details|
|-----------|---------|-------|
|id         | integer | not null, primary key|
|diner_id      | integer  | not null|
|lunch_id      | integer  | not null|
|created_at|datetime|not null|
|updated_at|datetime| not null|

* diner_id references users 
* lunch_id references lunches
* index on diner_id
* index on lunch_id 

 **Favorites**
|column name|data type|details|
|-----------|---------|-------|
|id         | integer | not null, primary key|
|diner_id      | integer  | not null|
|reservation_id      | integer  | not null|
|created_at|datetime|not null|
|updated_at|datetime| not null|

* diner_id references users 
* reservation_id references reservation
* uniqueness constraint on pair: [diner_id, reservation_id]
* index on [diner_id, reservation_id]

