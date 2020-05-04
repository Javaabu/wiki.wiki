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
- GET requests should not have any side-effectts, i.e, it should not be used to update or store anything
- For POST/PUT/PATCH requests, the response should include the updated resource

eg:
```
GET /products/:product_id/categories/:category_id
```