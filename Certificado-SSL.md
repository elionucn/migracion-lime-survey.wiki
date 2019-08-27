Para instalar el certificado SSL:


1. Crear el archivo de configuración del virtualhost:

```sh
sudo vim /etc/httpd/conf.d/<dominio>.conf
```

Agregar el contenido:
```sh
<VirtualHost *:80>                                                                                                                                                                                   
 ServerName <domain>                                                                                                                                                                               
 ServerAlias <subdomain.domain>                                                                                                                                                                    
 DocumentRoot /var/www/<app_folder>                                                                                                                            
</VirtualHost> 
```

2. Configurar CertBot:
Tomado de https://certbot.eff.org/lets-encrypt/centosrhel7-apache

Ejecutar los comandos:
```sh
sudo yum -y install yum-utils
sudo yum-config-manager --enable rhui-REGION-rhel-server-extras rhui-REGION-rhel-server-optional
sudo yum install certbot python2-certbot-apache
```

Configurar CertBot:
```sh
sudo certbot --apache
# suministrar los parámetros solicitados
```

Configurar renovación automática:
```sh
sudo echo "0 0,12 * * * root python -c 'import random; import time; time.sleep(random.random() * 3600)' && certbot renew" | sudo tee -a /etc/crontab > /dev/null
```

Una vez configurado el certificado el archivo `/etc/httpd/conf.d/<dominio>.conf` queda así:
```sh
<VirtualHost *:80>                                                                                                                                                                                   
 ServerName fucn.cloud                                                                                                                                                                               
 ServerAlias encuestas.fucn.cloud                                                                                                                                                                    
 DocumentRoot /var/www/limesurvey                                                                                                                                                                    
RewriteEngine on                                                                                                                                                                                     
RewriteCond %{SERVER_NAME} =fucn.cloud [OR]                                                                                                                                                          
RewriteCond %{SERVER_NAME} =encuestas.fucn.cloud                                                                                                                                                     
RewriteRule ^ https://%{SERVER_NAME}%{REQUEST_URI} [END,NE,R=permanent]                                                                                                                              
</VirtualHost> 
```