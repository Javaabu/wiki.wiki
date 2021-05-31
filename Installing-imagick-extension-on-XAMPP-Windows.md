Follow these instructions
https://ourcodeworld.com/articles/read/349/how-to-install-and-enable-the-imagick-extension-in-xampp-for-windows

If you get Imagick version mismatch warning, then add the following to your php.ini file
```
imagick.skip_version_check=1
```

More info https://github.com/Imagick/imagick/issues/144
 