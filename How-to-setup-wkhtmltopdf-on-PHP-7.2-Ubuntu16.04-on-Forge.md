```
sudo apt-get install libfontconfig1 libxrender1
```

For Ubuntu 20
```
wget https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6-1/wkhtmltox_0.12.6-1.focal_amd64.deb
sudo dpkg -i wkhtmltox_0.12.6-1.focal_amd64.deb
sudo apt-get install -f
rm wkhtmltox_0.12.6-1.focal_amd64.deb
```

Install wkhtmltopdf from https://wkhtmltopdf.org/downloads.html. Use Ubuntu16 amd64 version.
```
wget https://github.com/wkhtmltopdf/wkhtmltopdf/releases/download/0.12.5/wkhtmltox_0.12.5-1.xenial_amd64.deb
sudo dpkg -i wkhtmltox_0.12.5-1.xenial_amd64.deb
```

You will most likely get an error about `libpng12-0` and how it was not installed. To fix this, add this custom PPA and install the package manually.

```
sudo add-apt-repository ppa:linuxuprising/libpng12
sudo apt update
sudo apt install libpng12-0
```

After installing, it's a good idea to tell apt to fix any broken packages from the previous wkhtmltopdf install.

```
sudo apt-get install -f
```
Remove the package file you downloaded earlier.

```
rm wkhtmltox_0.12.5-1.xenial_amd64.deb
```

If you're required to install `libpng12-0`, follow the instructions given here https://www.linuxuprising.com/2018/05/fix-libpng12-0-missing-in-ubuntu-1804.html

```bash
wget https://launchpad.net/~ubuntu-security/+archive/ubuntu/ppa/+build/15108504/+files/libpng12-0_1.2.54-1ubuntu1.1_amd64.deb
sudo dpkg -i libpng12-0_1.2.54-1ubuntu1.1_amd64.deb
sudo apt install xfonts-75dpi xfonts-base
sudo apt --fix-broken install
```

Install any required dependencies if prompted.

Also ensure that the wkhtmltopdf path is set as below in the .env file
```
WKHTML_PDF_BINARY="/usr/local/bin/wkhtmltopdf"
WKHTML_IMG_BINARY="/usr/local/bin/wkhtmltoimage"
```

## Thaana Rendering for Documents
To enable thaana support for rendered documents, download the 0.13 alpha version of wkhtmltopdf from https://github.com/wkhtmltopdf/obsolete-downloads/releases/tag/0.13.0-alpha
```
wget https://github.com/wkhtmltopdf/obsolete-downloads/releases/download/0.13.0-alpha/wkhtmltox-0.13.0-alpha-7b36694_linux-trusty-amd64.deb
```

You also need to install `libicu52`, which is a dependency for the alpha version of wkhtmltopdf. If you are running Ubuntu 16.04 (Xenial) or later, make sure to add the following to your sources list at `/etc/apt/sources.list`
```
deb http://security.ubuntu.com/ubuntu trusty-security main
```
Run the following commands to install `libicu52`

```
sudo apt-get install libicu52
```

If you have trouble installing libpng12-0 on Ubuntu 19/20, then refer to this comment https://askubuntu.com/a/1306248

Once successfully installed, install the wkhtmltopdf alpha package downloaded earlier
```
sudo dpkg -i wkhtmltox-0.13.0-alpha-7b36694_linux-trusty-amd64.deb
sudo apt-get install -y -f
```
If Error 500 (Server error) comes up when trying to render a document, please refer to this thread on [Unix StackExchange](https://unix.stackexchange.com/questions/192642/wkhtmltopdf-qxcbconnection-could-not-connect-to-display).
Once installed, change `WK_PDF_PATH` in your Laravel `.env` file to 
```
WK_PDF_PATH="xvfb-run /usr/local/bin/wkhtmltopdf"
```

There are known issues with this package and some features are still missing. Once version 0.13 is stable then these problems should not arise.

# Below instructions are deprecated, it's only given for reference. Follow the above instructions.

```
sudo apt-get install libfontconfig1 libxrender1
```

```
sudo apt-get install libssl1.0.0=1.0.2g-1ubuntu4.10 libssl-dev=1.0.2g-1ubuntu4.10 openssl=1.0.2g-1ubuntu4.10
```

- More info https://gist.github.com/kai101/99d57462f2459245d28b4f5ea51aa7d0
- Still more info https://github.com/wkhtmltopdf/wkhtmltopdf/issues/3001
- Some more info https://www.cyberciti.biz/faq/debian-ubuntu-linux-wkhtmltopdf-error-while-loading-shared-libraries-libxrender-so-1/

## Note
If you get an error saying "version not found" then you probably have a later version libssl-dev installed from a third party repo. Refer to this link for more info https://askubuntu.com/questions/989086/stuck-downgrading-libssl-on-ubuntu-16-04

You might also want to freeze libssl-dev from getting updated by running 
```
apt-mark hold libssl-dev
```