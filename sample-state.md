```json
{
    "session": {
      "currentUser": {
          "id": 1,
          "username": "DemoUser",
          "email": "Demo@email.com"
          }      
      },

    "entities": {
      "users": {
        "3": {
          "id": 3,
          "username": "TrnkTman3",
          "email": "user3@email.com"
          },
        "4": {
          "id": 4,
          "username": "TrnkTwoman4",
          "email": "user4@email.com"
          }
      },

      "products": {
        "1": {
          "id": 1,
          "name": "product_1",
          "description": "Lorem ipsum",
          "storeId": 3
        },
        "2": {
          "id": 2,
          "name": "product_2",
          "description": "Maxime mollitia",
          "storeId": 3
        }
      },

      "stores": {
        "1": {
          "id": 1,
          "title": "store_1",
          "ownerId": 3
        },
        "2": {
          "id": 2,
          "title": "store_2",
          "ownerId": 4
        }
      },

      "reviews": {
        "5": {
          "id": 5,
          "reviewableId": 1,
          "reviewableType": "product",
          "body": "This was meh.",
          "stars": 3.5,
          "authorId": 1
        },
        "6": {
          "id": 6,
          "reviewableId": 1,
          "reviewableType": "store",
          "body": "This was great!",
          "stars": 5,
          "authorId": 2
        }
      },

      "likes": {
        "7": {
          "id": 7,
          "likeableId": 1,
          "likeableType": "product",
          "likerId": 1
        },
        "8": {
          "id": 8,
          "likeableId": 1,
          "likeableType": "store",
          "likerId": 2
        }
      }
    },

    "ui" : {
        
    },

    "errors" : {
        "userErrors": [],
        "sessionErrors": [],
        "postErrors": []
    }
  }

```