

# Guía de Estilo de Programación — BARROVIVO

Esta guía busca que todo el equipo programe de forma simple, consistente y en español. Se basa en nuestro diagrama de clases, en Django y en Bootstrap para el diseño.

---

## 1) Tecnologías

* Lenguaje: Python
* Framework web: Django
* Estilos y UI: Bootstrap

---

## 2) Estructura del proyecto

* Raíz del proyecto:

  * **multimedia/** → imágenes generales, logos, banners.
  * **tema.css** → hoja de estilos base global.
* Cada **app** (`usuario`, `producto`, `pedido`):

  * `models.py` → modelos correspondientes.
  * `views.py` → controladores (clases CBV).
  * `urls.py` → rutas propias.
  * `forms.py` → solo si se necesitan formularios.
  * `templates/` → HTML propios de la app.
  * `static/` → imágenes/CSS/JS propios de la app (nombres descriptivos).

---

## 3) Convenciones de nombres (en español)

* **Variables y funciones:** `snake_case` → `nombre_persona`, `calcular_total()`.
* **Clases:** `CamelCase` → `Producto`, `PedidoServicio`.
* **Constantes:** `MAYUS_CON_GUION_BAJO` → `PI`, `MAX_PRODUCTOS`.
* Usar los nombres definidos en el **diagrama de clases**.

---

## 4) Comentarios

* Comentar el código, pero no saturarlo.
* Explicar **el porqué**, no repetir lo obvio.
* Cada clase o función debe llevar autor y propósito:

```python
# Autor: Maria Alejandra Ocampo — Fecha: 2025-08-22
# Propósito: Calcula el total del carrito aplicando las reglas de negocio actuales.
def calcular_total(carrito):
    total = 0
    for item in carrito:
        total += item.precio * item.cantidad
    return total
```

---

## 5) Controladores (Vistas)

* Usar **Clases (CBV)** en lugar de funciones.
* Sin funciones sueltas: siempre dentro de las clases del diagrama.

---

## 6) Plantillas (Templates)

* **base.html** en la raíz de templates, con navbar y estructuras comunes.
* Heredar base.html en todas las páginas.

---

## 7) Rutas (URLs)

* Cada `urls.py` debe definir `app_name`.
* Seguir el patrón del diagrama de clases para organizar rutas.

---

## 8) Textos e internacionalización

* Textos centralizados en `resources/lang/*`.
* Se apreciará traducir si hay tiempo (según requerimiento del curso).

---

## 9) Migraciones y base de datos

* Cada cambio en modelos ⇒ nueva migración.
* No modificar migraciones aplicadas, solo crear nuevas.

---

## 10) Dependencias y estáticos

* Si se instalan nuevas librerías de Python ⇒ añadir a `requirements.txt`.
* Archivos estáticos (imágenes, CSS, JS):

  * En `/static/` de cada app, con nombres claros.
  * Archivos globales en la carpeta **multimedia/**.

---

## 11) Commits (en español)

Formato: `tipo: descripción breve`

* `feat:` nueva funcionalidad → `feat: agregar favoritos en catálogo`
* `fix:` corrección de error
* `style:` cambios de estilo, CSS, etc.
* `docs:` cambios en documentación

---

## 12) Principios

* Aplicar **DRY** (Don’t Repeat Yourself → no repetir código).
* Simplicidad sobre complejidad: lo más claro posible.

