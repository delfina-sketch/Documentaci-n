# 📌 Stock de seguridad por SKU



### Descripción

Este componente permite forzar el estado de **sin stock** en SKUs puntuales aunque tengan stock real cargado en VTEX, configurando un umbral mínimo por SKU. Cuando el stock real de un SKU es menor o igual al umbral configurado, la variante queda bloqueada para la compra: se muestra en la ficha de producto, pero figura como no disponible. El objetivo es evitar problemas de logística en productos de alta rotación o con bajo stock crítico, manteniendo la variante visible en la web para no romper la grilla de talles.

### Pasos para la configuración

1.  Ingresar al admin de la app.&#x20;

    <figure><img src="../../.gitbook/assets/image (137).png" alt=""><figcaption></figcaption></figure>
2. Al ingresar, en la parte superior podemos visualizar tres tarjetas resumen con el estado general de la app:
   1. **Thresholds configurados:** cantidad total de SKUs que tienen un umbral de safety stock activo.
   2. **SKUs en riesgo:** cantidad de SKUs cuyo stock actual es menor o igual al umbral configurado, por lo que están bloqueados en la web.
   3.  **Última actualización:** fecha y hora del último recálculo de stock y riesgo.

       <figure><img src="../../.gitbook/assets/Captura de pantalla 2026-05-19 a la(s) 12.03.42 p. m..png" alt=""><figcaption></figcaption></figure>
3. Para agregar o actualizar un único SKU, utilizamos el bloque **Agregar o actualizar individual**. Debemos completar dos campos:
   1. **SKU ID:** ID del SKU al cual queremos aplicarle el safety stock.
   2. **Threshold:** umbral mínimo de stock. Cuando el stock real del SKU sea menor o igual a este valor, el SKU se mostrará como sin stock en la web.
   3.  Una vez completados ambos campos, hacemos click en **Guardar** para que se aplique la configuración.

       <figure><img src="../../.gitbook/assets/Captura de pantalla 2026-05-19 a la(s) 12.04.30 p. m..png" alt=""><figcaption></figcaption></figure>
4. Para cargar múltiples SKUs al mismo tiempo, utilizamos el bloque **Importación masiva**. Tenemos dos opciones:
   1. **Pegado desde Excel / CSV:** podemos pegar las filas directamente en el cuadro de texto. El encabezado debe ser `skuId,threshold` o `identificador,threshold`. Cada fila representa un SKU con su umbral correspondiente. Las filas con **RefId** se resuelven automáticamente al SKU ID correspondiente.
   2. **Subir CSV:** desde el botón **Subir CSV** podemos cargar un archivo con el mismo formato. También está disponible el botón **Descargar plantilla** para obtener un archivo CSV base con la estructura correcta.
   3.  Una vez cargadas las filas, hacemos click en **Previsualizar** para validar que los datos sean correctos. Si está todo bien, hacemos click en **Confirmar importación** para aplicar los cambios.

       <figure><img src="../../.gitbook/assets/Captura de pantalla 2026-05-19 a la(s) 12.07.00 p. m..png" alt=""><figcaption></figcaption></figure>
5. En la parte inferior se encuentra la tabla **Thresholds configurados**, donde podemos ver el listado completo de SKUs con safety stock activo. La tabla muestra las siguientes columnas:
   1. **SKU ID:** identificador del SKU.
   2. **Umbral:** valor de threshold configurado.
   3. **Stock actual:** stock real cargado en VTEX en este momento.
   4. **Estado:** indica si el SKU está **en riesgo** (stock actual ≤ umbral, bloqueado en la web) o no.
   5. **Actualizado:** fecha y hora del último cambio.
   6.  **Eliminar:** ícono de tacho que permite quitar la configuración de safety stock de ese SKU.

       <figure><img src="../../.gitbook/assets/Captura de pantalla 2026-05-19 a la(s) 12.07.14 p. m..png" alt=""><figcaption></figcaption></figure>
6. Para facilitar la búsqueda dentro de la tabla, podemos usar:
   1. **Filtrar por SKU ID:** campo de búsqueda que filtra la tabla por ID.
   2. **Solo en riesgo:** toggle que filtra la tabla mostrando únicamente los SKUs que actualmente están bloqueados.
   3. **Exportar actuales:** botón que descarga un CSV con el estado actual de todos los thresholds configurados.

> ℹ️ Tener en cuenta que cuando un SKU queda bloqueado por safety stock, en el front la variante se muestra deshabilitada (en gris) con el texto **"Sin stock"**, pero permanece visible en la ficha de producto para mantener la grilla de talles completa.
