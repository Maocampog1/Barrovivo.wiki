###  Internacionalización (Traducciones)

<img width="322" height="227" alt="image" src="https://github.com/user-attachments/assets/7202b15f-269c-4644-8259-ff10d6c6f918" />

Para esta entrega se implementó el sistema de **traducciones con soporte multilenguaje** en Django, siguiendo la estructura estándar de carpetas `locale/`.
Se configuraron dos idiomas: **español (`es`)** e **inglés (`en`)**, ubicados en:

Dentro de cada archivo `.po` se registraron los textos de la aplicación y sus respectivas traducciones.
El sistema fue probado y validado, comprobando que las vistas y mensajes principales cambian correctamente de idioma según la configuración de Django.

Sin embargo, **no todas las secciones quedaron completamente traducidas**, ya que el proceso fue **muy tedioso** y requería colocar manualmente la etiqueta `{% trans %}` en cada línea de texto HTML dentro de las plantillas.
Por esta razón, se estima que aproximadamente **el 70% de la aplicación** quedó traducida correctamente, priorizando las secciones más visibles para el usuario (menús, botones, títulos y mensajes principales).

