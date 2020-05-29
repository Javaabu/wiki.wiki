Are you constantly getting memory limit exceeding for composer on Windows? Then set the memory limit to unlimited by doing the following:

On Windows 10;

Goto C:\ProgramData\ComposerSetup\bin

Edit: composer.bat

```
@echo OFF
:: in case DelayedExpansion is on and a path contains ! 
setlocal DISABLEDELAYEDEXPANSION
php -d memory_limit=-1 "%~dp0composer.phar" %*
```

More info https://stackoverflow.com/questions/49212475/composer-require-runs-out-of-memory-php-fatal-error-allowed-memory-size-of-161