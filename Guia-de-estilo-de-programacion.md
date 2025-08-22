<h1>Guía de Estilo de Programación — BARROVIVO (Sencilla)</h1>

<p>Esta guía busca que todo el equipo programe de forma <strong>simple, consistente y en español</strong>.
Se basa en nuestro <strong>diagrama de clases</strong>, en <strong>Django</strong> y en <strong>Bootstrap</strong> para el diseño.</p>

<hr/>

<h2>1) Principios</h2>
<ul>
  <li><strong>Simple y claro</strong>: prioriza legibilidad sobre “trucos”.</li>
  <li><strong>Consistencia</strong>: sigue estas reglas en todo el repo.</li>
  <li><strong>Una sola responsabilidad</strong> por clase/método cuando sea posible.</li>
  <li><strong>Nada de funciones sueltas en controladores</strong>: siempre métodos dentro de clases.</li>
</ul>

<h2>2) Convenciones de nombres (en español)</h2>
<ul>
  <li><strong>Variables y funciones</strong>: <code>snake_case</code> → <code>nombre_persona</code>, <code>calcular_total()</code></li>
  <li><strong>Clases</strong>: <code>CamelCase</code> → <code>Producto</code>, <code>PedidoServicio</code></li>
  <li><strong>Constantes</strong>: <code>MAYUS_CON_GUION_BAJO</code> → <code>PI</code>, <code>MAX_PRODUCTOS</code></li>
  <li><strong>Textos y comentarios</strong> en <em>español</em>.</li>
</ul>

<h2>3) Estructura de proyecto (Django)</h2>
<ul>
  <li>Organiza por <strong>apps de dominio</strong> (ej.: <code>catalogo/</code>, <code>pedidos/</code>, <code>usuarios/</code>).</li>
  <li><strong>Modelos</strong> en <code>models.py</code>, <strong>controladores (vistas)</strong> en <code>views.py</code> (preferir <em>Class-Based Views</em>), <strong>urls</strong> en <code>urls.py</code>, <strong>templates</strong> en <code>templates/&lt;app&gt;/</code>.</li>
  <li>Si aparece lógica de negocio repetida, crear un módulo <code>services.py</code> o <code>domain/</code> para reutilizar.</li>
</ul>

<h2>4) Formato de código</h2>
<ul>
  <li>Indentación de <strong>4 espacios</strong>.</li>
  <li>Líneas preferiblemente ≤ <strong>100 caracteres</strong>.</li>
  <li>Una línea en blanco entre funciones; dos entre clases a nivel de módulo.</li>
  <li><strong>Imports</strong>: primero <em>stdlib</em>, luego terceros, luego locales; grupos separados por una línea. Evitar <code>from x import *</code>.</li>
</ul>

<pre><code># Bien
import datetime

from django.db import models
from django.urls import reverse

from .services import calcular_total_pedido
</code></pre>

<h2>5) Comentarios y docstrings</h2>
<ul>
  <li>Usa <strong>docstrings</strong> breves en clases y métodos públicos: qué hace, entradas/salidas.</li>
  <li>Comenta el <em>por qué</em> cuando no sea obvio (no repitas el código en palabras).</li>
</ul>

<h2>6) Modelos (Django)</h2>
<ul>
  <li>Orden de campos: <em>FKs</em> → principales → metadatos (created_at, updated_at).</li>
  <li>Usar <code>verbose_name</code> y <code>verbose_name_plural</code> en <code>Meta</code>.</li>
  <li>Definir <code>__str__</code> legible.</li>
  <li>En relaciones, usar <code>related_name</code> claro (ej.: <code>pedido.productos</code>).</li>
  <li>Validaciones básicas en <code>clean()</code> o <code>forms</code> según corresponda.</li>
</ul>

<h2>7) Controladores (Vistas)</h2>
<ul>
  <li><strong>Clases (CBV)</strong> sobre funciones. Sin funciones “sueltas”.</li>
  <li>Métodos cortos: si crecen, extraer a <code>services.py</code>.</li>
  <li>Validaciones de entrada en <code>forms</code> o <code>serializer</code> (si aplica).</li>
  <li>Respetar separación: controlador coordina; lógica pesada vive en servicios.</li>
</ul>

<h2>8) Templates y Bootstrap</h2>
<ul>
  <li>Herencia de <code>base.html</code> con bloques (<code>block content</code>, <code>block scripts</code>).</li>
  <li>Usar <strong>Bootstrap</strong> para maquetación (grid, cards, alerts, forms).</li>
  <li>Evitar lógica compleja en templates (si hace falta, usar filtros/templatetags).</li>
  <li>Clases de CSS descriptivas; no estilos inline salvo casos puntuales.</li>
</ul>

<h2>9) Rutas (URLs)</h2>
<ul>
  <li>Usar <code>app_name</code> en cada <code>urls.py</code>.</li>
  <li>Nombres de rutas en <code>snake_case</code> y descriptivos (ej.: <code>catalogo:detalle_producto</code>).</li>
</ul>

<h2>10) Mensajes, textos e i18n</h2>
<ul>
  <li>Textos centralizados en <code>resources/lang/*</code> (según el requerimiento del curso).</li>
  <li>Mensajes de error y validación en español, claros y útiles.</li>
</ul>

<h2>11) Errores y validaciones</h2>
<ul>
  <li>Manejar errores previsibles (producto sin stock, login requerido) con mensajes de usuario.</li>
  <li>Evitar “romper” la app: validar entradas y mostrar feedback.</li>
</ul>

<h2>12) Migraciones y base de datos</h2>
<ul>
  <li>Cada cambio de modelo ⇒ <strong>nueva migración</strong>.</li>
  <li>No editar migraciones ya aplicadas; crear nuevas.</li>
</ul>

<h2>13) Pruebas (mínimo)</h2>
<ul>
  <li>Archivos <code>test_*.py</code> por app.</li>
  <li>Pruebas de: modelos (métodos y <code>__str__</code>), vistas críticas (login, compra), y servicios clave.</li>
</ul>

<h2>14) Commits (en español)</h2>
<p>Formato: <code>tipo: descripción breve</code></p>
<ul>
  <li><code>feat</code>: nueva funcionalidad (ej.: <code>feat: agregar favoritos en catálogo</code>)</li>
  <li><code>fix</code>: corrección de error</li>
  <li><code>docs</code>: documentación</li>
  <li><code>style</code>: cambios de estilo (HTML/CSS) sin lógica</li>
  <li><code>refactor</code>: reestructuración sin cambiar comportamiento</li>
  <li><code>test</code>: pruebas</li>
  <li><code>chore</code>: mantenimiento (config, deps)</li>
  <li><code>update</code>: ajustes menores (textos, copys)</li>
  <li><code>perf</code>: rendimiento</li>
  <li><code>i18n</code>: traducciones</li>
</ul>

<h2>15) Ejemplos rápidos</h2>
<pre><code># Variable y función (snake_case)
precio_total = calcular_total(carrito)

# Clase (CamelCase)
class DetallePedido(models.Model):
    ...

# Constante (MAYUS_CON_GUION_BAJO)
MAX_PRODUCTOS_POR_PEDIDO = 50
</code></pre>

<hr/>

<p><em>Regla de oro:</em> si tienes duda, elige la opción más simple y consistente con esta guía.
El arquitecto puede pedir cambios o revertir commits que no la cumplan.</p>
