
![Screenshot 2022-04-28 173921](https://user-images.githubusercontent.com/69633370/165850153-c48a3741-7cc3-4132-b73c-23c40817513d.png)



https://dbdiagram.io/d/6269629e95e7f23c61848dd9

# `Users`
|Column name|Data Type|Details|
|---|---|---|
|id|Integer|PK|
|username|varchar(15)|unique,not null|
|email|varchar|unique, not null|
|hashed_password|varchar|not null|
|profile_pic|varchar||

# `Servers`
|Column name|Data Type|Details|
|---|---|---|
|id|integer|PK|
|owner_id|integer|not null|
|name|varchar(30)|not null|
|image|varchar||
|invite_url|varchar|unique, not null|

# `Channels`
|Column name|Data Type|Details|
|---|---|---|
|id|integer|PK|
|name|varchar(20)|not null|
|server_id|integer|not null|

# `messages`
|Column name|Data Type|Details|
|---|---|---|
|id|integer|PK|
|channel_id|integer|not null|
|user_id|integer|not null|
|content|varchar(2000)|not null|
|created_at|timestamp|not null|
|updated_at|timestamp|not null|

# `Members`
|Column name|Data Type|Details|
|---|---|---|
|id|integer|PK|
|server_id|integer|not null|
|user_id|integer|not null|

# `Friends`
|Column name|Data Type|Details|
|---|---|---|
|id|integer|PK|
|sender_id|integer|not null|
|recipient_id|integer|not null|

# `User_channel`
|Column name|Data Type|Details|
|---|---|---|
|id|integer|PK|
|channel_id|integer|not null|
|user_id|integer|not null|
