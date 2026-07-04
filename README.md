# Arquitecturas web de tres capas y arquitecturas MVC con Struts, Spring y Java

🔗 **Documento relacionado:**
[Arquitecturas de tres capas y arquitecturas MVC con Struts, Spring y Java](https://stahe.github.io/ales-java-web3tier-mars-2005/)

---

## 📘 Introducción

Este repositorio contiene el contenido de dos artículos publicados en Developpez.com entre marzo y julio de 2005.
Abordan las arquitecturas web en Java desde un enfoque pedagógico y paso a paso:

1. **Spring IoC**
   Introducción a la **Inversión de control (IoC)**, también conocida como **Inyección de dependencias (DI)**, utilizando el marco Spring.

2. **Tres ejemplos de arquitecturas web de tres capas**
   Presentación de una aplicación web simplificada para la gestión de compras en línea, implementada según una arquitectura **MVC (Modelo–Vista–Controlador)** y desarrollada en tres variantes técnicas.

---

## 🏗️ Arquitecturas tratadas

La aplicación de ejemplo está estructurada según una arquitectura **de tres capas**:

* **Capa de presentación (View)**
* **Lógica de negocio (Business Logic)**
* **Capa de datos (Data Access)**

El modelo **MVC** se ha implementado de tres maneras diferentes:

### 1️⃣ Servlet + JSP

* Un **servlet controlador**
* **Páginas JSP** para las vistas
* Arquitectura MVC manual

### 2️⃣ Struts

* Implementación MVC basada en el marco **Struts**
* Centralización del control mediante `ActionServlet`
* Mapeo declarativo de acciones

### 3️⃣ Spring MVC

* Uso del marco **Spring MVC**
* Integración con el contenedor IoC de Spring
* Configuración enfocada en la inyección de dependencias

---

## 🎯 Objetivos de aprendizaje

* Comprender el principio de la **arquitectura de tres capas**
* Dominar el **modelo MVC en un entorno web de Java**
* Familiarizarse con la **inversión de control (IoC)** y la inyección de dependencias
* Comparar diferentes enfoques de implementación de MVC
* Comprender las ventajas de los marcos de trabajo frente a una implementación manual

---

## 🧩 Tecnologías utilizadas

* Java
* Servlets
* JSP
* Struts
* Spring Framework
* Spring MVC

---

## 📚 Público objetivo

Este material está dirigido a:

* Desarrolladores de Java que deseen comprender las arquitecturas web clásicas
* Cualquier persona que quiera comparar el MVC «manual» con el MVC mediante un marco de trabajo

---

## 🏷️ Contexto histórico

Estos artículos datan de 2005 y reflejan el estado actual del desarrollo web en Java en esa época.

