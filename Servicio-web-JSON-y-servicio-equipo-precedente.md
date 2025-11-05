# Documentación de Servicios – Módulo de Productos

## 1. Servicio Propio: Listado de Productos Disponibles

### Descripción:
Este servicio expone en formato JSON los productos activos registrados en la base de datos local del sistema. Solo se incluyen aquellos productos que están disponibles (cantidad mayor a cero).

### Endpoint:

```bash
GET /producto/api/productos-json/
````

### Ejemplo de respuesta:

```bash
{
  "productos": [
    {
      "id": 1,
      "nombre": "Cama ortopédica Memory Foam para perro",
      "descripcion": "Cama ortopédica con espuma viscoelástica de alta densidad...",
      "precio": "148982",
      "cantidad_disp": 18,
      "detalle_url": "http://127.0.0.1:8000/producto/1/"
    },
    {
      "id": 2,
      "nombre": "Juguete interactivo para gato",
      "descripcion": "Pelota con sensor de movimiento recargable por USB...",
      "precio": "49990",
      "cantidad_disp": 12,
      "detalle_url": "http://127.0.0.1:8000/producto/2/"
    }
  ]
}
````

## 2. Servicio Externo: Consumo de Productos Aliados

### Descripción

La aplicación consume un servicio externo provisto por otro equipo que devuelve productos en stock. Los datos obtenidos se muestran en una vista interna (/producto/productos-aliados/).

### Endpoint (proveído por otro equipo):

```bash
http://54.221.172.76/productos/api/productos-en-stock/
````

### Ejemplo de respuesta externa:

```bash
{
  "id": 1,
  "nombre": "Cama ortopédica Memory Foam para perro",
  "descripcion": "Cama ortopédica con espuma viscoelástica de alta densidad...",
  "clasificacion": "perros",
  "precio": 148982,
  "cantidadDisp": 18,
  "imagen": "http://54.221.172.76/media/perro1.png"
}

````
<img width="1280" height="690" alt="image" src="https://github.com/user-attachments/assets/2856ed76-fc34-43cd-add4-a60273cc2b2d" />
