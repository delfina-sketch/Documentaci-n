# 🧩 Integración ERP

### Introducción

La integración entre VTEX, LinkUp y el ERP propio de FarmRio sigue la misma arquitectura y metodología ya utilizada por Markova.\
El intercambio de información se realiza a través de **archivos FTP**, mediante los cuales se sincronizan los datos operativos principales del ecommerce:

* Stock
* Precios
* Órdenes

Este flujo permite mantener la información actualizada entre todas las plataformas, garantizando consistencia entre el sitio VTEX, el OMS y el ERP.

FTP\_HOST=ftp.markova.com\
FTP\_PASSWORD=Mark@1773\
FTP\_USER=userFarm

### Integración de Stock y Precios

#### **Mecanismo de sincronización**

La actualización de stock y precios del depósito central se realiza mediante **un único archivo** procesado a través del FTP.\
Este archivo contiene tanto la información de stock disponible como los precios asociados a cada SKU.

#### **Frecuencia**

* **Actualización completa (full):** cada **1 hora**, a partir de las **00:00 hs**.
* Debido a la baja cantidad de SKUs, se permite hacer una actualización full sin afectar la performance.

#### **Identificador utilizado**

* El campo utilizado para la vinculación es el **SKU Reference Code de VTEX** (`refId`), que permite mapear correctamente cada SKU del ERP con el catálogo de VTEX.



#### Método de actualización

El ERP nos envía la información usando **SKU, stock y precio**, pero en VTEX las actualizaciones no se realizan por SKU, sino por el **ID interno de VTEX**.&#x20;

Como manejamos muchos SKUs, para optimizar el proceso lo que hacemos es lo siguiente:primero verificamos si ya tenemos guardado el **ID de VTEX** correspondiente a ese SKU en nuestra base de datos.

* Si lo tenemos, usamos directamente ese ID para actualizar stock y precio.
* Si no lo tenemos, hacemos una búsqueda en VTEX para obtener el ID y lo guardamos.

El problema aparece cuando el producto es **recreado en VTEX** (por ejemplo, lo borran y lo vuelven a crear). En ese caso, el SKU sigue siendo el mismo, pero el **ID de VTEX cambia**, y nosotros quedamos con un **ID viejo** guardado en la base de datos.

En ese escenario, necesitamos detectar que el ID cambió y volver a buscar el ID correcto en VTEX para evitar errores en las actualizaciones.

***

### Integración de Órdenes

#### **Mecanismo de sincronización**

Las órdenes generadas en VTEX se envían al ERP mediante un archivo FTP, gestionado a través de LinkUp.\
Cada archivo contiene el detalle de las órdenes creadas en la última ventana de sincronización.

#### **Frecuencia**

* Envío de órdenes: **cada 1 hora**, ejecutándose **a la media hora** (por ejemplo: 12:30, 13:30, 14:30, etc.).

#### **Contenido del archivo**

Incluye información clave para la gestión en ERP:

* Número de orden VTEX
* Datos del cliente
* Productos y SKUs
* Cantidades
* Tipo de entrega (envío o retiro)
* Datos para logística según corresponda
