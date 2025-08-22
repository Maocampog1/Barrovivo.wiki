# Reglas de programación – Proyecto Django

Esta página define las reglas obligatorias para contribuir al proyecto. Si un cambio no cumple estas reglas, debe corregirse antes de fusionarse.

## 1) Reglas generales

* El código sigue **PEP8**: nombres en **snake\_case** para funciones/variables y **CamelCase** para clases.
* Implementar correctamente el diagrama de clases diseñado.
* No será obligatorio usar **.env** por el momento.
* Es importante que cuando se agregue una librería/dependencia se coloque en los **requirements**.
* Mantener la base de datos en el **.gitignore**.
* Trabajar en **ramas**: cada uno trabajará en su rama y cuando termine bien, mandará el *pull request*; se revisará y se fusionará con `main`.

## 3) Estructura del proyecto (resumen)

* **`static/`** → Recursos estáticos globales (logos, banners, íconos, CSS/JS comunes).
* **`multimedia/`** → Archivos dinámicos/subidos por usuarios (fotos de perfil, imágenes de productos, PDFs).
* En cada app: `models.py`, `views.py` (CBV), `urls.py`, `forms.py` (si aplica), `templates/`, `static/` propio de la app.

## Modelos (`models.py`)

* Definir campos con `verbose_name` y `help_text` claros cuando aplique.

## 5) Vistas / Controladores (`views.py`)

* Preferir **Class-Based Views (CBV)**.
* Toda ruta debe estar asociada a una **View** (no usar vistas genéricas sin control cuando se requiera lógica).
* Manejo de permisos para configuración de **login de admin** y **login de cualquier persona**.

## 6) Templates (`templates/`)

* Todos los templates deben ser **HTML** y extender `base.html`, salvo páginas muy específicas.

## 8) Rutas (`urls.py`)

* Cada app expone `app_name` y `urlpatterns` propios; se incluyen desde `config/urls.py` con `include()`.

## 9) Formularios (`forms.py`)

* Validaciones en `clean()` y `clean_<campo>()`.
* Usar `ModelForm` cuando corresponda.
* Etiquetas y mensajes de error claros; evitar lógica de negocio en formularios.
