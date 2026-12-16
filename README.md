# Weather App — Aplicación de Escritorio en Java

Aplicación de escritorio desarrollada en **Java** y **Swing** para el monitoreo del clima en tiempo real y la gestión de un historial de registros meteorológicos. El proyecto aplica separación en capas mediante el patrón **MVC (Modelo-Vista-Controlador)** y comunicación basada en eventos con el patrón **Observer**[cite: 4, 7, 8, 9].

> Proyecto desarrollado en el marco de la cátedra **Introducción a la Programación Orientada a Objetos (UNNOBA — 2026)**[cite: 4].

---

## Tecnologías y Patrones Aplicados

* **Lenguaje:** Java
* **Interfaz Gráfica y Eventos:** Java Swing y manejo de eventos (*Event-Handling* para acciones de botones y selección por doble clic)
* **Arquitectura MVC:** Separación estricta entre la capa de modelo/negocios (gestión de registros meteorológicos e interacción con el servicio) y la capa de presentación (ventanas y componentes Swing)
* **Patrón Observer:** Suscripción reactiva (`Observable` / `Observer`) al servicio proveedor de datos (`WeatherService` / `Channel`) para recibir actualizaciones periódicas de temperatura y condiciones climáticas[cite: 4, 7, 8, 9]

---

## Funcionalidades Principales

* **Monitor en Tiempo Real:** Visualización en el panel superior de la ciudad, temperatura actual, estado climático e ícono representativo.
* **Historial Dinámico:** Listado cronológico de las mediciones recibidas desde el servicio meteorológico.
* **Ordenamiento y Limpieza:**
  * **Temperature:** Ordena el historial según la temperatura registrada.
  * **Date:** Ordena el historial por fecha y hora de medición.
  * **Clean:** Limpia los registros almacenados en el historial.
* **Vista de Detalle:** Al hacer doble clic sobre cualquier registro del historial, se despliega una ventana secundaria con los datos meteorológicos completos de esa medición[cite: 7, 8].

---

## Ejecución Local

1. **Clonar el repositorio:**
   ```bash
   git clone https://github.com/cabenicioj/Weather-App.git
   cd Weather-App
   ```
2. **Abrir y ejecutar:**
   Importar el proyecto en **IntelliJ IDEA** (o Eclipse / NetBeans), verificar que las librerías/clases del servicio meteorológico estén incluidas en el *classpath* y ejecutar la clase principal (`main`).
