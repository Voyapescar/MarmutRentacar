# Marmut Rent a Car

<div align="center">

![React](https://img.shields.io/badge/React-19.2.0-61DAFB?style=flat-square&logo=react&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-7.2.4-646CFF?style=flat-square&logo=vite&logoColor=white)
![TailwindCSS](https://img.shields.io/badge/Tailwind-3.4.17-38B2AC?style=flat-square&logo=tailwind-css&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-2.91.0-3ECF8E?style=flat-square&logo=supabase&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-Deploy-000000?style=flat-square&logo=vercel&logoColor=white)

### https://www.marmut.cl

</div>

---

<div align="center">

[Español](#español) | [English](#english)

</div>

---

# Español

## Vista previa

<div align="center">

### Sección de Flota / Fleet Section

<img src="https://github.com/user-attachments/assets/f2091cb3-5358-4959-974b-985f0063cc28" width="1000"/>

### Motor de Reservas / Booking Engine

<img src="https://github.com/user-attachments/assets/b66b7b45-0823-478a-a1ef-2a0cd3ed9c8b" width="500"/>

</div>

---

## Descripción

**Marmut Rent a Car** es una plataforma full-stack diseñada para la gestión de flota y reservas de vehículos.

El sistema permite digitalizar completamente el proceso de arriendo, desde la visualización de vehículos hasta la gestión de reservas y comunicación automática con los clientes.

Uno de los aspectos principales del sistema es su gestión dinámica de contenidos, que permite actualizar vehículos, imágenes y textos desde un panel administrativo privado sin modificar el código.

### Nota de desarrollo

Este repositorio corresponde a la versión consolidada y optimizada del proyecto.

Se realizó una refactorización completa de la arquitectura para implementar:

* Manejo eficiente de estado global
* Eliminación de deuda técnica
* Sistema avanzado de seguridad basado en fingerprinting de dispositivo

El historial de commits fue limpiado para mantener una base estable lista para producción.

---

## Funcionalidades

### Panel Administrativo (/admin)

El sistema incluye una interfaz privada para la gestión completa de la plataforma.

**Gestión de flota**

* CRUD completo de vehículos
* Gestión de imágenes mediante Vercel Blob Storage
* Actualización dinámica sin necesidad de redeploy

**Gestión de contenidos**

Editor que permite modificar en tiempo real:

* Hero
* Estadísticas
* Flota
* Footer

**Seguridad**

* Rutas protegidas mediante HOC `ProtectedRoute`
* Autenticación centralizada mediante contraseña

---

### Sistema de reservas

El sistema incluye un motor de reservas con cálculo dinámico de precios y validaciones.

**Cálculo automático**

* Días de arriendo
* Subtotal
* IVA (19%)
* Total final en CLP

**Validaciones**

* Solo fechas futuras
* Validación lógica entre retiro y devolución
* Validación estricta de formularios

**Notificaciones por email**

Integración con EmailJS para:

* Confirmación automática al cliente
* Notificación inmediata al administrador

---

### Seguridad y rendimiento

**Seguridad**

* Rate limiting para prevenir spam
* Fingerprinting para identificación técnica de dispositivos

**Optimización**

* CDN para imágenes
* Animaciones optimizadas con Framer Motion

---

## Arquitectura y stack tecnológico

El sistema utiliza el Provider Pattern de React para centralizar la lógica de negocio y mantener un flujo consistente de datos entre Supabase y la interfaz.

### Frontend

* React 19
* Vite

### Estilos

* Tailwind CSS

### Backend

* Supabase (PostgreSQL)
* Row Level Security (RLS)

### Storage

* Vercel Blob Storage

### Email transaccional

* EmailJS

---

## Instalación

### Clonar repositorio

```bash
git clone https://github.com/Voyapescar/marmut-rent.git
cd marmut-rent
npm install
```

### Variables de entorno

Crear un archivo `.env`

```env
VITE_SUPABASE_URL=tu_url
VITE_SUPABASE_ANON_KEY=tu_clave
VITE_EMAILJS_SERVICE_ID=tu_service
VITE_ADMIN_PASSWORD=tu_password
VITE_BLOB_READ_WRITE_TOKEN=tu_token
```

### Ejecutar en desarrollo

```bash
npm run dev
```

---

# English

## Overview

**Marmut Rent a Car** is a full-stack platform designed for vehicle fleet management and rental reservations.

The system digitizes the entire rental workflow, from vehicle presentation to booking management and automated communication with customers.

A key aspect of the platform is its dynamic content management, allowing administrators to update vehicles, images and website content through a private admin panel without modifying the codebase.

### Development note

This repository represents the consolidated and optimized version of the project.

A complete architectural refactor was performed to implement:

* Efficient global state management
* Technical debt removal
* Advanced device fingerprinting security system

The commit history was cleaned to provide a stable production-ready codebase.

---

## Features

### Administrative panel (/admin)

The system includes a private administrative interface for managing the entire platform.

**Fleet management**

* Full CRUD operations for vehicles
* Image management via Vercel Blob Storage
* Dynamic updates without redeployment

**Content management**

Real-time editor for:

* Hero section
* Statistics
* Fleet section
* Footer

**Security**

* Protected routes using `ProtectedRoute`
* Centralized password authentication

---

### Reservation system

The reservation engine calculates rental costs dynamically and validates booking data.

**Pricing calculation**

* Rental days calculation
* Subtotal generation
* VAT calculation (19%)
* Final total displayed in CLP

**Validation**

* Only future dates allowed
* Logical validation between pickup and return
* Strict form validation

**Email notifications**

Handled via EmailJS:

* Automatic confirmation sent to the customer
* Immediate notification sent to the administrator

---

## Architecture and tech stack

The application follows a React Provider Pattern architecture to centralize business logic and maintain a consistent data flow between Supabase and the user interface.

### Frontend

* React 19
* Vite

### Styling

* Tailwind CSS

### Backend

* Supabase (PostgreSQL)
* Row Level Security (RLS)

### Storage

* Vercel Blob Storage

### Transactional email

* EmailJS

---

## Installation

### Clone repository

```bash
git clone https://github.com/Voyapescar/marmut-rent.git
cd marmut-rent
npm install
```

### Environment variables

Create a `.env` file

```env
VITE_SUPABASE_URL=your_url
VITE_SUPABASE_ANON_KEY=your_key
VITE_EMAILJS_SERVICE_ID=your_service
VITE_ADMIN_PASSWORD=your_password
VITE_BLOB_READ_WRITE_TOKEN=your_token
```

### Run development server

```bash
npm run dev
```

---

## License

MIT License

---

## Author

Cristóbal Valencia  
Software Developer  
Chile
