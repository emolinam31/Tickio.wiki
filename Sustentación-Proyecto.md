# Tickio

## 1. Identidad del equipo
### Nombre: "Tickio"
### Logo:
<img src="https://github.com/user-attachments/assets/377d0095-bfec-4506-92a9-78b1905c3a4a" alt="Logo" width="400" height="270">

## 2. Modelo verbal definitivo
### **Elevator Pitch**
¿Alguna vez has querido asistir a un evento y te diste cuenta demasiado tarde, o tuviste problemas para comprar tu entrada? Eso es justo lo que queremos evitar. Nuestra aplicación web está diseñada para que reservar eventos y comprar boletos sea un proceso fácil, rápido y sin complicaciones. Desde cualquier dispositivo, los usuarios pueden explorar eventos disponibles en su ciudad, filtrar por categoría o fecha, y asegurar su lugar en solo unos pocos pasos, todo en una plataforma intuitiva y segura.
Para organizadores: publicar eventos, gestionar asistentes y ver estadísticas de ventas en un panel claro y sencillo.
### **Objetivo** 
Desarrollar una aplicación web intuitiva, moderna y eficiente que permita a los usuarios explorar, reservar y adquirir boletos para eventos de manera rápida y segura, mejorando significativamente la experiencia de gestión y asistencia a eventos tanto para asistentes como para organizadores. A su vez siendo una red de eventos e integración de estos para mayor facilidad e interés de los usuarios.
### **Alcance**
Tickio está dirigido principalmente a asistentes (jóvenes y adultos que buscan conciertos, teatro, festivales y talleres) que necesitan descubrir eventos y comprar entradas de forma rápida y segura con ticket QR; y a organizadores independientes que desean publicar y vender sus eventos con control de aforo, validación en puerta y reportes básicos. De forma secundaria beneficia a sedes/venues que requieren acceso ágil y métricas de ocupación, y a comunidades/medios y marcas interesadas en difundir eventos o activar promociones. Foco inicial: Colombia (áreas urbanas) con un MVP web que prioriza simplicidad, costos bajos y tiempos de compra cortos.

## 3. Diagramas
### Diagrama de clases:
<img src="https://github.com/user-attachments/assets/62fa26d8-29b0-4aeb-a568-9f5bba656cb2" width="700" height="500">

### Diagrama de arquitectura (MVT):
<img width="700" height="400" src="https://github.com/user-attachments/assets/9e345ad9-4461-4040-af34-cafd21503ca8" />


## 4. Implementación en Django
### Link Repositorio con Código: 
[Github Repository Link](https://github.com/emolinam31/Tickio)

### Github Projects Backlog:
[Github Projects Link](https://github.com/users/emolinam31/projects/4)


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
### Archivo README.md con instrucciones de ejecución
[README.md File](https://github.com/emolinam31/Tickio/blob/main/README.md)

### Funcionalidades interesantes
**- Dashboard de Administrador con Estadísticas:**
Esta funcionalidad permite al administrador estar pendiente de como progresan sus eventos/ventas en base a lo que se va realizando y sus respectivas estadísticas.

<img width="700" height="340" alt="image" src="https://github.com/user-attachments/assets/c175e0b7-2cfb-4c45-a736-cbaaefd4fc82" />


**- Búsqueda por palabras clave:**
El usuario es capaz de visualizar y buscar los eventos en base a palabras claves o frases.

<img width="700" height="340" alt="image" src="https://github.com/user-attachments/assets/465bba08-1a51-40ba-8db0-dc17d3137c46" />

**- Creación Boletos QR:**
Al comprar un evento, el ticket se crea en forma QR para el usuario poder visualizarlo en forma de imagen mediante las librerías y el uso del id y código único.

<img width="700" height="340" alt="image" src="https://github.com/user-attachments/assets/b6fbf29d-b7a9-4793-987a-6d78f40b75d1" />


**- Filtros de Búsqueda:**
El usuario puede utilizar filtros de búsqueda para poder encontrar eventos que le interesen en base a temas generales y predeterminados por el sistema.

<img width="700" height="340" alt="image" src="https://github.com/user-attachments/assets/ca311902-a322-4164-9cc7-86d397cf2c84" />


## 6. Entrega Final
### Link Diapositivas Sustentación:
[Tickio Presentación](https://docs.google.com/presentation/d/1Tl9Uiazba1cY6jSiUs8qkounApxHGf_-g51LE7fgva4/edit?usp=sharing)