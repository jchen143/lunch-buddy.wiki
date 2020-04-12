 **Users**
|column name|data type|details|
|-----------|---------|-------|
|id         | integer | not null, primary key|
|email      | string  | not null, indexed, unique|
|password_digest| string| not null|
|session_token|string|not null, unique|
|location|string|not null, default (dropdown option): Manhattan|
|remaining_meals|integer|not null, default 30|
|created_at|datetime|not null|
|updated_at|datetime| not null|
* has_many :lunches, through: reservations
* has_many :reservations 
* has_many :favorites 

 **Lunches**
|column name|data type|details|
|-----------|---------|-------|
|id         | integer | not null, primary key|
|name      | string  | not null|
|description      | string  | not null|
|image_url     | string  | not null|
|size      | string  | not null, inclusion: {in: [small, medium, large]}|
|restaurant_id| string| not null, indexed|
|created_at|datetime|not null|
|updated_at|datetime| not null|
* restaurant_id references restaurants
* belongs_to :restaurant
* has_many :reservations
* has_many :users, through: reservations
* has_many :users (that favorited), through: reservations and through: favorites


 **Restaurants**
|column name|data type|details|
|-----------|---------|-------|
|id         | integer | not null, primary key|
|name      | string  | not null|
|address      | string  | not null|
|latitude      | float | not null|
|longitude      | float  | not null|
|created_at|datetime|not null|
|updated_at|datetime| not null|
* has_many : lunches

 **Reservations**
|column name|data type|details|
|-----------|---------|-------|
|id         | integer | not null, primary key|
|diner_id      | integer  | not null, indexed|
|lunch_id      | integer  | not null, indexed|
|created_at|datetime|not null|
|updated_at|datetime| not null|

* diner_id references users 
* lunch_id references lunches
* belongs_to :user 
*belongs_to :lunch

 **Favorites**
|column name|data type|details|
|-----------|---------|-------|
|id         | integer | not null, primary key|
|diner_id      | integer  | not null, indexed|
|reservation_id      | integer  | not null, indexed|
|created_at|datetime|not null|
|updated_at|datetime| not null|

* diner_id references users 
* reservation_id references reservation
* uniqueness constraint on pair: [diner_id, reservation_id]
* belongs_to :user 
* belongs_to :reservation 

