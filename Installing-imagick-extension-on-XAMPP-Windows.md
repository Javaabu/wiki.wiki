# Step 1
Find out the PHP version and settings. Need to find the PHP version, Architecture and Thread Safety. More info here https://stackoverflow.com/questions/39609951/cannot-load-imagick-library

# Step 2
Get an install a copy of imageMagick it just make sure it matches your Architecture, this also needs to be dll.exe rather that the static version. The files can be found at https://www.imagemagick.org/script/download.php#windows or https://sourceforge.net/projects/imagemagick/files/im7-exes/.

```
magick -version
```

# Step 3
Follow Step 2 onwards from here https://ourcodeworld.com/articles/read/349/how-to-install-and-enable-the-imagick-extension-in-xampp-for-windows

If you get Imagick version mismatch warning, then add the following to your php.ini file
```
imagick.skip_version_check=1
```

More info https://github.com/Imagick/imagick/issues/144
 