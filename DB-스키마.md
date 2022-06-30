[dbdiagram](https://dbdiagram.io/d/62aed3d39921fe2a9635de3d)
```
Table users {
  id int [pk, increment]
  username varchar(255)
  email varchar(255)
  password varchar(255)
  usertext text
  oauthlogin varchar(255)
  userphotourl varchar(255)
  createdAt timestamp
  updatedAt timestamp
}


Table card {
  id int [pk, increment]
  user_id int
  title varchar(255)
  cardtext  text
  imageurl varchar(255)
  member boolean
  completed boolean
  share boolean
  createdAt timestamp
  updatedAt timestamp
}

Table usersCardJoin {
  id int [pk, increment]
  user_id int
  card_id int
}

Table mybucket {
  id int [pk, increment]
  card_id int
  usersCardJoin_id int
}

Table hastag {
  id int [pk, increment]
  hashname varchar(255)
}

Table cardHastag {
  id int [pk, increment]
  card_id int
  hastag_id int
}

Table stamped {
  id int [pk, increment]
  user_id int
  title varchar(255)
  cardtext text
  imageurl imageurl
  createdAt timestamp
  updatedAt timestamp
}

Ref: "users"."id" < "card"."user_id"

Ref: "users"."id" < "usersCardJoin"."user_id"

Ref: "card"."id" < "usersCardJoin"."card_id"

Ref: "card"."id" < "cardHastag"."card_id"

Ref: "hastag"."id" < "cardHastag"."hastag_id"

Ref: "stamped"."id" < "cardHastag"."card_id"

Ref: "stamped"."id" < "usersCardJoin"."card_id"

Ref: "card"."id" < "mybucket"."card_id"

Ref: "mybucket"."usersCardJoin_id" < "usersCardJoin"."id"
```
![BucketsCombine](https://user-images.githubusercontent.com/89356081/176437264-33b83a95-35d4-4a79-af42-fddaea086e6b.png)
