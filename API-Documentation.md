# Routes [/api]
## Menu Route [/menu]
Headers -> authorization: JsonWebToken
### GET /all
Get All menu
```js
[
    {
        "menu_name": "พิซซ่ามาร์เกอริต้า",
        "menu_price": 250.00,
        "menu_category": ["อาหารอิตาลี", "อาหารอบ"]
    },
    {
        "menu_name": "ราเม็งซุปมิโสะ",
        "menu_price": 180.00,
        "menu_category": ["อาหารญี่ปุ่น", "อาหารเส้น"]
    },
    {
        "menu_name": "ข้าวผัดกะเพราไก่ไข่ดาว",
        "menu_price": 75.00,
        "menu_category": ["อาหารไทย", "ข้าว"]
    },
    ...
]
```
### GET /{menu_name}
Get specific menu by menu_name
```js
{
    "menu_name":"สปาเก็ตตี้",
    "menu_price":199.00,
    "menu_category":["อาหารอิตาลี", "อาหารเส้น"]
}
```
### POST /create
Create single menu
```js
Body
{
    "menu_name":"สปาเก็ตตี้",
    "menu_price":199.00,
    "menu_category":["อาหารอิตาลี", "อาหารเส้น"]
}
```
### PUT /edit/{menu_name}
Edit menu by menu_name
```js
Body
{
    "menu_name":"สปาเก็ตตี้",
    "menu_price":199.00,
    "menu_category":["อาหารอิตาลี", "อาหารเส้น"]
}
```
### DELETE /edit/{menu_name}
Delete menu by menu_name

## MenuCategory Route [/category]
Headers -> authorization: JsonWebToken
### GET /all
Get all menu category
```js
{ 
    "category_name": "อาหารอิตาลี",
    "category_name": "อาหารเส้น",
    ...
}
```
### GET /{category_name}
Get specific category by category name
```js
{ 
    "category_name": "อาหารอิตาลี",
}
```

### POST /create
Create category
```js
body
{ 
    "category_name": "อาหารอิตาลี",
}
```

### PUT /edit/{category_name}
Edit specific category by category name
```js
body
{ 
    "category_name": "อาหารอิตาลี",
}
```

### Delete /delete/{category_name}
Delete Specific category by category name

## Restaurant Route [/restaurant]
Headers -> authorization: JsonWebToken

### GET /all
Get all restaurants
```js
[
    { 
        "restaurant_name": "Italian Delight",
        "restaurant_rating": 4.5,
        "restaurant_price_range": "$$",
        "restaurant_location": "Rome, Italy",
        "restaurant_latitude": 41.9028,
        "restaurant_longtitude": 12.4964,
        "restaurant_description": "A cozy place offering authentic Italian cuisine.",
        "restaurant_image": "https://example.com/images/italian-delight.jpg",
        "restaurant_menu": ["Pasta Carbonara", "Margherita Pizza", "Tiramisu"]
    },
    { 
        "restaurant_name": "Noodle House",
        "restaurant_rating": 4.2,
        "restaurant_price_range": "$",
        "restaurant_location": "Bangkok, Thailand",
        "restaurant_latitude": 13.7563,
        "restaurant_longtitude": 100.5018,
        "restaurant_description": "Famous for its spicy noodles and street food vibe.",
        "restaurant_image": "https://example.com/images/noodle-house.jpg",
        "restaurant_menu": ["Pad Thai", "Tom Yum", "Mango Sticky Rice"]
    }
]
```

### GET /{restaurant_name}
Get specific restaurant by restaurant name
```js
{ 
    "restaurant_name": "Italian Delight",
    "restaurant_rating": 4.5,
    "restaurant_price_range": "$$",
    "restaurant_location": "Rome, Italy",
    "restaurant_latitude": 41.9028,
    "restaurant_longtitude": 12.4964,
    "restaurant_description": "A cozy place offering authentic Italian cuisine.",
    "restaurant_image": "https://example.com/images/italian-delight.jpg",
    "restaurant_menu": ["Pasta Carbonara", "Margherita Pizza", "Tiramisu"]
}
```
### POST /create
Create a new restaurant

Request Body Example:
```js
{ 
    "restaurant_name": "Italian Delight",
    "restaurant_rating": 4.5,
    "restaurant_price_range": "$$",
    "restaurant_location": "Rome, Italy",
    "restaurant_latitude": 41.9028,
    "restaurant_longtitude": 12.4964,
    "restaurant_description": "A cozy place offering authentic Italian cuisine.",
    "restaurant_image": "https://example.com/images/italian-delight.jpg",
    "restaurant_menu": ["Pasta Carbonara", "Margherita Pizza", "Tiramisu"]
}
```
### PUT /edit/{restaurant_name}
Edit specific restaurant by restaurant name

Request Body Example:
```js
{ 
    "restaurant_name": "Italian Bliss",
    "restaurant_rating": 4.8,
    "restaurant_price_range": "$$$",
    "restaurant_location": "Rome, Italy",
    "restaurant_latitude": 41.9028,
    "restaurant_longtitude": 12.4964,
    "restaurant_description": "A luxurious place offering gourmet Italian dishes.",
    "restaurant_image": "https://example.com/images/italian-bliss.jpg",
    "restaurant_menu": ["Ravioli", "Truffle Pizza", "Panna Cotta"]
}
```
### DELETE /delete/{restaurant_name}
Delete specific restaurant by restaurant name

## User Route /user
### POST [/login]
Login and sign Json Web Token


Request Body Example:
```js
{
    "user_name": String,
    "user_password": String
}
```
Response Example:
```js
{
    "user": "test",
    "token": JsonWebToken
}
```
### POST /signup
Signup

Requested body Example:
```js
{
    "user_name": String,
    "user_email": String,
    "user_password": String
}
```

### GET /logout
Clear token

## UserProfile /userProfile
Headers -> authorization: JsonWebToken
### GET /{username}
Get User Profile by username
Response Example:
```js
{
    "user_name": "john_doe",
    "food_preferences": ["Italian", "Thai", "Mexican"],
    "distance_in_km_preference": 10,
    "allergies": ["Peanuts", "Dairy"],
    "liked_menu": ["Pasta Carbonara", "Pad Thai", "Tacos"],
    "disliked_menu": ["Sushi", "Oysters"]
}
```
### PUT /edit/{username}
Edit user profile by username
Requested body example:
```js
{
    "user_name": "john_doe",
    "food_preferences": ["Italian", "Thai", "Mexican"],
    "distance_in_km_preference": 10,
    "allergies": ["Peanuts", "Dairy"],
    "liked_menu": ["Pasta Carbonara", "Pad Thai", "Tacos"],
    "disliked_menu": ["Sushi", "Oysters"]
}
```
### PUT /reactions/{username}
Update liked/disliked menu on user profile by username
Requested body example:
```js
{
    "username": "test",
    "liked_menu": ["Pasta Carbonara", "Pad Thai", "Tacos"],
    "disliked_menu": ["Sushi", "Oysters"]
}
```

## History /history
### GET /{username}
Get user history by username

Response Example:
```js
{
    "user_name": "john_doe",
    "history_detail": [
        {
            "menu_name": "Spaghetti Carbonara",
            "menu_price": 12.5,
            "restaurant_name": "Italian Delight",
            "date": "2025-01-01T12:00:00.000Z"
        },
        {
            "menu_name": "Pad Thai",
            "menu_price": 8.0,
            "restaurant_name": "Noodle House",
            "date": "2025-01-05T18:30:00.000Z"
        }
    ]
}
```
### POST /create
Create a new history entry

Request Body Example:

```js
{
    "user_name": "john_doe",
    "history_detail": [
        {
            "menu_name": "Spaghetti Carbonara",
            "menu_price": 12.5,
            "restaurant_name": "Italian Delight",
            "date": "2025-01-01T12:00:00.000Z"
        }
    ]
}
```

### PUT /update/{username}
Update user history by username

Request Body Example:
```js
{
    "user_name": "john_doe",
    "history_detail": [
        {
            "menu_name": "Margherita Pizza",
            "menu_price": 10.0,
            "restaurant_name": "Italian Delight",
            "date": "2025-01-10T14:00:00.000Z"
        }
    ]
}
```

### GET /delete/{username}
Clear history for a specific user by username

Response Example:
```js
{
    "message": "History for user 'john_doe' has been cleared successfully."
}

```



