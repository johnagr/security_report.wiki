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
