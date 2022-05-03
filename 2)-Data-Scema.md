
<img width="1024" height="576" alt="northrn flickr Database Schema" src="https://github.com/otter23/northrn-flickr/blob/main/backend/db/db-schema.png">

```
npx sequelize model:generate --name User --attributes username:string,email:string,hashedPassword:string
npx sequelize model:generate --name Album --attributes userId:integer,title:string
npx sequelize model:generate --name Image --attributes userId:integer,title:string,description:string,imageUrl:string
npx sequelize model:generate --name Comment --attributes userId:integer,imageId:integer,comment:text
npx sequelize model:generate --name JoinImageAlbum --attributes imageId:integer,albumId:integer

npx dotenv sequelize db:migrate

npx sequelize seed:generate --name user-data &&
npx sequelize seed:generate --name album-data &&
npx sequelize seed:generate --name image-data &&
npx sequelize seed:generate --name comment-data &&
npx sequelize seed:generate --name imageAlbum-data

npx dotenv sequelize db:seed:all
```

db.io generator:

```
table Users {
  id serial [pk]
  username varcharacter [30, not null, unique]
  email varcharacter [256, not null, unique]
  hashedPassword varcharacter [binary, not null]
  createdAt timestamp[default: now]
  updatedAt timestamp
}

table Images {
  id serial [pk]
  userId integer [not null]
  title varcharacter [255, not null]
  description text
  imageUrl varcharacter [255, not null]
  createdAt timestamp [not null]
  updatedAt timestamp [not null]
}

Ref: "Images"."userId" < "Users"."id"

table Albums {
  id serial [pk]
  userId integer [not null]
  title varcharacter [255, not null]
  description text
  createdAt timestamp [not null]
  updatedAt timestamp [not null]
}

Ref: "Albums"."userId" < "Users"."id"

table JoinImagesAlbums {
  id serial [pk]
  imageId integer [not null]
  albumId integer [not null]
}

Ref: "Albums"."id" < "JoinImagesAlbums"."albumId"
Ref: "Images"."id" < "JoinImagesAlbums"."imageId"

table Comments {
  id serial [pk]
  userId integer [not null]
  imageId integer [not null]
  comment text [not null]
  createdAt timestamp [not null]
  updatedAt timestamp [not null]
}

Ref: "Comments"."userId" < "Users"."id"
Ref: "Comments"."imageId" < "Images"."id"
```
