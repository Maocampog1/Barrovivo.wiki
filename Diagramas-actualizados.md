## Diagrama de arquitectura

<img width="1275" height="399" alt="image" src="https://github.com/user-attachments/assets/ba5b27cd-a193-493c-82fb-bad48376b1a7" />


El diagrama muestra la arquitectura en tres capas de BarroVivo: el usuario accede desde un navegador web, donde se renderiza el frontend construido con HTML, CSS y Bootstrap para la interfaz visual; esas peticiones viajan al backend, implementado en Python con Django, que contiene la lógica de negocio (autenticación, manejo de productos, carrito, pedidos, facturas) y se comunica con la base de datos (en este caso SQLite) para guardar y consultar la información, devolviendo la respuesta al navegador para que el usuario interactúe de forma fluida. Además, se incorporó la comunicación que se tiene con la api externa (groq) y la api del grupo anterior en el diagrama.

## Diagrama de clases 
<img width="1116" height="1120" alt="image" src="https://github.com/user-attachments/assets/f3c3747c-d38a-47a9-be19-7dc71bd4b382" />
