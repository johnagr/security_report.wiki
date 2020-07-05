# **SECURITY REPORT**

## **1. DESCRIPCIÓN FUNCIONAL**

La solución consta de un agente que se ejecuta en un máquina linux para recopilar información del sistema y un API endpoint que recibe los datos recolectados por el agente, los almacena en una base de datos y exporta en archivos CSV y JSON.

## **2. DESCRIPCIÓN TÉCNICA**

**AGENTE**

El agente está compuesto de: una clase "Inventory" y 6 métodos:

`processor_info()` se encarga de recopilar la información del procesador a través del comando **lscpu**

`processes_info()` se encarga de recopilar la información de los procesos en ejecución mediante el comando **ps**

`active_users()` obtiene la lista de usuarios logueados en el sistema, usando el comando **users**

`os_info()` obtiene el nombre del sistema operativo y su versión (ej. Ubuntu 20.04)

`ip_info()` recopila la IP de la máquina con el comando **hostname**

`send_data()` envia los datos recopilados al endpoint mediante el método post de la librería HTTP "requests"

**API**

El API fue construido con el framework web Flask y la extensión flask-restful, la cual permite el uso de clases para el manejo de las peticiones. Este componente, tiene configurado un endpoint o recurso(inventory) para la gestión de las peticiones.

Contiene dos clases: Data e Inventory

`class Data()` 
Se encarga de la gestión y almacenamiento de los datos recopilados por el agente, de manera persistente en la base de datos embebida(SQLite), como para exportar los resultados en archivos JSON y CSV.

Esta clase cuenta con dos métodos:

> `db(post_data) `realiza las actividades de crear e inicializar la base de datos, así como de almacenar los datos recibidos. La funcionalidad creada permite que la base de datos se cree automáticamente y no sea necesario hacer algún proceso externo por fuera de la aplicación. El archivo .db queda almacenado por defecto en la raiz de la carpeta donde se ejecutó el API.

> `export_to_file(post_data) ` consolida la información del inventario y genera los reportes en JSON y CSV. Los archivos quedan almacenados por defecto en la raiz de la carpeta donde se ejecutó el API.


`class Inventory()`
Procesa todas las peticiones del agente y gestiona el recurso expuesto(endpoint) para recibir de manera correcta los datos recolectados.

> Soporta los métodos HTTP: `get(self)` y `post(self) `. Otros métodos como PUT y DELETE no fueron incluidos como parte de esta versión inicial, al no ser requeridos como parte de la funcionalidad

El acceso al endpoint se realiza a través de `<URL>:5000/inventory`

## **3. CONFIGURACIÓN Y EJECUCIÓN**

**GENERALIDADES**

La base de instalación del sistema operativo, tanto para el agente como para el API, es `Debian Buster`; sin embargo, también fue probado en `Ubuntu 20.04`. 

El lenguaje de programación es Python 3.

Para su correcta operación, cada programa(agente y API) requieren de software y librerias que deben ser instaladas previamente. Cada componente cuenta con los requerimientos necesarios en los archivos `requirements.txt`

La base de datos utilizada es SQLite3 y se usa SQLAlchemy y pandas para la interacción con la misma desde la aplicación.

**EJECUCIÓN**

En la terminal de linux, ejecutar el comando: 
1. para el API:`api.py` 
1. para el agente: `agent.py `

Tanto el agente como el API no requieren parametros adicionales para su ejecución. De igual forma, fueron creados para que no requieran privilegios especiales a través de SUDO.


**CONTENEDORES**

La aplicación soporta el uso de contenedores mediante la plataforma DOCKER. En el repositorio se encuentran los archivos necesarios (Dockerfile) para generar un contenedor de cada programa. Teniendo en cuenta las prácticas recomendadas, cada programa tiene su propia configuración, esto con el fin que se creen contenedores independientes por función.

Las instrucciones para crear y ejecutar los contenedores se encuentra en la documentación oficial: [Build and run your image](https://docs.docker.com/get-started/part2/)
