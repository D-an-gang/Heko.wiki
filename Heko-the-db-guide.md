# HEKO THE DB GUIDE 📔📔
Database sẽ được layout như sau:

![Mọi chuyện không hề như mày nghĩ đâu sơn ạ 😭😭😭](https://github.com/D-an-gang/Heko/assets/63735689/4d94b89f-1252-4fde-9622-2cb2b0bd0849)

## Diagram code 👀👀
``` 
//collection bookshelf
Table bookShelf {
  book_id integer [primary key] //id cua sach
  user_id integer
  last_read timestamp //lan cuoi doc sach
  unread integer  //so chuong moi
}
//collection users
Table users {
  id integer [primary key]
  username string //id cua sach
  email string //lan cuoi doc sach
  imageUrl string  //so chuong moi
}
//collection books
Table books {
  id integer [primary key]
  title string
  author string
  description string
  chapters_number integer
  last_update timestamp
  created_at timestamp
  genre string //romance;fantasy;yuri----> slice truoc khi parse sang UI
}
//collection chapters
Table chapters {
  id integer [primary key]
  title varchar
  volume_id integer
  content string [note: 'Content of chapter']
  created_at timestamp
}
//collection volumn
Table volume {
  id string
  title varchar
  book_id integer
}


Ref: volume.book_id < books.id
Ref: chapters.volume_id < volume.id
Ref: bookShelf.user_id < users.id
Ref: "bookShelf"."book_id" > "books"."id"
//Mỗi khi chap mới, tự tăng unread của bookshelf
//created_at của chapter mới nhất sẽ là last_update của books
//Mỗi khi tạo mới chapter sẽ tự tăng chapters_number của books
```
### [👉dbdiagram link👈](https://dbdiagram.io/d/6548b7047d8bbd646590cda3)
