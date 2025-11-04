###  Pruebas unitarias simples

Para esta entrega se implementaron **dos pruebas unitarias básicas** utilizando el **framework de testing integrado en Django**, sin necesidad de instalar librerías adicionales.
El propósito de estas pruebas fue **verificar el correcto funcionamiento de métodos clave** dentro de los modelos del sistema, garantizando la fiabilidad de operaciones esenciales como la gestión del stock y el cálculo de totales en el carrito de compras.

---

####  **1. Prueba del modelo `Producto` — Método `restar_cantidad()`**

Esta prueba se diseñó para comprobar que el método `restar_cantidad()` de la clase `Producto` **descuenta correctamente la cantidad disponible (stock)** de un producto.

**Explicación del proceso:**

1. Se crea un objeto `Producto` con una cantidad inicial de 5 unidades.
2. Se ejecuta el método `restar_cantidad(2)`, que debería reducir el stock en dos unidades.
3. Finalmente, la prueba verifica que la nueva cantidad disponible sea exactamente 3.

Esta prueba asegura que el sistema maneje correctamente las operaciones de reducción de inventario, evitando inconsistencias al momento de realizar ventas o actualizaciones de stock.

---

#### **2. Prueba del modelo `Carrito` — Métodos `obtener_total()` y `obtener_cantidad_total()`**

La segunda prueba evalúa el correcto funcionamiento de los métodos `obtener_total()` y `obtener_cantidad_total()` del modelo `Carrito`.

**Explicación del proceso:**

1. Se crea un usuario, un producto y un carrito asociado a ese usuario.
2. Se agrega un ítem al carrito con **2 unidades** de ese producto.
3. La prueba verifica dos aspectos:

   * Que `obtener_cantidad_total()` devuelva **2** (la cantidad de productos en el carrito).
   * Que `obtener_total()` calcule correctamente el **precio total**, multiplicando el precio del producto por la cantidad agregada.

Esta prueba garantiza que el carrito realice correctamente las operaciones de suma y conteo, funciones fundamentales para mostrar precios y cantidades correctas en las vistas de compra.

---

####  **Ejecución de las pruebas**

Ambas pruebas se encuentran en los archivos:

* `producto/tests.py`
* `pedido/tests.py`

Y se ejecutan con el comando:

```bash
python manage.py test
```

Durante la ejecución, Django crea una base de datos temporal, ejecuta ambas pruebas y muestra el resultado.
En este caso, se obtuvieron **resultados exitosos**, confirmando que las funciones probadas operan correctamente dentro del sistema:

<img width="928" height="220" alt="image" src="https://github.com/user-attachments/assets/1fcf02dd-e86f-4ea1-8878-739b27a62bb7" />

**Conclusión:**
Estas dos pruebas unitarias, aunque sencillas, **verifican la lógica central del sistema** y aseguran la estabilidad de funciones esenciales.
Su correcta ejecución demuestra que el sistema cumple con los requerimientos básicos de calidad y confiabilidad definidos para esta entrega.
