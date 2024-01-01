# All Endpoint  
## Menu Endpoint
### GET /api/menu/all
return all menu
```
[
    {
        "menu_name": "Iced Americano",
        "menu_category": "coffee",
        "menu_image": "link",
        "menu_sizes": [
            "12 Oz.",
            "16 Oz.",
            "20 Oz."
        ],
        "menu_sweetness": [
            "0%",
            "25%",
            "50"
        ],
        "menu_toppings": [
            {
                "1 extra shot": 10,
                "2 extra shot": 20,
                "whipcream": 10
            }
        ],
        "start_price": 45
    },
    {
        "menu_name": "Hot Americano",
        "menu_category": "coffee",
        "menu_image": "link",
        "menu_sizes": [
            "12 Oz.",
            "16 Oz.",
            "20 Oz."
        ],
        "menu_sweetness": [
            "0%",
            "25%",
            "50"
        ],
        "menu_toppings": [
            {
                "1 extra shot": 10,
                "2 extra shot": 20,
                "whipcream": 10
            }
        ],
        "start_price": 45
    }
]
```

### GET /api/menu/{name}
return requested menu
```
{
    "menu_name": "Hot Americano",
    "menu_category": "coffee",
    "menu_image": "link",
    "menu_sizes": [
        "12 Oz.",
        "16 Oz.",
        "20 Oz."
    ],
    "menu_sweetness": [
        "0%",
        "25%",
        "50"
    ],
    "menu_toppings": [
        {
            "1 extra shot": 10,
            "2 extra shot": 20,
            "whipcream": 10
        }
    ],
    "start_price": 45
}
```

### POST /api/menu/create
create menu
```
body = {
    menu_name: {
        type: String,
        required: true
    },
    menu_category: {
        type: String,
        required: true
    },
    menu_image: {
        type: String,
        required: true
    },
    menu_sizes: {
        type: Array,
        required: true
    },
    menu_sweetness: {
        type: Array,
        required: true
    },
    menu_toppings: {
        type: Array,
        required: true
    },
    start_price: {
        type: Number,
        required: true
    }
}
```

### PUT /api/menu/edit/{menu_name}
edit menu by menu_name
```
body = {
    menu_name: {
        type: String,
        required: true
    },
    menu_category: {
        type: String,
        required: true
    },
    menu_image: {
        type: String,
        required: true
    },
    menu_sizes: {
        type: Array,
        required: true
    },
    menu_sweetness: {
        type: Array,
        required: true
    },
    menu_toppings: {
        type: Array,
        required: true
    },
    start_price: {
        type: Number,
        required: true
    }
}
```
### DELETE /api/menu/delete/{menu_name}
delete specific menu

### GET /api/menu/analysis/{year}/{month}
return specific menu analysis

## Category Endpoint
### GET /api/category/all
return all category
```
[
    {
        "category_name": "coffee",
        "category_list": [
            "Iced Americano",
            "Hot Americano"
        ]
    },
    {
        "category_name": "tea",
        "category_list": []
    },
    {
        "category_name": "soda",
        "category_list": []
    },
    {
        "category_name": "juice",
        "category_list": []
    },
    {
        "category_name": "dessert",
        "category_list": []
    },
    {
        "category_name": "others",
        "category_list": []
    }
]
```
### GET /api/category/{category_name}/menu
return all menu in category
```
[
    "Iced Americano",
    "Hot Americano"
]
```

### POST /api/category/create (Backend only)
```
body = {
    category_name: {
        type: String,
        required: true
    },
    category_list: {
        type: Array,
        required: true
    }
}
```

## Promotion Endpoint
### GET /api/promotion/all
return all promotion

### POST /api/promotion/create
create promotion
```
body = {
    promotion_name: {
        type: String,
        required: true
    },
    promotion_type: {
        type: String,
        required: true
    },
    promotion_discount: {
        type: Number,
        required: true
    },
    promotion_expired: {
        type: Date,
        required: true
    },
    promotion_image: {
        type: String,
        required: true
    }
}
```

### PUT /api/promotion/edit/{promotion_name}
edit promotion by promotion_name
```
body = {
    promotion_name: {
        type: String,
        required: true
    },
    promotion_type: {
        type: String,
        required: true
    },
    promotion_discount: {
        type: Number,
        required: true
    },
    promotion_expired: {
        type: Date,
        required: true
    },
    promotion_image: {
        type: String,
        required: true
    }
}
```
### DELETE /api/promotion/delete/{promotion_name}
delete promotion by promotion name

## Order Endpoint
### GET /api/order/{order_queue}
return specific order

### GET /api/order/all
return all order

## Revenue Endpoint
### GET /api/revenue/monthly/{year}/{month}
return specific monthly revenue at requested year

### GET /api/revenue/yearly/{year}
return specific yearly revenue at requested year

## Image Endpoint
### POST /api/img/upload
upload image