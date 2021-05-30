Follow these instructions https://gist.github.com/tojibon/326d1df3d9a260fc3bdf
Where to find DLL https://pecl.php.net/package/imagick (Go for x64 Thread Safe)
How to add Imagick dll to php.ini https://www.php.net/manual/en/imagick.setup.php


## Deprecated 

Follow these instructions
https://ourcodeworld.com/articles/read/349/how-to-install-and-enable-the-imagick-extension-in-xampp-for-windows

If you get Imagick version mismatch warning, then add the following to your php.ini file
```
imagick.skip_version_check=1
```

More info https://github.com/Imagick/imagick/issues/144
 