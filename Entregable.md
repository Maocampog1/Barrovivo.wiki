<h1>Entregable</h1>

<h2>1. Logo del equipo</h2>
<img width="318" height="143" alt="Captura de pantalla 2025-08-17 180736" src="https://github.com/user-attachments/assets/0d8e73a3-2d01-4151-ab76-7624f3b5e571" />


### Identidad 
El logo de **Barro Vivo** fue diseñado con un **jarrón decorado con una pintura tradicional del Carmen de Viboral**, un símbolo que representa directamente la tradición ceramista del municipio. El nombre **“Barro Vivo”** tiene un doble sentido: por un lado, hace referencia a “Viboral”, y por otro, transmite la idea de que el barro cobra vida gracias a las manos artesanas que lo moldean.


<h2>2. Modelo Verbal Definitivo</h2>
<p>Barro Vivo es un proyecto académico que simula la creación de un comercio virtual para la venta de cerámica artesanal elaborada en el municipio de El Carmen de Viboral, Antioquia. La idea surge porque actualmente solo las dos marcas más reconocidas Renacer y Viborál Cerámica cuentan con páginas web, mientras que otros talleres y locales más pequeños no tienen presencia digital.

El propósito de este software es servir como una propuesta a la medida para un negocio local ficticio, llamado “Barro Vivo”, con el fin de mostrar cómo sería una plataforma de comercio electrónico adaptada a las necesidades de estos artesanos. La aplicación web permitirá que los usuarios puedan  explorar, seleccionar y simular la compra de piezas como platos, pocillos y juegos de vajilla, elaborados en el municipio.

El alcance del proyecto contempla el desarrollo de una aplicación que muestre los productos y gestione el proceso de compra en línea de manera simulada. Los actores principales son:

* **Usuario**: navega en el catálogo y realiza pedidos simulados.
* **Administrador**: gestiona el catálogo, los pedidos y la administración general del sistema.

El beneficio de esta propuesta radica en que **visibiliza el patrimonio artesanal del Carmen de Viboral** y plantea una solución tecnológica que podría ser implementada por negocios locales que aún no tienen acceso a un canal digital. Así, aunque Barro Vivo no es una empresa real, este proyecto académico contribuye a imaginar cómo la tradición ceramista de la región puede preservarse y difundirse a través del comercio electrónico.</p>

<h2>3. Diagrama de Clases</h2>
<p>Aquí se debe insertar el diagrama de clases con su respectiva explicación.</p>
<img width="1004" height="1054" alt="UML Class Diagram Example_ Sales Order System (6)" src="https://github.com/user-attachments/assets/aa147fd6-843f-43ac-b78d-f843b96b938b" />


<h2>4. Diagrama de Arquitectura</h2>


![AWS Cloud Architecture](https://github.com/user-attachments/assets/5ecfb0c7-daf0-420e-8a84-4e192b38556e)

El diagrama muestra la arquitectura en tres capas de BarroVivo: el usuario accede desde un navegador web, donde se renderiza el frontend construido con HTML, CSS y Bootstrap para la interfaz visual; esas peticiones viajan al backend, implementado en Python con Django, que contiene la lógica de negocio (autenticación, manejo de productos, carrito, pedidos, facturas) y se comunica con la base de datos (en este caso SQLite) para guardar y consultar la información, devolviendo la respuesta al navegador para que el usuario interactúe de forma fluida.
