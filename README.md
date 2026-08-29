# Control_Stock

## 📦 Sistema de Control de Stock (Refactorización & Reingeniería)

> Proyecto de reingeniería sobre un sistema de gestión de stock, proveedores y ventas. El objetivo principal fue migrar de una arquitectura acoplada a un modelo mantenible utilizando **MVC + DAO**.

---

## 📌 Tabla de Contenidos
- [Definición del Proyecto](#-definición-del-proyecto)
- [Tecnologías Utilizadas](#-tecnologías-utilizadas)
- [Estructura del Proyecto: Antes vs. Ahora](#-estructura-del-proyecto-antes-vs-ahora)
- [Refactorización de Código (Ejemplo Práctico)](#-refactorización-de-código-ejemplo-práctico)
- [Diseño de la Base de Datos](#-diseño-de-la-base-de-datos)
- [Instalación y Configuración](#-instalación-y-configuración)

---

## 📖 Definición del Proyecto
Aplicación de escritorio diseñada para la gestión integral de productos, control de stock por categorías, registro de compras a proveedores con métodos de pago e historial de ventas.

El foco de esta versión radica en la **reestructuración del código legado** para separar la interfaz gráfica de la lógica de negocio y las consultas SQL, logrando un sistema fácil de mantener y escalar.

---

## 🛠️ Tecnologías Utilizadas
* **Lenguaje:** Java 21
* **Interfaz Gráfica:** Java Swing (Diseño visual en NetBeans)
* **Base de Datos:** MySQL
* **Persistencia:** JDBC (Java Database Connectivity)
* **Patrones de Diseño:** MVC (Modelo-Vista-Controlador) y DAO (Data Access Object)
* **Herramientas de Desarrollo:** Intellij IDEA / NetBeans, Git, GitHub

---

## Estructura del Proyecto: Antes vs. Ahora

### 🔴 Estructura Anterior (Sistema Legado)
En la versión inicial, la lógica del sistema estaba concentrada en pocos paquetes donde se mezclaban clases de entidad, utilidades y consultas SQL.

![Estructura Anterior](https://github.com/avapillo/Control_Stock/blob/3ae99303435cd378d0d4b2de486fbd31c4c77560/estructura_anterior.png)

* **Problemas identificados:**
  * **Acoplamiento:** La interfaz gráfica (`Vista`) manejaba directamente los eventos, validaciones y llamadas a la base de datos.
  * **Mezcla de Responsabilidades:** Clases dentro de un paquete `Logica` genérico combinaban la conexión, controladores y modelos.

---

### Estructura Actual (Refactorizada)
Se aplicó una arquitectura por capas donde cada paquete tiene una responsabilidad única y delimitada:

![Estructura Actual](./docs/estructura_actual.png)

```text
Source Packages/
 ├── com.caprichosa.model/        # Entidades (POJOs: Proveedor, Producto, Venta, etc.)
 ├── com.caprichosa.dao/          # Consultas SQL y gestión JDBC (Data Access Object)
 ├── com.caprichosa.controller/   # Validación de datos y reglas de negocio
 ├── com.caprichosa.view/         # Vistas / Ventanas Swing (JFrame, JPanel)
 └── com.caprichosa.util/         # Clases auxiliares y validaciones
