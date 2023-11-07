``` json
{
 "entities": {
   "users": {
     "1": {
       "id": 1,
       "username": "mikerose",
       "email": "mikerose@gmail.com"
      },
     "2": {
       "id": 2,
       "username": "harveyspecter",
       "email": "harveyspecter@gmail.com"
      }
   },
   "items": {
     "1": {
       "id": 1,
       "name": "Blue Polyester Hoodie XL UNIQLO",
       "cost": "39.99",
       "category": "Clothing",
       "stock": 7
     "2": {
       "id": 2,
       "name": "Classic Potato Head Toy",
       "cost": "14.99",
       "category": "Toy", 
       "stock": 2
   },
   "carts": {
     "1": {
       "id": 1,
       "user_id": 7,
       "item_id": 2,
       "item_id": 23,
       "item_id": 57
     "2": {
       "id": 2,
       "user_id": 13
       "item_id": 73,
       "item_id": 8,
       "item_id": 673
   },
   "reviews": {
     "1": {
        "id": 1,
        "body": "Very poor quality! Wouldn't recommend it to friends or family.",
        "rating": 2,
        "user_id": 9,
        "item_id": 39,
     "1": {
        "id": 2,
        "body": "Amazing quality! Would recommend it to friends and family.",
        "rating": 5,
        "user_id": 3,
        "item_id": 56,
     }
   }
 }
 "UI": {
   "loading": "True or False",
   "modal": "True or False"
 },
 "errors": {
   "login": ["Input for username and/or password was entered incorrectly."],
   "registration": ["Email must be a valid layout. Password has to have a minimum length of 10 characters with a special character."],
   "cart": ["You are not allowed to check out with items of the quantity of zero."]
 },
 "session": {
   "currentUserId": 8
 }
}