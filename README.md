# Práctica web-lab-3: Configuración de HTTPS en Apache2 y Cortafuegos UFW

## 1. Descripción de la práctica

En esta práctica se asegura el servidor web Apache2 desplegado en la máquina virtual mercurio.olimpo.test (192.168.57.11) mediante:

1. Instalación y activación del cortafuegos **UFW** permitiendo tráfico SSH y el perfil WWW Full (puertos 80/TCP y 443/TCP).
2. Generación de un **certificado SSL autofirmado** con soporte **SAN** (*Subject Alternative Name*) para olimpo.test y *.olimpo.test (apolo.olimpo.test, atenea.olimpo.test).
3. Configuración de **VirtualHosts HTTPS** (puerto 443) para apolo.olimpo.test y atenea.olimpo.test, conservando las directivas de control de acceso, errores personalizados y autenticación básica previas.
4. Configuración de **redirecciones automáticas HTTP (80) $\rightarrow$ HTTPS (443)** en ambos dominios.
5. Automatización completa del despliegue en apache2-provision.sh y validación mediante pruebas con **Hurl**.

---

## 2. Instalación y configuración del cortafuegos UFW

Se instala el paquete ufw en la máquina mercurio:

`sudo apt install ufw`

![Instalación de UFW](caps/1.png)

Se habilita el acceso por SSH para mantener la conectividad con Vagrant:

`sudo ufw allow ssh`

![Regla SSH en UFW](caps/2.png)

Al intentar habilitar el perfil "Apache Full", UFW devuelve un error indicando que no existe. Esto ocurre porque dicho perfil es propio de distribuciones como Ubuntu, mientras que en Debian 12 (Bookworm) el paquete de UFW registra las aplicaciones web genéricas bajo los perfiles WWW (puerto 80), WWW Secure (puerto 443) y WWW Full (puertos 80 y 443). Al listar las aplicaciones disponibles con sudo ufw app list se verifica que el perfil correcto para permitir ambos puertos simultáneamente es **WWW Full**:

`sudo ufw app list`

![Listado de perfiles de aplicaciones en UFW](caps/3.png)

Se añade la regla "WWW Full", se activa el cortafuegos y se verifica su estado:

`sudo ufw allow "WWW Full"
sudo ufw enable
sudo ufw status`

![Activación y estado de UFW](caps/4.png)

---

## 3. Habilitación de SSL y generación del certificado autofirmado

Se activa el módulo ssl de Apache2 y se reinicia el servicio:

`sudo a2enmod ssl
sudo systemctl restart apache2`

![Activación del módulo SSL en Apache2](caps/5.png)

Se crea el fichero files/mercurio.olimpo.test/olimpo.cnf definiendo los datos del certificado y la extensión subjectAltName (*.olimpo.test y olimpo.test):

`ini
default_bits = 2048
default_keyfile = /etc/ssl/private/olimpo.test.key
distinguished_name = req_distinguished_name
x509_extensions = v3_req
prompt = no

[ req_distinguished_name ]
countryName = ES
stateOrProvinceName = Andalucía
localityName = Granada
organizationName = Olimpo SA
organizationalUnitName = OlimpoDev
commonName = *.olimpo.test
emailAddress = webmaster@olimpo.test

[ v3_req ]
basicConstraints = CA:FALSE
keyUsage = nonRepudiation, digitalSignature, keyEncipherment
subjectAltName = @alt_names

[ alt_names ]
DNS.1 = *.olimpo.test
DNS.2 = olimpo.test`

![Fichero de configuración olimpo.cnf](caps/6.png)

A partir de olimpo.cnf, se genera la clave privada y el certificado autofirmado con OpenSSL:

`sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout /etc/ssl/private/olimpo.test.key \
  -out /etc/ssl/certs/olimpo.test.crt \
  -config /vagrant/files/mercurio.olimpo.test/olimpo.cnf`

![Generación del certificado autofirmado con OpenSSL](caps/7.png)

Se verifica que ambos ficheros se han creado correctamente en /etc/ssl/:

`sudo ls -l /etc/ssl/certs/olimpo.test.crt /etc/ssl/private/olimpo.test.key`

![Comprobación de archivos generados](caps/8.png)

Se comprueba que la extensión X509v3 Subject Alternative Name incluye ambos dominios:

`openssl x509 -in /etc/ssl/certs/olimpo.test.crt -noout -text | grep -A 2 "Subject Alternative Name"`

![Verificación de Subject Alternative Name](caps/9.png)

Por seguridad, se restringe el acceso a la clave privada al grupo ssl-cert (640) y se asigna 644 al certificado público:

`sudo chown root:ssl-cert /etc/ssl/private/olimpo.test.key
sudo chmod 640 /etc/ssl/private/olimpo.test.key
sudo chown root:root /etc/ssl/certs/olimpo.test.crt
sudo chmod 644 /etc/ssl/certs/olimpo.test.crt`

![Ajuste de permisos de clave y certificado](caps/10.png)

---

## 4. Configuración de VirtualHosts HTTPS y redirección HTTP $\rightarrow$ HTTPS

### 4.1. Sitio apolo.olimpo.test

Se crea files/mercurio.olimpo.test/apolo.olimpo.test.ssl.conf en el directorio sincronizado del proyecto para atender peticiones por el puerto 443 con SSLEngine on, exigiendo conexión cifrada (SSLRequireSSL) y conservando las restricciones de directorio (/privado, /solo-ip, /solo-dominio):

![Configuración SSL de apolo.olimpo.test](caps/11.png)

Dado que Apache2 lee los sitios disponibles desde el directorio interno /etc/apache2/sites-available/ (y no directamente desde la carpeta compartida /vagrant), es necesario copiar el fichero de configuración desde /vagrant/files/mercurio.olimpo.test/ a la ruta del sistema antes de habilitarlo con a2ensite y recargar el servicio:

`sudo cp /vagrant/files/mercurio.olimpo.test/apolo.olimpo.test.ssl.conf /etc/apache2/sites-available/
sudo a2ensite apolo.olimpo.test.ssl.conf
sudo apache2ctl configtest
sudo systemctl reload apache2`

![Activación del sitio SSL de Apolo](caps/12.png)

Tras añadir 192.168.57.11 apolo.olimpo.test atenea.olimpo.test al fichero hosts del anfitrión, se comprueba el acceso a https://apolo.olimpo.test en el navegador (puerto 443):

![Acceso HTTPS a apolo.olimpo.test](caps/13.png)

A continuación, se edita files/mercurio.olimpo.test/apolo.olimpo.test.conf para que el VirtualHost del puerto 80 redirija todo el tráfico hacia HTTPS:

`apache
<VirtualHost *:80>
    ServerName apolo.olimpo.test
    Redirect / [https://apolo.olimpo.test/](https://apolo.olimpo.test/)
</VirtualHost>`

![Configuración de redirección HTTP a HTTPS en Apolo](caps/14.png)

Se sobrescribe el fichero en /etc/apache2/sites-available/ con la versión actualizada que incluye la redirección, se valida la sintaxis y se recarga Apache2:

![Recarga de Apache2 tras configurar redirección en Apolo](caps/15.png)

Al acceder desde el navegador escribiendo http://apolo.olimpo.test, Apache redirige automáticamente al puerto 443 (https://apolo.olimpo.test/):

![Redirección automática HTTP a HTTPS en Apolo](caps/16.png)

### 4.2. Sitio atenea.olimpo.test

Se crea files/mercurio.olimpo.test/atenea.olimpo.test.ssl.conf para el puerto 443 manteniendo Options -Indexes y los mensajes de error personalizados (403 y 404):

![Configuración SSL de atenea.olimpo.test](caps/17.png)

Se actualiza files/mercurio.olimpo.test/atenea.olimpo.test.conf (puerto 80) para redirigir el tráfico HTTP a https://atenea.olimpo.test/:

![Configuración de redirección HTTP a HTTPS en Atenea](caps/18.png)

Al igual que con el sitio anterior, se copian tanto el nuevo fichero SSL como el fichero HTTP actualizado desde /vagrant/files/mercurio.olimpo.test/ hacia /etc/apache2/sites-available/ para que Apache2 cargue las definiciones de ambos puertos, se habilita el sitio seguro y se recarga el servicio:

`sudo cp /vagrant/files/mercurio.olimpo.test/atenea.olimpo.test.ssl.conf /etc/apache2/sites-available/
sudo cp /vagrant/files/mercurio.olimpo.test/atenea.olimpo.test.conf /etc/apache2/sites-available/
sudo a2ensite atenea.olimpo.test.ssl.conf
sudo apache2ctl configtest
sudo systemctl reload apache2`

![Activación de HTTPS y redirección en Atenea](caps/19.png)

Al navegar a http://atenea.olimpo.test, se verifica tanto la redirección a HTTPS como la respuesta 403 personalizada (You do not have permission to access atenea.olimpo.test):

![Verificación HTTPS y Error 403 en Atenea](caps/20.png)

---

## 5. Automatización y pruebas con Hurl

Todos los pasos anteriores (copia de VirtualHosts HTTP/HTTPS, habilitación de mod_ssl, generación del certificado con olimpo.cnf, permisos y reglas UFW) se han integrado en apache2-provision.sh, comprobando que tras vagrant destroy -f y vagrant up el servidor queda completamente operativo sin intervención manual.

Finalmente, se actualizan los ficheros test-apolo.en.hurl, test-atenea.en.hurl y test-seguridad.hurl para validar el acceso sobre https:// (usando --insecure por tratarse de un certificado autofirmado) y las redirecciones HTTP 302 desde el puerto 80:

`powershell
hurl --test --insecure --variable site=olimpo.test test-apolo.en.hurl
hurl --test --insecure --variable site=olimpo.test test-atenea.en.hurl
hurl --test --insecure --variable clave=usuario test-seguridad.hurl`

![Ejecución satisfactoria de los tests con Hurl](caps/21.png)