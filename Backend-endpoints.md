## User

- */user/signin POST:

Logs in with an existing user and password. Request example: `{ "email": "user@mail.com", "password": "1234" }`

- */user/signup POST:

Create a new user. Request example: `{ "email": "user@mail.com", "password": "1234" }`

- */user/profile GET:
WIP
- */user/logout GET:
WIP

***

## Products
- */product/ GET:

Get a list of all products on the database.

- */product/:id GET:

Find a product by id.

- */product/ POST:

Create a product. The image is atached by the form. Example body request:

> `{
> 	"name": "Fertron 64",
> 	"price": 99,
> 	"description": "Fertron 64",
> 	"attributes": ["audio stereo", "CD ROM", "memory card"],
> 	"main_features": ["usb", "br reader", "etc"]
> }`
- */product/:id PUT:

Update a product. Find by id.

Para probar el POST/PUT en Insomnia usar "Multipart" como tipo de Body.
Enviar el objeto con propiedades bajo en nombre "data" y la imagen bajo el nombre "image" con el tipo "file".
No olvidar pasar la id como parametro.
Si cambiamos la imagen también enviar con el nombre "new_img" cualquier texto.

![ejemplo insomnia](https://res.cloudinary.com/dsyjj0sch/image/upload/v1653717344/insomnia_v2_f5tvaf.jpg)

- */product/:id DELETE:

Delete one product. Find by id. Images stored on Cloudinary are deleted too.

- */product/deleteall DELETE: 

Delete all products on database. Images stored on Cloudinary linked to these products are deleted too.

***

## Cart

- */cart/ GET:

Gets user's cart. The ID needed is stored on the request when the user sign in. `req.user.id`

- */cart/ PUT: 

Adds a product to user's cart. Request example: `{ "product": { "productId": "ID", "quantity": 1 } }`

- */cart/ DELETE: 

Removes the product from the users cart. Request example: `{product: id}`

- */cart/empty DELETE:

Empty user's cart. Utility for checkout. User ID needed: `req.user.id`

- */cart/delete DELETE - 

Delete cart from database (testing utility). User ID needed: `req.user.id`


***

## Whishlist

- */whishlist/ GET:

Gets user's whishlist. Returns an Array with products ID. The ID needed is stored on the request when the user sign in. `req.user.id`

- */whishlist/ PUT:

Adds a product to user's whishlist. Request example: `{ "product": "ID" }`

- */whishlist/ DELETE:

Removes a product from user's whishlist. Request example: `{ "product": "ID" }`
