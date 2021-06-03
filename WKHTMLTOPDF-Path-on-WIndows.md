If you're having trouble getting the wkhtmltopdf path to work on Windows (especially on later versions of the package), try the following path in .env:

```dotenv
WKHTML_PDF_BINARY="C://\"Program Files\"/wkhtmltopdf/bin/wkhtmltopdf.exe"
WKHTML_IMG_BINARY="C://\"Program Files\"/wkhtmltopdf/bin/wkhtmltoimage.exe"
```

More info [here](https://github.com/KnpLabs/snappy/issues/44)