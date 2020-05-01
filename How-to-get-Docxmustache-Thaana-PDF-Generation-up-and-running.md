
The mustache templating mentioned in the title refers to [wrklst/docxmustache](https://github.com/wrklst/docxmustache). This enables template manipulation using the [mustache syntax](https://mustache.github.io/). 

If you already have docxmustache installed on your Laravel project, continue. If not,

`composer install wrklst/docxmustache`

## Dependencies
* LibreOffice
* LibreOffice Writer
* Java JDK & JRE
* [Thaana fonts (Faseyha and/or 'MV Faruma')](https://dhivehi.mv/fonts)

## Dependency Install Instructions
	sudo apt-get update
    sudo apt-get install libreoffice-common -y
    sudo apt-get install libreoffice-writer -y
    sudo apt install default-jre -y
    sudo apt install default-jdk -y
    mkdir .fonts
    wget https://dhivehi.mv/fonts/data/df/Faruma.otf -P ~/.fonts/
    wget https://dhivehi.mv/fonts/data/df/MV_Faseyha.otf -P ~/.fonts/
    sudo fc-cache -fv
    
   Lets dive into each command. 
   

 1. Updates the repository lists.
 2. Installs all common LibreOffice files onto the server.
 3. Installs LibreOffice Writer onto the server. `libreoffice-writer` depends on `libreoffice-common`. So for some reason, this is not installed automatically with the common package. This is a crucial package as this is what actually is needed for the conversion. (Took us forever to find that out)
 4. Installs Java JRE. Needed for LibreOffice
 5. Installs Java JDK. Needed for LibreOffice and [wrklst/docxmustache](https://github.com/wrklst/docxmustache).
 6. Makes directory to download fonts to.
 7. Downloads Faruma font.
 8. Downloads 'MV Faseyha' font.
 9. Rebuilds the system font cache including the two new fonts that we downloaded.

The dhivehi fonts are only required if you need to generate PDF documents in Thaana. If you don't need it, disregard commands 6 through 9. 

## Using LibreOffice to convert to PDF.
To convert a file to PDF using LibreOffice use the command

    soffice --convert-to pdf /absolute-path-to-input/file.ext
This will convert the input file to PDF and save to the current working directory.
If your filenames have spaces, use double quotes when entering filename.

Aaaand that's it.
