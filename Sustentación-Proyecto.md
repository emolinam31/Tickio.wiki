# Tickio

## 1. Identidad del equipo
### Nombre: **Tickio**
### Logo:
<img src="https://github.com/user-attachments/assets/377d0095-bfec-4506-92a9-78b1905c3a4a" alt="Logo" width="300" height="200">

## 2. Modelo verbal definitivo
### **Elevator Pitch**
¿Alguna vez has querido asistir a un evento y te diste cuenta demasiado tarde, o tuviste problemas para comprar tu entrada? Eso es justo lo que queremos evitar. Nuestra aplicación web está diseñada para que reservar eventos y comprar boletos sea un proceso fácil, rápido y sin complicaciones. Desde cualquier dispositivo, los usuarios pueden explorar eventos disponibles en su ciudad, filtrar por categoría o fecha, y asegurar su lugar en solo unos pocos pasos, todo en una plataforma intuitiva y segura.
Para organizadores: publicar eventos, gestionar asistentes y ver estadísticas de ventas en un panel claro y sencillo.
### **Objetivo** 
Desarrollar una aplicación web intuitiva, moderna y eficiente que permita a los usuarios explorar, reservar y adquirir boletos de manera rápida y segura, mejorando la experiencia de gestión y asistencia y sirviendo además como red de eventos.

## 3. Diagramas
### Diagrama de clases:
<img src="https://github.com/user-attachments/assets/62fa26d8-29b0-4aeb-a568-9f5bba656cb2" alt="Logo" width="300" height="200">

### Diagrama de arquitectura (MVT):

## 4. Implementación en Django
### Link Repository: 
[Github Repository Link](https://github.com/emolinam31/Tickio)

### Arquitectura y decisiones
**MVT (Django):**
- Model (ORM) · View (orquesta, delega a services.py) · Template (HTML con CSS embebido).

**Apps por dominio (SRP/SOLID):**
- events: catálogo, detalle, CRUD evento/ticket types (app principal).
- orders: carrito (sesión), checkout atómico, emisión de tickets.
- payments: interfaz PaymentGateway + Dummy (DIP).
- accounts: usuario custom con roles.
- dashboard: métricas para organizador.
- notifications: persistente en V2 (en MVP, django.contrib.messages).

**Carrito (MVP):** en sesión → {'cart': {ticket_type_id: qty}}; precios se recalculan server-side.

**Consistencia:** transaction.atomic() + validación de stock con F() para evitar sobreventa.

**Pagos (DIP):** la lógica de orders depende de interfaz, no de implementación.

### Estructura del Proyecto
Tickio/

└─ Tickio_project/

   ├─ accounts/

   ├─ dashboard/

   ├─ events/

   ├─ media/

   ├─ notifications/

   ├─ orders/

   ├─ payments/

   ├─ static/

   ├─ templates/          # base.html, about.html (globales)

   ├─ tickio/             # CONFIG: settings/urls/asgi/wsgi (sin dominio)

   ├─ db.sqlite3

   └─ manage.py


### Templates y estilos
- CSS incluido en cada .html (incluido base.html).
- templates/base.html carga Bootstrap CDN, define navbar y bloques {% block content %}.
- events/home.html: Home e-commerce (hero + búsqueda + destacados/tendencias/próximos).
- templates/about.html: página estática “About”.

## 5. Requisitos técnicos globales
### Archivo README.md con instrucciones de ejecución.
[README.md File](https://github.com/emolinam31/Tickio/blob/main/README.md)

### Funcionalidades interesantes
- Dashboard de Administrador con Estadísticas:
Esta funcionalidad permite al administrador estar pendiente de como progresan sus eventos/ventas en base a lo que se va realizando.
- Búsqueda de eventos:
El usuario es capaz de visualizar y buscar los eventos en base a palabras claves.
- Creación de QR de boletos:
Al comprar un evento, el ticket se crea en forma QR para el usuario poder visualizarlo.
- Filtros de Búsqueda:
El usuario también puede utilizar filtros de búsqueda para poder encontrar eventos que le interesen en base a temas generales.
