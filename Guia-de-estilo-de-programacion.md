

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
  

---

## 3) Convenciones de nombres (en español)

* **Variables y funciones:** `snake_case` → `nombre_persona`, `calcular_total()`.
* **Clases:** `CamelCase` → `Producto`, `PedidoServicio`.
* **Constantes:** `MAYUS_CON_GUION_BAJO` → `PI`, `MAX_PRODUCTOS`.
* Usar los nombres definidos en el **diagrama de clases**.

---

## 4) Comentarios

* Comentar el código, pero **no saturarlo**.
* Explicar **el porqué** cuando no sea obvio (no repetir lo que ya dice el código).
* **Siempre** documentar **clases** y **funciones públicas** (autor y propósito).
* También se pueden comentar **bloques importantes** de lógica (reglas de negocio, cálculos no triviales, validaciones clave).
* Evitar comentarios de una sola palabra o párrafos larguísimos.

#### Ejemplo recomendado

```python
# Autor: Maria Alejandra Ocampo 
class CarritoServicio:
    """Servicio de dominio para operaciones del carrito."""

    def calcular_total(self, carrito):
        """Calcula el total del carrito con las reglas de negocio actuales."""
        total = 0

        # multiplicamos precio * cantidad por cada ítem
        # porque el precio puede variar según promociones aplicadas previamente.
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

## 12) Identidad Visual (UI)

### Fuente

**Montserrat** (Google Fonts). Ya está enlazada en `base.html`.

```html
<link href="https://fonts.googleapis.com/css2?family=Montserrat:wght@400;500;600;700&display=swap" rel="stylesheet">
```

### Íconos

**Bootstrap Icons** vía CDN (ya en `base.html`).

```html
<link href="https://cdn.jsdelivr.net/npm/bootstrap-icons@1.11.3/font/bootstrap-icons.min.css" rel="stylesheet">
```

### Paleta de colores (definida en `static/tema.css`)

* **Primario (marca):** `#EF6E3A`

  * Botones principales, enlaces activos, foco.
* **Crema de fondo (mini-cards y login):** `#FEF8EC`
* **Hover gris suave:** `#D9D9D9`

**Uso:**

* Botón principal `.btn-bv` y `.btn-primary` mapeados a `#EF6E3A` (hover y active más oscuros).
* Inputs y focus: borde/sombra en tono primario.
* Mensajes (alerts): gradientes suaves (ver `tema.css`).

### Componentes clave

* **Navbar** con fondo `#FEF8EC` y logo en `multimedia/logo.png`.
* **Cards de producto** con mini-card inferior en `#FEF8EC`.
* **Botón “Añadir al carrito”**: `.btn-bv` (naranja marca).
* **Favoritos (corazón)**: Bootstrap Icons con estados normal/activo.

### Tonos y tamaño de texto (sugerido)

* **Títulos:** Montserrat `600–700`
* **Texto base:** Montserrat `400–500`
* **Espaciado:** bordes redondeados `12px` y sombras suaves (ya en `tema.css`).


---

## 13) Principios

* Aplicar **DRY** (Don’t Repeat Yourself → no repetir código).
* Simplicidad sobre complejidad: lo más claro posible.

