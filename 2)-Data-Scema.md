
<img width="1024" height="576" alt="northrn flickr Database Schema" src="https://github.com/jdrichardsappacad/mod-5-extra-resources/blob/main/assets/dbschemas/flickr.jpg?raw=true">

```
npx sequelize model:generate --name User --attributes username:string,email:string,hashedPassword:string
npx sequelize model:generate --name Album --attributes userId:integer,title:string
npx sequelize model:generate --name Images --attributes userId:integer,albumId:integer,imgageUrl:string,content:text
npx sequelize model:generate --name Comment --attributes userId:integer,albumId:integer,comment:text

npx dotenv sequelize db:migrate

npx sequelize seed:generate --name user-data &&
npx sequelize seed:generate --name album-data &&
npx sequelize seed:generate --name image-data &&
npx sequelize seed:generate --name comment-data

npx dotenv sequelize db:seed:all
```

db.io generator:

```
table Users {
  id serial [pk]
  username varcharacter [not null, unique]
  email varcharacter [not null, unique]
  hashedPassword varcharacter [not null]
  createdAt timestamp
  updatedAt timestamp
}

table Albums {
  id serial [pk]
  userId integer [not null, unique]
  title varcharacter [not null]
  createdAt timestamp
  updatedAt timestamp
}

table Images {
  id serial [pk]
  userId integer [not null, unique]
  albumId integer [not null, unique]
  imageUrl varcharacter [not null]
  content text [not null]
  createdAt timestamp
  updatedAt timestamp
}

table Comments {
  id serial [pk]
  userId integer [not null, unique]
  imageId integer [not null, unique]
  comment text [not null]
  createdAt timestamp
  updatedAt timestamp
}


Ref: "Albums"."userId" < "Users"."id"

Ref: "Images"."userId" < "Users"."id"
Ref: "Images"."albumId" < "Albums"."id"

Ref: "Comments"."userId" < "Users"."id"
Ref: "Comments"."imageId" < "Images"."id"
```
