```js
{
  entities: {
    users: {
      1: {
          id: 1,
          first_name: Lando,
          last_name: Ran,
          email: landoran29@gmail.com,
          country: 'US',
          phone_number: 13478924968,
        }
    posts: {
      1: {
          id: 1,
          user_id: 1,
          post_type: 'pwpac',
          body: 'Does anyone know how to code?',
          image_url: 'www.dogplace.com/dog.png',
        }
    comments: {
      1: {
          id: 1,
          post_id: 1,
          body: 'I really don't know... LMAO',
          image_url: 'www.catheaven.com/cat.png'
        }
    likes: {
      1: {
          id: 1,
          likable_type: 'Post'
          likable_id: 1,
          emote_id: 1,
          user_id: 1
        }
}
```