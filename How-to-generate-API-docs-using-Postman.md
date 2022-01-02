Export the collection in v1 format and the environment. Then run the following command.

```bash
postmanerator -output=./doc.html -collection=$YOUR_PROJECT/postman/collection.json -environment=$YOUR_PROJECT/postman/environment.json
```

Refer here to convert from version 2 to version 1 collections. https://ashiqf.com/tag/convert-postman-collection-from-v2-to-v1/ Postmanerator works well with only version 1.

More information at https://github.com/aubm/postmanerator

## Notes

If you get the following error when generating the doc, or if you get a blank template upon doc generation:
```
Failed to parse collection file: json: cannot unmarshal string into Go value of type struct
```

One of your routes might be causing the problem. Check for any routes that aren't implemented. Also try eliminating routes one by one. The last time the problem occurred, it was caused by PATCH/PUT /users/profile