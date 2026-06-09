# 📌 Guía de Talles

## Descripción

Se realizó un componente custom para la visualización de la guía de talles que se encuentra en la ficha de producto. A través de este, se puede ver las medidas de cada uno de los talles, cómo debe medirse el usuario, y también agregar al carrito desde la misma guía de talles.<br>

<figure><img src="../../.gitbook/assets/image (1).png" alt=""><figcaption></figcaption></figure>

{% hint style="info" %}
Cada uno de estos modelos tienen una imagen y detalle de como medirse distinta. \
Esta información se modifica vía JSON
{% endhint %}

## Pasos para la configuración

Para configurar la tabla de talles, se debe agregar el json con las medidas dentro de la especificacion del producto.&#x20;

### Paso a paso para agregar la tabla de talles

1.  Ingresar al **administrador de VTEX >** **Catálogo > Productos y Skus.**<br>

    <figure><img src="../../.gitbook/assets/16.png" alt=""><figcaption></figcaption></figure>
2.  Ingresar en el producto y completar la especificación llamada "Guía de talles" con el json.<br>

    <figure><img src="../../.gitbook/assets/especificacion.png" alt=""><figcaption></figcaption></figure>
3. También se podrá editar el campo de forma masiva, a través del CSV

<figure><img src="../../.gitbook/assets/image.png" alt=""><figcaption></figcaption></figure>

JSON EJEMPLO:

```
[
{"XS":"Cintura = 67.00, Largo Lateral = 34.00, Cadera = 98.00"},
{"S":"Cintura = 72.00, Largo Lateral = 35.00, Cadera = 103.00"},
{"M":"Cintura = 77.00, Largo Lateral = 36.00, Cadera = 108.00"},
{"L":"Cintura = 82.00, Largo Lateral = 37.00, Cadera = 113.00"},
{"XL":"Cintura = 87.00, Largo Lateral = 38.00, Cadera = 118.00"}
]
```

{% hint style="info" %}
Se deberán editar las medidas de Cintura, Largo Lateral y Cadera y completarlo por producto
{% endhint %}
