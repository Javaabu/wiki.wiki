Hint: replace `products` with plural form of your resource

```
GET /products (index)
GET /products/:id (show single resource)
POST /products (store new)
PUT/PATCH /products/:id (update an existing one)
DELETE /products/:id (delete a resource)
```

- For resources with multiple words in their name, use slug case separated by - (eg: `product-categories`)
- For nested resources, use the same convention as above, but with the parent resource prefixed.

eg:
```
GET /products/:product_id/categories/:category_id
```