<h1 align="center">Marmut Rent a Car</h1>

<p align="center">
Fleet Management & Vehicle Rental Platform
</p>

<div align="center">

<img src="https://img.shields.io/badge/React-19.2.0-61DAFB?style=flat-square&logo=react&logoColor=white"/>
<img src="https://img.shields.io/badge/Vite-7.2.4-646CFF?style=flat-square&logo=vite&logoColor=white"/>
<img src="https://img.shields.io/badge/TailwindCSS-3.4.17-38B2AC?style=flat-square&logo=tailwind-css&logoColor=white"/>
<img src="https://img.shields.io/badge/Supabase-PostgreSQL-3ECF8E?style=flat-square&logo=supabase&logoColor=white"/>
<img src="https://img.shields.io/badge/Vercel-Deploy-000000?style=flat-square&logo=vercel&logoColor=white"/>
<img src="https://img.shields.io/badge/Cloudflare-CDN-F38020?style=flat-square&logo=cloudflare&logoColor=white"/>
<img src="https://img.shields.io/badge/Zoho-Mail-C8202B?style=flat-square&logo=zoho&logoColor=white"/>
<img src="https://img.shields.io/badge/EmailJS-Notifications-FFB300?style=flat-square"/>
<img src="https://img.shields.io/badge/Vercel%20Blob-Storage-000000?style=flat-square&logo=vercel&logoColor=white"/>

<br><br>

<a href="https://www.marmut.cl"><strong>www.marmut.cl</strong></a>

</div>

<br>

<div align="center">
<a href="#espanol">Español</a> • <a href="#english">English</a>
</div>

<hr>

<h2 align="center">Platform Preview</h2>

<div align="center">

<img src="https://github.com/user-attachments/assets/f2091cb3-5358-4959-974b-985f0063cc28" width="900"/>

<br><br>

<img width="990" height="956" alt="image" src="https://github.com/user-attachments/assets/76cf0bcd-538b-4e40-b04b-f5712d1f2cef" />

</div>

<hr>

<h2 id="espanol">Español</h2>

<h3>Descripción</h3>

<p>
<strong>Marmut Rent a Car</strong> es una plataforma full-stack diseñada para la gestión de flotas y reservas de vehículos.
</p>

<p>
El sistema digitaliza completamente el proceso de arriendo, incluyendo visualización de vehículos, sistema de reservas, cálculo automático de precios y notificaciones por correo electrónico.
</p>

<p>
La plataforma permite <strong>gestión dinámica de contenido</strong>, permitiendo modificar vehículos, imágenes y textos desde un panel administrativo sin necesidad de modificar el código.
</p>

<hr>

<h3>Características principales</h3>

<h4>Panel Administrativo</h4>

<ul>
<li>CRUD completo de vehículos</li>
<li>Gestión de imágenes mediante Vercel Blob Storage</li>
<li>Actualización dinámica del contenido</li>
<li>Rutas protegidas mediante <code>ProtectedRoute</code></li>
<li>Autenticación centralizada</li>
</ul>

<h4>Sistema de Reservas</h4>

<ul>
<li>Cálculo automático de días de arriendo</li>
<li>Subtotal y cálculo de IVA (19%)</li>
<li>Total final en CLP</li>
<li>Validación de fechas y formularios</li>
</ul>

<h4>Notificaciones</h4>

<ul>
<li>Confirmación automática al cliente</li>
<li>Notificación inmediata al administrador mediante EmailJS</li>
</ul>

<hr>

<h3>Arquitectura</h3>

<ul>
<li><strong>Frontend:</strong> React 19 + Vite</li>
<li><strong>UI:</strong> Tailwind CSS</li>
<li><strong>Backend:</strong> Supabase (PostgreSQL)</li>
<li><strong>Seguridad:</strong> Row Level Security</li>
<li><strong>Storage:</strong> Vercel Blob Storage</li>
<li><strong>Email:</strong> EmailJS</li>
<li><strong>CDN:</strong> Cloudflare</li>
<li><strong>Mail Provider:</strong> Zoho Mail</li>
</ul>

<hr>

<h3>Instalación</h3>

<h4>Clonar repositorio</h4>

<pre><code>
git clone https://github.com/Voyapescar/marmut-rent.git
cd marmut-rent
npm install
</code></pre>

<h4>Variables de entorno</h4>

<pre><code>
VITE_SUPABASE_URL=tu_url
VITE_SUPABASE_ANON_KEY=tu_clave
VITE_EMAILJS_SERVICE_ID=tu_service
VITE_ADMIN_PASSWORD=tu_password
VITE_BLOB_READ_WRITE_TOKEN=tu_token
</code></pre>

<h4>Ejecutar en desarrollo</h4>

<pre><code>
npm run dev
</code></pre>

<hr>

<h3>Acceso al Código</h3>

<p>
El código fuente de esta plataforma es <strong>privado</strong> y forma parte de una solución desarrollada para uso comercial.
</p>

<p>
Este repositorio se utiliza únicamente con fines de <strong>demostración técnica y portafolio</strong>.
</p>

<hr>

<h2 id="english">English</h2>

<h3>Overview</h3>

<p>
<strong>Marmut Rent a Car</strong> is a full-stack platform designed for vehicle fleet management and rental reservations.
</p>

<p>
The system digitizes the entire rental workflow, including fleet presentation, booking engine, automated pricing calculation and email notifications.
</p>

<p>
The platform provides <strong>dynamic content management</strong>, allowing administrators to update vehicles and website content without modifying the codebase.
</p>

<hr>

<h3>Key Features</h3>

<ul>
<li>Vehicle fleet management</li>
<li>Dynamic booking engine</li>
<li>Automated price calculation</li>
<li>Email notifications</li>
<li>Secure admin dashboard</li>
</ul>

<hr>

<h3>Installation</h3>

<pre><code>
git clone https://github.com/Voyapescar/marmut-rent.git
cd marmut-rent
npm install
</code></pre>

<pre><code>
VITE_SUPABASE_URL=your_url
VITE_SUPABASE_ANON_KEY=your_key
VITE_EMAILJS_SERVICE_ID=your_service
VITE_ADMIN_PASSWORD=your_password
VITE_BLOB_READ_WRITE_TOKEN=your_token
</code></pre>

<pre><code>
npm run dev
</code></pre>

<hr>

<h3>Source Code</h3>

<p>
The source code of this platform is <strong>private</strong> as it is part of a commercial project.
</p>

<p>
This repository is shared only for <strong>technical demonstration and portfolio purposes</strong>.
</p>

<hr>

<h3>Author</h3>

<p>
Cristóbal Valencia<br>
Software Developer<br>
Chile
</p>
