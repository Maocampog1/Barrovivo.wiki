### Inversión de dependencias (DIP)
<img width="700" height="300" alt="image" src="https://github.com/user-attachments/assets/6c35f2eb-f600-4136-9137-053f6902240c" />

Para esta entrega se implementó correctamente el principio de **Inversión de Dependencias (Dependency Inversion Principle, DIP)**, uno de los pilares del modelo **SOLID**.
El objetivo fue lograr que los módulos de alto nivel no dependan directamente de los detalles de implementación, sino de **abstracciones** que definan un contrato común.

#### 🔹 1. La interfaz (abstracción)

En el archivo **`usuario/services/reportes_interface.py`** se creó la clase abstracta **`ReporteVentasGenerator`**, que define el contrato para los generadores de reportes.
Esta interfaz contiene un único método abstracto:

```python
class ReporteVentasGenerator(ABC):
    @abstractmethod
    def render(self, pedidos: Iterable[Any]) -> bytes:
        ...
```

Esta clase **no implementa lógica concreta**, sino que establece **qué debe hacer** un generador de reportes (el método `render`), sin especificar **cómo** debe hacerlo.
De esta manera, la aplicación trabaja sobre una abstracción común y no sobre detalles específicos.

---

#### 🔹 2. Las dos clases concretas (implementaciones)

Se desarrollaron **dos implementaciones distintas** que cumplen con la misma interfaz `ReporteVentasGenerator`, proporcionando comportamientos diferentes:

* **`PdfReporteVentasGenerator`**

  * Ubicación: `usuario/services/reportes_pdf.py`
  * Genera reportes en formato **PDF** utilizando la librería **xhtml2pdf**.

* **`ExcelReporteVentasGenerator`**

  * Ubicación: `usuario/services/reportes_excel.py`
  * Genera reportes en formato **Excel (.xlsx)** usando la librería **openpyxl**.

Ambas clases implementan el método `render(pedidos)` y devuelven un archivo en **bytes**, cumpliendo el contrato definido por la interfaz.

---

#### 🔹 3. Aplicación del principio en las vistas

Las vistas de reportes (ubicadas en **`usuario/views_reportes.py`**) consumen la **abstracción** en lugar de depender de una implementación específica.
Esto permite elegir dinámicamente el tipo de reporte a generar (PDF o Excel) sin modificar la lógica principal de la vista.

**Ejemplo conceptual:**

```python
# Módulo de alto nivel (vista)
generator: ReporteVentasGenerator = PdfReporteVentasGenerator()  # o ExcelReporteVentasGenerator()
data = generator.render(pedidos)
```

De esta forma, el módulo de alto nivel (la vista) **depende de la interfaz `ReporteVentasGenerator`**, no de las clases concretas.
Las implementaciones (PDF o Excel) son **detalles de bajo nivel** que dependen de esa abstracción.

---

#### 🔹 4. ¿Por qué esto cumple con DIP?

El principio de Inversión de Dependencias se cumple porque:

* Las vistas (módulos de alto nivel) **no conocen las clases concretas**.
* Los generadores de reportes (módulos de bajo nivel) **implementan la interfaz común**.
* Las dependencias están invertidas: **los detalles dependen de la abstracción**, no al revés.

Gracias a este diseño, si se desea añadir un nuevo tipo de reporte (por ejemplo, CSV, JSON o Google Sheets), solo se necesita crear una nueva clase que implemente `ReporteVentasGenerator`, sin modificar las vistas existentes.

---

#### 🔹 5. Beneficios y principios SOLID aplicados

* **D — Dependency Inversion:** el código de alto nivel depende de una abstracción, no de implementaciones concretas.
* **O — Open/Closed:** el sistema está abierto a la extensión (nuevos formatos) pero cerrado a la modificación (no se alteran las vistas).
* **S — Single Responsibility:** cada clase concreta se encarga exclusivamente de generar su tipo de reporte.

---


> Se creó la interfaz `ReporteVentasGenerator` con el método `render(pedidos) -> bytes`, junto a dos clases concretas: `PdfReporteVentasGenerator` (para PDF con xhtml2pdf) y `ExcelReporteVentasGenerator` (para XLSX con openpyxl).
> Las vistas de Django consumen la abstracción y eligen la implementación en tiempo de ejecución, de modo que el módulo de alto nivel no depende de los detalles sino de una interfaz, cumpliendo con el principio de Inversión de Dependencias (DIP).


