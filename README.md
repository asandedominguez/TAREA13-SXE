# TAREA13-SXE -  El ciclo de gestión

## <u>Adrián Sande Domínguez</u>

### NOTAS

1 -> No se explica de nuevo lo que ya se haya hecho en la anterior práctica o puntos previamente explicados. Considero que no es necesario teniendo en cuenta que es una continuacíon de esta, de este modo también se centrará toda la atención en los puntos importantes y concepto nuevos.

### PASOS PREVIOS:

Antes de comenzar a explicar cada ejercicio punto por punto, en este apartado se mencionarán las operaciones previas a la realización propiamente dicha de la práctica:

1 -> Se hizo un duplicado de la base de datos real para tener un control mas óptimo de los errores. En la siguiente imagen se aprecia este proceder:

2 -> Todas las operaciones se hicieron con privilegios de administrador (ya que explicó en la anterior tarea como acceder a este modo).

![1](CAPTURAS-SXE-TAREA13/Captura%20desde%202026-12-02%2008-42-32.png)

### EJERCICIO 1. ESTRUCTURA Y EXISTENCIAS. capturas de la lista de almacenes, de la configuración de Tienda Vigo, de la ficha de un portátil con el rastreo por números de serie y del ajuste de inventario aplicado

En este ejercicio se manejó una tienda ficticia de la empresa ParguelaPlus.

En primer lugar se activaron las opciones de gestión de inventario, para ello se accedió a la siguiente ubicación: "Inventario" -> "Configuración" -> "Ajustes".

Una vez aquí se activaran las siguientes opciones que se ven en pantalla:

**Ubicaciones de almacenamiento**

![Captura desde 2026-12-02 08-44-18.png](CAPTURAS-SXE-TAREA13/Captura%20desde%202026-12-02%2008-44-18.png)

**Números de serie, lote, y variantes**

![Captura desde 2026-12-02 08-44-46.png](CAPTURAS-SXE-TAREA13/Captura%20desde%202026-12-02%2008-44-46.png)

Sirven para: 

1 -> tener más de un almacén y que estos tengan mas de 1 ubicacion.

2 -> Tener un seguimiento de cada producto.

3 -> Los productos tengan versiones.

Para continuar se accedió a la siguiente ubicación: "Inventario" -> "Configuración" -> "Almacenes".

Aquí se encuentró un almacen creado por Odoo al instalar el módulo de inventario. Este fue renombrado y se le añadieron los datos que se ven en la siguiente imagen:

![Captura desde 2026-12-02 08-46-02.png](CAPTURAS-SXE-TAREA13/Captura%20desde%202026-12-02%2008-46-02.png)

Lo siguiente fue crear una dirección para la tienda. Se accedió a la siguiente ubicación: "Contactos" -> "ParguelaPlus S.L." -> "Añadir contacto".

Se creó con la información que se ve en las siguientes imagenes (la segunda confirma la creación de esta)

![a.png](CAPTURAS-SXE-TAREA13/a.png)

![b.png](CAPTURAS-SXE-TAREA13/b.png)

Lo siguiente fue crear un "almacén". Se accedió mediante la misma ubicación que el almacen central.

Se le dió a nuevo y se creó con la información que se ve en la siguiente imagen:

![Captura desde 2026-12-02 08-52-49.png](CAPTURAS-SXE-TAREA13/Captura%20desde%202026-12-02%2008-52-49.png)

Se marcó la siguiente opción porque la tienda no le compra a proveedores, si no que todo le llega a través del almacén central.

![Captura desde 2026-12-02 08-53-25.png](CAPTURAS-SXE-TAREA13/Captura%20desde%202026-12-02%2008-53-25.png)

Una vez hechos todos estos procedimientos se accedió al módulo de productos y se modificó la ficha de "HW-001 Portátil Pro 14"" y "HW-002 Portátil Básico 15"", ya que es necesario que estos tengan un seguimiento por número de serie. Se marco la opción "Rastrear inventario - Por número de serie", como se ve en la imagen:

![Captura desde 2026-12-02 08-58-31.png](CAPTURAS-SXE-TAREA13/Captura%20desde%202026-12-02%2008-58-31.png)

También se modificó la "Política de facturación" en cantidades entregadas para que se recoja solo lo que se a entregado (Esto se puede ver en la anterior imagen o la siguiente del otro producto en el apartado con la frase entrecomillada en esta explicación)

![Captura desde 2026-12-02 08-59-13.png](CAPTURAS-SXE-TAREA13/Captura%20desde%202026-12-02%2008-59-13.png)

Por último se añadierón una lista de productos a los almacenes para que existierán las existencias de los productos.

Para ello se accedió a "Inventario" -> "Operaciones" -> "Inventario físico" -> "Nuevo", y se añadieron los productos con la información que ve en la imagen (como ya se vió antes, los portatiles llevan un número de serie).

![Captura desde 2026-12-02 09-20-27.png](CAPTURAS-SXE-TAREA13/Captura%20desde%202026-12-02%2009-20-27.png)

Aquí se ve el ajuste de inventario aplicado:

![Captura desde 2026-12-02 09-26-29.png](CAPTURAS-SXE-TAREA13/Captura%20desde%202026-12-02%2009-26-29.png)

y por último los dos almacenes creados:

![Captura desde 2026-12-02 09-27-01.png](CAPTURAS-SXE-TAREA13/Captura%20desde%202026-12-02%2009-27-01.png)

### EJERCICIO 2. COBROS Y PAGOS. capturas de la lista de facturas de cliente y de la de proveedor con las columnas Importe adeudado y Estado del pago, donde se vea cada factura con su número o referencia; de la F2026-0103 con el cobro parcial y el importe adeudado; y de la factura del alquiler con su pago

En el siguiente punto se procedió con el pago de las facturas. Para ello se accedió a "Facturación" -> "Clientes" -> "Facturas".

Se entró en una factura y se le dió a pagar. Para este primer ejemplo se usó "Ferretería o Castro", que se le cambió el importe ya que ingreso 150€. Al darle a pagar se abrirá la siguiente pantalla emergente:

![Captura desde 2026-12-02 09-38-20.png](CAPTURAS-SXE-TAREA13/Captura%20desde%202026-12-02%2009-38-20.png)

Donde se mostrarán diferentes datos, como el diario, la fecha de pago o el **importe**, como se ve es de 150€

Se le da a pagar y ya se ve como un pago parcial:

![Captura desde 2026-12-02 09-38-35.png](CAPTURAS-SXE-TAREA13/Captura%20desde%202026-12-02%2009-38-35.png)

En la siguiente imagen se comprueba el líquido a pagar de la factura de alquiler:

![Captura desde 2026-12-02 09-43-20.png](CAPTURAS-SXE-TAREA13/Captura%20desde%202026-12-02%2009-43-20.png)

Por último se muestran las facturas de clientes y proveedores pagadas (las que tiene que estarlo la parcial)

***Clientes**

![Captura desde 2026-12-02 09-44-38.png](CAPTURAS-SXE-TAREA13/Captura%20desde%202026-12-02%2009-44-38.png)

**Proveedores:**

![Captura desde 2026-12-02 09-44-54.png](CAPTURAS-SXE-TAREA13/Captura%20desde%202026-12-02%2009-44-54.png)

### EJERCICIO 3. COMPRA. capturas del pedido de compra antes y después de facturar, donde se vean las columnas Recibido y Facturado y los botones inteligentes de la parte superior; de la recepción validada con los tres números de serie; y de la factura del proveedor con su referencia y su estado del pago.

Para realizar este ejercicio se accedió a la siguiente ubicación "Compras" -> Pedidos" -> "Nuevo".

Se creó un nuevo presupuesto para que ParguelaPlus compre 3 unidades de un producto a Infodistribución Galicia. Para ello se completó este con la información que se ve en la siguiente imagen:

![Captura desde 2026-12-02 09-48-07.png](CAPTURAS-SXE-TAREA13/Captura%20desde%202026-12-02%2009-48-07.png)

Una vez hecho esto se le dió a confirmar. Salió una plantilla de email que se mandaría con el presupuesto. Se descartó ya que no es necesarió.

![Captura desde 2026-12-02 09-48-58.png](CAPTURAS-SXE-TAREA13/Captura%20desde%202026-12-02%2009-48-58.png)

El presupuesto ya pasó a ser un pedido de compra.

![Captura desde 2026-12-02 09-49-32.png](CAPTURAS-SXE-TAREA13/Captura%20desde%202026-12-02%2009-49-32.png)

Se ve como esta operación fue exitosa:

![Captura desde 2026-12-02 09-49-53.png](CAPTURAS-SXE-TAREA13/Captura%20desde%202026-12-02%2009-49-53.png)

Para continuar se entró de nuevo en el, y se le dió a recibir, abriendo así el albarán del pedido, el cual se rellenó con la información que se ve en la imagen, añadiendo el producto requirido 3 veces (es decir, 3 unidades de este). 

![Captura desde 2026-12-02 09-53-25.png](CAPTURAS-SXE-TAREA13/Captura%20desde%202026-12-02%2009-53-25.png)

Se le dió a validar y ya pasa a estado hecho.

![Captura desde 2026-12-02 09-53-50.png](CAPTURAS-SXE-TAREA13/Captura%20desde%202026-12-02%2009-53-50.png)

En este punto se accedió a la factura del proveedor, donde se le añadió la información que ve en la imagen

![Captura desde 2026-12-02 10-00-23.png](CAPTURAS-SXE-TAREA13/Captura%20desde%202026-12-02%2010-00-23.png)

Por último se pagó.

![Captura desde 2026-12-02 10-00-45.png](CAPTURAS-SXE-TAREA13/Captura%20desde%202026-12-02%2010-00-45.png)

**Pedido de compra después de facturar con las columnas correspondientes y botones inteligentes**

![Captura desde 2026-12-02 10-03-00.png](CAPTURAS-SXE-TAREA13/Captura%20desde%202026-12-02%2010-03-00.png)

### EJERCICIO 4. VENTA Y RASTREABILIDAD. capturas de la lista de pedidos de venta con las columnas Estado de la entrega y Estado de la factura; del pedido con sus dos entregas,del albarán WH/OUT/00001 hecho con el mensaje de la entrega parcial en el historial, de las facturas F2026-0107 y F2026-0108 y de la trazabilidad de HW001-0001 y HW001-0003. Añade una captura de Inventario → Informes → Stock filtrada por HW-001 y agrupada por número de serie, donde se vean los que quedan en el almacén.

para este ejercicio se accedió a la siguiente ubicación: "Ventas" -> "Pedidos" -> "Presupuestos" -> "Nuevo"

Se completó el presupuesto de distribución atlantica con la información que se ve en la imagen:

![Captura desde 2026-12-02 10-06-04.png](CAPTURAS-SXE-TAREA13/Captura%20desde%202026-12-02%2010-06-04.png)

Se realizó el mismo proceso que en el ejercicio anterior.

![Captura desde 2026-12-02 10-07-02.png](CAPTURAS-SXE-TAREA13/Captura%20desde%202026-12-02%2010-07-02.png)

Y las columnas entregado y facturado tienen el valor 0 ya que ya se confirmó el presupuesto.

![Captura desde 2026-12-02 10-07-23.png](CAPTURAS-SXE-TAREA13/Captura%20desde%202026-12-02%2010-07-23.png)

Ya se obtuvo el albarán.

![Captura desde 2026-12-02 10-09-24.png](CAPTURAS-SXE-TAREA13/Captura%20desde%202026-12-02%2010-09-24.png)

En operaciones detalladas ("numero de serie" -> "detalles") se dejaron los 2 productos correspondientes.

![Captura desde 2026-12-02 10-10-31.png](CAPTURAS-SXE-TAREA13/Captura%20desde%202026-12-02%2010-10-31.png)

La cantidad ya bajó.

![Captura desde 2026-12-02 10-10-51.png](CAPTURAS-SXE-TAREA13/Captura%20desde%202026-12-02%2010-10-51.png)

Se valida el albarán

![Captura desde 2026-12-02 10-11-35.png](CAPTURAS-SXE-TAREA13/Captura%20desde%202026-12-02%2010-11-35.png)

![Captura desde 2026-12-02 10-11-49.png](CAPTURAS-SXE-TAREA13/Captura%20desde%202026-12-02%2010-11-49.png)

Pasó a estado hecho

![Captura desde 2026-12-02 10-12-12.png](CAPTURAS-SXE-TAREA13/Captura%20desde%202026-12-02%2010-12-12.png)

Y a estado pedido de venta

![Captura desde 2026-12-02 10-13-58.png](CAPTURAS-SXE-TAREA13/Captura%20desde%202026-12-02%2010-13-58.png)

Se creó la factura igual que las anteriormente vistas.

![Captura desde 2026-12-02 10-14-40.png](CAPTURAS-SXE-TAREA13/Captura%20desde%202026-12-02%2010-14-40.png)

![Captura desde 2026-12-02 10-15-14.png](CAPTURAS-SXE-TAREA13/Captura%20desde%202026-12-02%2010-15-14.png)

![Captura desde 2026-12-02 10-15-57.png](CAPTURAS-SXE-TAREA13/Captura%20desde%202026-12-02%2010-15-57.png)

Y por último se pagó

![Captura desde 2026-12-02 10-16-42.png](CAPTURAS-SXE-TAREA13/Captura%20desde%202026-12-02%2010-16-42.png)

Se accedió a la entrega pendiente

![Captura desde 2026-12-02 10-18-45.png](CAPTURAS-SXE-TAREA13/Captura%20desde%202026-12-02%2010-18-45.png)

Se valida con su número de serie correspondiente y se vuelve a hacer el mismo proceso

![Captura desde 2026-12-02 10-19-11.png](CAPTURAS-SXE-TAREA13/Captura%20desde%202026-12-02%2010-19-11.png)

![Captura desde 2026-12-02 10-19-47.png](CAPTURAS-SXE-TAREA13/Captura%20desde%202026-12-02%2010-19-47.png)

![Captura desde 2026-12-02 10-20-12.png](CAPTURAS-SXE-TAREA13/Captura%20desde%202026-12-02%2010-20-12.png)

![Captura desde 2026-12-02 10-22-45.png](CAPTURAS-SXE-TAREA13/Captura%20desde%202026-12-02%2010-22-45.png)

![Captura desde 2026-12-02 10-23-04.png](CAPTURAS-SXE-TAREA13/Captura%20desde%202026-12-02%2010-23-04.png)

![Captura desde 2026-12-02 10-23-18.png](CAPTURAS-SXE-TAREA13/Captura%20desde%202026-12-02%2010-23-18.png)

![Captura desde 2026-12-02 10-23-25.png](CAPTURAS-SXE-TAREA13/Captura%20desde%202026-12-02%2010-23-25.png)

Se ve que el pedido ya esta competamente confirmado

![Captura desde 2026-12-02 10-24-22.png](CAPTURAS-SXE-TAREA13/Captura%20desde%202026-12-02%2010-24-22.png)

Para la última operación se accedio a "Inventario -> Productos -> Lotes" -> "HW001-003" -> "Trazabilidad"

![Captura desde 2026-12-02 10-26-37.png](CAPTURAS-SXE-TAREA13/Captura%20desde%202026-12-02%2010-26-37.png)

Y se mostrará el informe correspondiente.

![Captura desde 2026-12-02 10-27-09.png](CAPTURAS-SXE-TAREA13/Captura%20desde%202026-12-02%2010-27-09.png)

![Captura desde 2026-12-02 10-54-16.png](CAPTURAS-SXE-TAREA13/Captura%20desde%202026-12-02%2010-54-16.png)

**Filtro aplicado al producto**

![3.png](CAPTURAS-SXE-TAREA13/3.png)

### EJERCICIO 5. TRASLADOS. capturas de los dos traslados internos hechos (el de 5 unidades, con el mensaje de la entrega parcial en el historial, y el de 3) y del informe de existencias agrupado por ubicación

**pasos previos:**

![Captura desde 2026-12-02 11-04-20.png](CAPTURAS-SXE-TAREA13/Captura%20desde%202026-12-02%2011-04-20.png)

![Captura desde 2026-12-02 11-04-34.png](CAPTURAS-SXE-TAREA13/Captura%20desde%202026-12-02%2011-04-34.png)

![Captura desde 2026-12-02 11-07-51.png](CAPTURAS-SXE-TAREA13/Captura%20desde%202026-12-02%2011-07-51.png)

![Captura desde 2026-12-02 11-53-36.png](CAPTURAS-SXE-TAREA13/Captura%20desde%202026-12-02%2011-53-36.png)

**traslados internos hechos:**

![Captura desde 2026-12-02 11-53-51.png](CAPTURAS-SXE-TAREA13/Captura%20desde%202026-12-02%2011-53-51.png)

**pasos previos del siguiente punto:**

![Captura desde 2026-12-02 11-54-44.png](CAPTURAS-SXE-TAREA13/Captura%20desde%202026-12-02%2011-54-44.png)

![Captura desde 2026-12-02 11-55-21.png](CAPTURAS-SXE-TAREA13/Captura%20desde%202026-12-02%2011-55-21.png)

**Traslado de 3 unidades:**

![Captura desde 2026-12-02 11-55-49.png](CAPTURAS-SXE-TAREA13/Captura%20desde%202026-12-02%2011-55-49.png)

![Captura desde 2026-12-02 11-56-03.png](CAPTURAS-SXE-TAREA13/Captura%20desde%202026-12-02%2011-56-03.png)

**Informe de existencias:**

![Captura desde 2026-12-02 12-00-57.png](CAPTURAS-SXE-TAREA13/Captura%20desde%202026-12-02%2012-00-57.png)

### EJERCICIO 6. VARIANTES. capturas del atributo, de la pestaña de atributos del producto, de la lista de variantes y del presupuesto con las dos líneas y sus precios.

**Atributo:**

![Captura desde 2026-12-02 12-08-38.png](CAPTURAS-SXE-TAREA13/Captura%20desde%202026-12-02%2012-08-38.png)
 
**Creación del producto**

![Captura desde 2026-12-02 12-11-33.png](CAPTURAS-SXE-TAREA13/Captura%20desde%202026-12-02%2012-11-33.png)

![Captura desde 2026-12-02 12-11-48.png](CAPTURAS-SXE-TAREA13/Captura%20desde%202026-12-02%2012-11-48.png)

**Atributos del producto:**

![Captura desde 2026-12-02 12-15-38.png](CAPTURAS-SXE-TAREA13/Captura%20desde%202026-12-02%2012-15-38.png)

**Configuración de variantes**

![Captura desde 2026-12-02 12-16-25.png](CAPTURAS-SXE-TAREA13/Captura%20desde%202026-12-02%2012-16-25.png)

![Captura desde 2026-12-02 12-18-11.png](CAPTURAS-SXE-TAREA13/Captura%20desde%202026-12-02%2012-18-11.png)

![Captura desde 2026-12-02 12-18-33.png](CAPTURAS-SXE-TAREA13/Captura%20desde%202026-12-02%2012-18-33.png)

![Captura desde 2026-12-02 12-18-57.png](CAPTURAS-SXE-TAREA13/Captura%20desde%202026-12-02%2012-18-57.png)

![Captura desde 2026-12-02 12-19-58.png](CAPTURAS-SXE-TAREA13/Captura%20desde%202026-12-02%2012-19-58.png)

![Captura desde 2026-12-02 12-20-11.png](CAPTURAS-SXE-TAREA13/Captura%20desde%202026-12-02%2012-20-11.png)

**lista de variantes:**

![Captura desde 2026-12-02 12-20-52.png](CAPTURAS-SXE-TAREA13/Captura%20desde%202026-12-02%2012-20-52.png)

**Presupuestos con las dos líneas y sus precios:**

![Captura desde 2026-12-02 12-24-00.png](CAPTURAS-SXE-TAREA13/Captura%20desde%202026-12-02%2012-24-00.png)

### EJERCICIO 7. Copia final: nombre del fichero entregado y fecha en que se hizo

Repositorio en GitHub -> Tarea13-SXE

Nombre de la base de datos -> base de datos - Tarea13SXE - Adrián Sande Domínguez 

FECHA DE LOS 2: 02/12/2026

### EJERCICIO 8: Incidencias: tabla con fecha, síntoma, causa y solución de cada problema encontrado.

| Fecha | Síntoma                                                                                                      | Causa                                                                                                                                               | Solución                                                                                                               |
| :--- |:-------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------|
| 02/12/2026 | Las variantes 14 y 15 aparecían sin referencia interna y con coste 0€                                        | Odoo no rellenó automáticamente estos cambios en cada variante                                                                                      | Entré en Variantes de producto y añadí manualmente la referencia y el coste 14,50€ en cada una                         |
| 02/12/2026 | En el informe de existencias de HW-004 no salían separadas las ubicaciones                                   | Faltaba activar el agrupamiento correcto por ubicación en la barra de búsqueda, ya que hay otros tipos de ubicación y estaba poniendo el que no era | Pulsé en Agrupar por -> Ubicación para ver el stock dividido entre almacén central y tienda                             |
| 02/12/2026 | Al crear la factura de alquiler aparecía el importe total pero faltaba el número de referencia de la factura | Odoo no rellenó automáticamente el número de documento al crear el borrador.                                                                        | Introduje manualmente la referencia de la factura antes de confirmarla y registrar el pago.                            |

### DECLARACIÓN DE USO DE IA:

Durante toda esta práctica me he ido apoyando constantemente en ella para comprender correctamente el funcionamiento de cada apartado y aclarar mis dudas sobre a que partes de los módulos debía acceder. He utilizado el asistente "Gemini".

1 -> Correcciones ortográficas y de expresión.

2 -> Resolver los errores mostrados en la tabla de incidencias.

3 -> Lo utilicé (acorde a lo primero) para aclararme de a que ubicación debía acceder en los módulos (PROMPT): "Tengo que hacer esta operación ... he accedido a este módulo ... . Me encuentro en este apartado ... A qué opción tengo que clicar para hacer esta operación ..." (esto sobre todo lo hice porque algunos puntos de la guía propuesta no aparecen con los nombres tal cual en mi servicio de Odoo, por tanto me fue muy útil para no perder el tiempo buscando el nombre equivalente)

4 -> Comprobar que no me faltaba ningún apartado en los ejercicios

