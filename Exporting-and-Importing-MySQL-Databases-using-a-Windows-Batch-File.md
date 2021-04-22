## Exporting
```
mysql -uroot -p -s -N -e "SHOW DATABASES" | for /F "usebackq" %%D in (`findstr /V "information_schema performance_schema"`) do mysqldump %%D -uroot -p > .\%%D.sql
```

## Importing
```
for %%D in (*.sql) do mysql -u root -e "CREATE DATABASE IF NOT EXISTS %%~nD"; && mysql -u root %%~nD < %%D
```