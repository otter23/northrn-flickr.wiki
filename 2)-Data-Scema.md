
<img width="1024" height="576" alt="northrn flickr Database Schema" src="https://github.com/otter23/northrn-flickr/blob/main/backend/db/db-schema.png">

```
npx sequelize model:generate --name User --attributes username:string,email:string,hashedPassword:string
npx sequelize model:generate --name Album --attributes userId:integer,title:string
npx sequelize model:generate --name Image --attributes userId:integer,title:string,description:string,imageUrl:string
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
  username varcharacter [30, not null, unique]
  email varcharacter [256, not null, unique]
  hashedPassword varcharacter [binary, not null]
  createdAt timestamp[default: now]
  updatedAt timestamp
}

table Images {
  id serial [pk]
  userId integer [not null, unique]
  title varcharacter [not null]
  description text
  imageUrl varcharacter [255, not null]
  createdAt timestamp
  updatedAt timestamp
}

Ref: "Images"."userId" < "Users"."id"

table Albums {
  id serial [pk]
  userId integer [not null, unique]
  title varcharacter [255, not null]
  description text
  createdAt timestamp
  updatedAt timestamp
}

Ref: "Albums"."userId" < "Users"."id"

table JoinImagesAlbums {
  id serial [pk]
  imageId integer
  albumId integer
}

Ref: "Albums"."id" < "JoinImagesAlbums"."albumId"
Ref: "Images"."id" < "JoinImagesAlbums"."imageId"

table Comments {
  id serial [pk]
  userId integer [not null, unique]
  imageId integer [not null, unique]
  comment text [not null]
  createdAt timestamp
  updatedAt timestamp
}

Ref: "Comments"."userId" < "Users"."id"
Ref: "Comments"."imageId" < "Images"."id"
```
