To enable thaana support for rendered documents, download the 0.13 alpha version of wkhtmltopdf from https://github.com/wkhtmltopdf/obsolete-downloads/releases/tag/0.13.0-alpha
```
wget https://github.com/wkhtmltopdf/obsolete-downloads/releases/download/0.13.0-alpha/wkhtmltox-0.13.0-alpha-7b36694_linux-trusty-amd64.deb
sudo dpkg -i wkhtmltox-0.13.0-alpha-7b36694_linux-trusty-amd64.deb
```
---
You also need to install `libicu52`, which is a dependency for the alpha version of wkhtmltopdf. If you are running Ubuntu 16.04 (Xenial) or later, make sure to add the following to your sources list at `/etc/apt/sources.list`
```
deb http://security.ubuntu.com/ubuntu trusty-security main
```
Run the following commands to install `libicu52`

```
sudo apt-get install libicu52
```
---
You will most likely get an error about `libpng12-0` and how it was not installed. To fix this, add this custom PPA and install the package manually.

```
sudo add-apt-repository ppa:linuxuprising/libpng12
sudo apt update
sudo apt install libpng12-0
```
---
After installing, it's a good idea to tell apt to fix any broken packages from the previous wkhtmltopdf install.

```
sudo apt-get install -f
```
Remove the package file you downloaded earlier.

```
rm wkhtmltox-0.13.0-alpha-7b36694_linux-trusty-amd64.deb
```

Install any required dependencies if prompted.

---
You will need `xvfb` to actually run this on the server. Go ahead and install it.

```
sudo apt install xvfb
```

You can add the following variables to your environment file to be used in the project
Also ensure that the wkhtmltopdf path is set as below in the .env file
```
WKHTML_PDF_BINARY="xvfb-run /usr/local/bin/wkhtmltopdf"
WKHTML_IMG_BINARY="xvfb-run /usr/local/bin/wkhtmltoimage"
```