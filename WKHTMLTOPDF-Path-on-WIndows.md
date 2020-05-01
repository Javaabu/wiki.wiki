If you're having trouble getting the wkhtmltopdf path to work on Windows (especially on later versions of the package), try the following path in .env:

```dotenv
WK_PDF_PATH="C://\"Program Files\"/wkhtmltopdf/bin/wkhtmltopdf.exe"
WK_IMAGE_PATH="C://\"Program Files\"/wkhtmltopdf/bin/wkhtmltoimage.exe"
```

More info [here](https://github.com/KnpLabs/snappy/issues/44)