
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
