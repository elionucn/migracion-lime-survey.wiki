Para la generación de respaldos de las bases de datos, se requiere que se conecte un usuario y para que no pida clave se debe realizar lo siguiente:

En el home del root crear el siguiente archivo
```sh
~/
touch .my.cnf
```

Y lo editamos de la siguiente manera:
```sh
[mysqldump]
host = your_MySQL_server_name_or_IP
port = 3306
user = database_user_name
password = database_password
```

**Ahora para el scritp que se se ha crado para la generación de los respaldos, pasara directamente a ejecutar sin pedir la contraseña del usuario de la base de datos.**
