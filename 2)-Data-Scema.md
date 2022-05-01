
<img width="1024" height="576" alt="flickr Database Schema" src="https://github.com/jdrichardsappacad/mod-5-extra-resources/blob/main/assets/dbschemas/flickr.jpg?raw=true">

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
}

table Albums {
  id serial [pk]
  userId integer [not null, unique]
  title varcharacter [not null]
}

table Images {
  id serial [pk]
  userId integer [not null, unique]
  albumId integer [not null, unique]
  imageUrl varcharacter [not null]
  content text [not null]
}

table Comments {
  id serial [pk]
  userId integer [not null, unique]
  imageId integer [not null, unique]
  comment text [not null]
}

Ref: "Users"."id" < "Albums"."userId"
Ref: "Albums"."userId" < "Users"."id"

Ref: "Users"."id" < "Images"."userId"
Ref: "Images"."userId" < "Users"."id"

Ref: "Albums"."id" < "Images"."albumId"
Ref: "Images"."albumId" < "Albums"."id"

Ref: "Users"."id" < "Comments"."userId"
Ref: "Comments"."userId" < "Users"."id"

Ref: "Images"."id" < "Comments"."imageId"
Ref: "Comments"."imageId" < "Images"."id"
```
