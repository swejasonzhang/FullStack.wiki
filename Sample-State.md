``` json
{
 "entities": {
   "users": {
     "1": {
       "id": 1,
       "username": "mikeross",
       "email": "mikeross@gmail.com"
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
   "cart": {
     "cartItems": {
       "1": {
         "id": 1,
         "userId": 7,
         "itemId": 2,
         "itemId": 23,
         "itemId": 57
       "2": {
         "id": 2,
         "userId": 13
         "itemId": 73,
         "itemId": 8,
         "itemId": 673
       }
     }
   },
   "reviews": {
     "1": {
        "id": 1,
        "body": "Very poor quality! Wouldn't recommend it to friends or family.",
        "rating": 2,
        "userId": 9,
        "itemId": 39,
     "1": {
        "id": 2,
        "body": "Amazing quality! Would recommend it to friends and family.",
        "rating": 5,
        "userId": 3,
        "itemId": 56,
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