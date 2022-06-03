## User

Authorization: token "TOKEN"

- */user/signin POST:

Logs in with an existing user and password. Request example: `{ "email": "user@mail.com", "password": "1234" }`

- */user/signup POST:

Create a new user. Request example: `{ "email": "user@mail.com", "password": "1234" }`

- */user/profile GET:
WIP

***

## Products
- */product/ GET:

Get a list of all products on the database.

- */product/:id GET:

Find a product by id.

- */api/product/ POST:

Create a product. The image is atached by the form. Example body request:

> { "name": "Fertron 64", "price": 99, "description": "Fertron 64", "attributes": ["audio stereo", "CD ROM", "memory card"], "main_features": ["usb", "br reader", "etc"], "available_quantity": 99 }

- */api/product/:id PUT:

Update a product. Find by id.

Para probar el POST/PUT en Insomnia usar "Multipart" como tipo de Body.
Enviar el objeto con propiedades bajo en nombre "data" y la imagen bajo el nombre "image" con el tipo "file".
No olvidar pasar la id como parametro.
Si cambiamos la imagen también enviar con el nombre "new_img" cualquier texto.

![ejemplo insomnia](https://res.cloudinary.com/dsyjj0sch/image/upload/v1653717344/insomnia_v2_f5tvaf.jpg)

- */api/product/:id DELETE:

Delete one product. Find by id. Images stored on media database are deleted too.

- */api/product/deleteall DELETE: 

Delete all products on database. Images stored on Cloudinary linked to these products are deleted too.

***

## Cart

- */cart/ GET:

Gets user's cart. The ID needed is stored on the request when the user sign in. `req.user.id`

- */cart/:id POST: 

Adds a product to user's cart. ID delivered by params.

- */cart/:id DELETE: 

Removes the product from the users cart. ID delivered by params.

- */cart/empty DELETE:

Empty user's cart. Utility for checkout. User ID needed: `req.user.id`

- */api/cart/delete DELETE - 

ADMIN ONLY. TESTING. Delete cart from database. User ID needed: `req.user.id`


***

## Whishlist

- */whishlist/ GET:

Gets user's whishlist. Returns an Array with products ID. The ID needed is stored on the request when the user sign in. `req.user.id`

- */whishlist/:id PUT:

Adds a product to user's whishlist. ID delivered by params.

- */whishlist/:id DELETE:

Removes a product from user's whishlist. ID delivered by params.

***

## Orders

- */order/ GET:

Gets all user's orders. The ID needed is stored on the request when the user sign in. `req.user.id`

- */api/order/all GET:

ADMIN ONLY. Gets all user's orders.

- */order/ POST:

Creates a new order entry. Arguments needed:
1. The user id on request (session active): `req.user.id`
2. An string indicating the status of the order: `req.body.status`
3. An Array with an Object per product on the list: `req.body.products`
>  `req.body.products: [{
>         product_name: String,
>         product_id: String,
>         price: Number,
>         quantity: Number
>     }]`

- */api/order/:id DELETE:

ADMIN ONLY. TESTING. Deletes orders by user ID (via params). If ID is not given, deletes ALL orders from the database.

***

## Checkout

- */checkout/ POST:

Realiza el pago. Recibe datos por body: `{id: 'paymentMethod.id', amount: 99, desription: 'PURCHASE DESCRIPTION'}`