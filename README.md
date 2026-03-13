# 🧾 Billing System – Full Stack Web Application

Sistema de facturación web desarrollado con arquitectura **Full Stack basada en API REST**, orientado a la gestión integral de **clientes, productos, facturación y analítica de ventas**.

El proyecto implementa un backend desacoplado utilizando **Python + Flask**, una base de datos **MySQL optimizada mediante Stored Procedures** y un **Frontend SPA en JavaScript con Bootstrap**, permitiendo una interfaz dinámica y una comunicación eficiente mediante **HTTP + JSON**.

Este repositorio forma parte de un proyecto académico, pero fue diseñado aplicando **principios de arquitectura de software utilizados en entornos profesionales**.

---

# 📌 Overview

El sistema permite a un usuario autenticado:

* Gestionar clientes
* Gestionar productos y stock
* Generar facturas
* Consultar historial de ventas
* Analizar datos comerciales mediante dashboards

La aplicación está construida bajo el paradigma **API First**, separando completamente:

* capa de presentación
* lógica de negocio
* acceso a datos

---

# 🧠 Arquitectura

Arquitectura **3-tier desacoplada**.

```
Frontend (SPA)
HTML + Bootstrap + JavaScript
        │
        │ HTTP / JSON
        ▼
REST API
Python + Flask
JWT Authentication
        │
        │ Stored Procedures
        ▼
Database
MySQL
```

### Características arquitectónicas

* Arquitectura RESTful
* Separación de responsabilidades
* API stateless
* Autenticación basada en tokens (JWT)
* Encapsulación de lógica en base de datos
* Comunicación mediante JSON

---

# ⚙️ Tech Stack

### Backend

* Python
* Flask
* Flask-CORS
* PyJWT
* MySQL
* Stored Procedures

### Frontend

* HTML5
* CSS3
* Bootstrap 5.3
* JavaScript (Vanilla JS)

### Librerías Javascript

* SweetAlert2
* Flatpickr
* Chart.js
* DataTables
* jsPDF

### Herramientas

* Git
* GitHub
* Thunder Client (API testing)

---

# 📂 Project Structure

```
backend/
│
├── main.py
├── requirements.txt
│
└── api
    ├── routes
    │    └── client.py
    │
    ├── models
    │    └── client.py
    │
    ├── db
    │    └── db.py
    │
    ├── utils.py
    └── PWGenerator.py


frontend/
│
├── index.html
├── dashboard.html
│
├── js/
│    └── CRUD_clientes.js
│
├── styles/
└── img/
```

La estructura sigue una organización modular basada en:

* **Routes → controladores de endpoints**
* **Models → estructuras de datos**
* **DB → conexión y acceso a datos**

---

# 🔐 Authentication

El sistema utiliza **JWT (JSON Web Tokens)** para proteger las rutas de la API.

Flujo:

1️⃣ Login del usuario
2️⃣ Generación de token JWT
3️⃣ Token enviado en headers de cada request

Ejemplo:

```
user-id: <id_usuario>
x-access-token: <token>
```

Esto permite mantener la API **stateless** y escalable.

---

# 🗄 Database Design

La base de datos se implementa en **MySQL** con procedimientos almacenados.

Motivos de esta decisión arquitectónica:

### Performance

Los stored procedures pueden ser compilados y cacheados por el motor de base de datos.

### Seguridad

Evita exponer consultas directas a la aplicación.

### Reutilización

La lógica de acceso a datos queda centralizada.

### Mantenibilidad

Permite modificar lógica SQL sin alterar el backend.

---

# 📡 REST API

La API implementa endpoints para los siguientes dominios:

### Authentication

```
POST /login
```

---

### Clients

```
GET    /usuario/<id>/cliente
POST   /usuario/<id>/cliente
GET    /usuario/<id>/cliente/<id_cliente>
POST   /usuario/<id>/cliente/<id_cliente>
DELETE /usuario/<id>/cliente/<id_cliente>
```

---

### Products

```
GET    /usuario/<id>/productos
GET    /usuario/<id>/producto/<codigo>
POST   /usuario/<id>/producto
PUT    /usuario/<id>/producto/<codigo>
DELETE /usuario/<id>/producto/<codigo>
```

---

### Billing

```
GET  /usuario/<id>/facturas
GET  /usuario/<id>/cliente/<id_cliente>/factura
POST /usuario/<id>/cliente/<id_cliente>/factura
```

---

### Analytics

```
/dashboard/controlStock
/dashboard/historialVentas
/dashboard/rankingVentasByCliente
/dashboard/rankingVentasByProducto
/dashboard/ventasTotales
```

---

# 📊 Business Analytics

El sistema incorpora un **Dashboard analítico** que permite visualizar:

* evolución de ventas
* ranking de clientes
* ranking de productos
* movimientos de stock
* ventas mensuales

La visualización se realiza mediante **Chart.js**, transformando datos operativos en **información útil para la toma de decisiones**.

---

# 🖥 User Interface

La aplicación utiliza **Bootstrap 5** para garantizar:

* diseño responsive
* consistencia visual
* rapidez de desarrollo

Pantallas principales:

* Login
* Dashboard
* Gestión de clientes
* Gestión de productos
* Facturación
* Estadísticas

---

# 🧪 Testing

Las rutas de la API fueron testeadas utilizando **Thunder Client**, verificando:

* autenticación
* respuestas HTTP
* validación de datos
* manejo de errores

---

# 💡 Key Learnings

Durante el desarrollo se trabajó sobre:

* diseño de APIs REST
* modelado de bases de datos relacionales
* autenticación basada en tokens
* arquitectura cliente-servidor
* desarrollo de dashboards interactivos
* separación de capas en aplicaciones web

Este proyecto representó una experiencia completa de **desarrollo Full Stack**.

---

# 🔮 Future Improvements

Posibles mejoras para futuras versiones:

* facturación electrónica
* integración con medios de pago
* generación de notas de crédito
* alertas de stock mínimo
* exportación avanzada de reportes
* integración con APIs externas
* normalización geográfica de direcciones

---

# 👨‍💻 Development Team

* Cristian Lich
* Martín Montaña
* Gerónimo Sanchez
* Eduardo Weinzettel

---

# 👤 Author

**Martín Montaña**

Analista de Sistemas
Full Stack Developer

Intereses:

* Backend Engineering
* Software Architecture
* REST API Design
* Databases
* Web Systems

---

# ⭐ Support

Si el proyecto te resultó interesante, podés darle una ⭐ al repositorio.
