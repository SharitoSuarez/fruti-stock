# FrutiStock – Proyecto Corte 3

Unidades Tecnológicas de Santander – Tecnología en Desarrollo de Sistemas Informáticos – Programación Web

* **Asignatura:** Programación Web
* **Grupo:** E191
* **Profesor:** Carlos Adolfo Beltrán Castro

## Integrantes

* Sharol Daniela Suárez Cristancho
* Sara Yulieth Ortiz Rico

## Temática

Sistema web de inventario de frutas con control de acceso por perfiles (administrador y usuario global).

## Objetivo general

Construir una aplicación web con HTML, Bootstrap y JavaScript que gestione usuarios y artículos consumiendo una API REST con Fetch.

## Objetivos específicos

* Implementar registro, login y cierre de sesión con dos perfiles.
* Construir una API REST propia con JSON Server (base de datos no relacional).
* Consumir una API REST pública (Picsum Photos) con Fetch y presentar su respuesta como un catálogo publicitario de las frutas que vende FrutiStock.
* Implementar el CRUD de artículos y de usuarios.
* Permitir el cambio de contraseña del usuario.

## Justificación

Los pequeños comerciantes suelen llevar el inventario en papel o en hojas sueltas. Una aplicación web sencilla permite consultar y actualizar existencias desde cualquier navegador, y el control por perfiles evita que usuarios sin permiso modifiquen información.

## Requerimientos funcionales

| Código | Descripción |
| :--- | :--- |
| **RF1** | Registro de usuarios (perfil `"usuario global"` por defecto). |
| **RF2** | Login con usuario y clave; sesión guardada en `localStorage`. |
| **RF3** | Menú: **Inicio**, **APIREST**, **Artículos**, **Configuración**, **Contraseña** y **Salir**. |
| **RF4** | **APIREST**: consumo de API pública (Picsum) con Fetch, mostrada como catálogo de frutas (manzanas, peras, naranjas, etc.), y visualización de la API propia. |
| **RF5** | **Artículos**: listar para todos; crear, editar y borrar solo administrador. |
| **RF6** | **Configuración**: CRUD de usuarios (solo administrador). |
| **RF7** | Cambio de contraseña verificando la clave actual. |
| **RF8** | **Salir**: cierra sesión y muestra mensaje de despedida. |
| **RF9** | Encabezado con logo, datos del usuario, fecha y hora actual. |

## Requerimientos no funcionales

* **RNF1:** Interfaz responsive con Bootstrap 5.
* **RNF2:** Persistencia en JSON Server (`db.json`).
* **RNF3:** Ejecutable en cualquier equipo con Node.js 18 o superior.
* **RNF4:** Código comentado y separado en archivos (HTML, CSS, JS).
* **RNF5:** Texto de usuarios escapado antes de mostrarse (prevención de XSS).
* **RNF6:** Limitación conocida: las claves se guardan en texto plano por ser un proyecto académico; en producción se usaría hash y autenticación en el servidor.

## Base de datos y DER

Base de datos no relacional con JSON Server (`backend/db.json`), con las colecciones `usuarios` y `articulos`. El diagrama y la descripción de campos están en `docs/DER.md`.


## Video Evidencia
[https://youtu.be/ZZzPvCmd9wg](https://youtu.be/dL3YCfNBHbM?si=67ecXPO0cf1eL9tC)


## Estructura

```text
fruti-stock/
├── backend/   db.json, package.json        (API REST con JSON Server)
├── docs/      DER.md                       (diagrama de la base de datos)
└── frontend/  index.html, app.html, css/style.css, js/api.js, js/login.js, js/app.js

