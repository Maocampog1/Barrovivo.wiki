<h1>Guía de Estilo de Programación — BARROVIVO</h1>

<p>
Esta guía busca que todo el equipo programe de forma <strong>simple, consistente y en español</strong>.
Se basa en nuestro <strong>diagrama de clases</strong>, en <strong>Django</strong> y en <strong>Bootstrap</strong> para el diseño.
</p>

<hr/>

<h2>1) Tecnologías</h2>
<ul>
  <li>Lenguaje: <strong>Python</strong></li>
  <li>Framework web: <strong>Django</strong></li>
  <li>Estilos y UI: <strong>Bootstrap</strong></li>
</ul>

<h2>2) Estructura de aplicaciones</h2>
<p>La aplicación estará dividida en <strong>3 apps</strong>:</p>
<ul>
  <li><strong>usuario</strong></li>
  <li><strong>producto</strong></li>
  <li><strong>pedido</strong></li>
</ul>
<p>En estas apps se deberán programar las <strong>clases correspondientes</strong> a cada dominio.</p>

<h2>3) Convenciones de nombres (en español)</h2>
<ul>
  <li><strong>Variables y funciones</strong>: <code>snake_case</code> → <code>nombre_persona</code>, <code>calcular_total()</code></li>
  <li><strong>Clases</strong>: <code>CamelCase</code> → <code>Producto</code>, <code>PedidoServicio</code></li>
  <li><strong>Constantes</strong>: <code>MAYUS_CON_GUION_BAJO</code> → <code>PI</code>, <code>MAX_PRODUCTOS</code></li>
</ul>
<p>
Llamar las clases y funciones <strong>exactamente</strong> como están en el <strong>diagrama de clases</strong>.
</p>

<h2>4) Comentarios</h2>
<ul>
  <li>Comentar el código, pero <strong>no saturarlo</strong>.</li>
  <li>Los comentarios no pueden ser <strong>extensos</strong> ni de <strong>una sola palabra</strong>.</li>
  <li><strong>Comenta el por qué</strong> cuando no sea obvio (no repitas el código en palabras).</li>
  <li>Cuando se haga una <strong>clase</strong> o una <strong>función</strong>, comentarla muy bien y decir <strong>quién la hizo</strong>.</li>
</ul>

<pre><code># Autor: Maria Alejandra Ocampo — Fecha: 2025-08-22
# Propósito: Calcula el total del carrito aplicando las reglas de negocio actuales.
def calcular_total(carrito):
    total = 0
    for item in carrito:
        total += item.precio * item.cantidad
    return total
</code></pre>

<h2>5) Controladores (Vistas)</h2>
<ul>
  <li>Usar <strong>Clases (CBV)</strong> sobre funciones.</li>
  <li><strong>Sin funciones sueltas</strong>: las funciones deben ir dentro de las clases que tenemos.</li>
  <li>Las clases de los controladores deben ser las del <strong>diagrama de clases</strong>, y las funciones dentro de esas clases.</li>
</ul>

<h2>6) Plantillas</h2>
<ul>
  <li>Se tendrá un archivo <strong>base.html</strong> para reutilizar elementos (navbar, etc.) en otras páginas.</li>
</ul>

<h2>7) Rutas (URLs)</h2>
<ul>
  <li>Usar <strong>app_name</strong> en cada <code>urls.py</code>.</li>
</ul>

<h2>8) Textos</h2>
<ul>
  <li>Textos centralizados en <code>resources/lang/*</code> (según el requerimiento del curso).</li>
</ul>

<h2>9) Migraciones y base de datos</h2>
<ul>
  <li>Cada cambio de modelo ⇒ <strong>nueva migración</strong>.</li>
  <li><strong>No editar migraciones ya aplicadas</strong>; crear nuevas.</li>
</ul>

<h2>10) Commits (en español)</h2>
<p>Formato: <code>tipo: descripción breve</code></p>
<ul>
  <li><code>feat</code>: nueva funcionalidad (ej.: <code>feat: agregar favoritos en catálogo</code>)</li>
</ul>

<h2>11) Principios</h2>
<ul>
  <li>Aplicar principio <strong>DRY</strong> (no repetir código).</li>
</ul>
