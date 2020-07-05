# **COMPLIANCE REPORT**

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

El API fue construido con el framework web Flask y la extensión flask-restful, la cual permite el uso de clases para el manejo de las peticiones.

Este programa contiene dos clases: Data e Inventory

`class Data()` 
Se encarga de la gestión y almacenamiento de los datos recopilados por el agente, de manera persistente en la base de datos embebida(SQLite), como para exportar los resultados en archivos JSON y CSV.

> Esta clase cuenta con dos métodos:

> `db(post_data) `realiza las actividades de crear e inicializar la base de datos, así como de almacenar los datos recibidos. La funcionalidad creada permite que la base de datos se cree automáticamente y no sea necesario hacer algún proceso externo por fuera de la aplicación.

`export_to_file(post_data) ` consolida la información del inventario y genera los reportes en JSON y CSV


`class Inventory()`
Procesa todas las peticiones del agente y gestiona el recurso expuesto(endpoint) para recibir de manera correcta los datos recolectados.

> Soporta los métodos HTTP: `get(self)` y `post(self) `. Otros métodos como PUT y DELETE no fueron incluidos como parte de esta versión inicial, al no ser requeridos como parte de la funcionalidad


