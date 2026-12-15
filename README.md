# Ponte-Once-Store

Plataforma web de comercio electrónico para venta de hardware y tecnología desarrollada con **Flask** y **MySQL**, acompañada de un microservicio serverless de envío de correos en **Hono + Resend** (desplegable en Vercel). Incluye catálogo de productos, carrito y checkout, panel de administración, autenticación segura con protección CSRF y rate limiting.

## Características principales

- **Tienda y catálogo interactivo:** Visualización de productos, páginas de detalle, carrito de compras y flujo de checkout.
- **Autenticación y seguridad:** Registro, inicio de sesión, recuperación de contraseña por correo, protección CSRF (`Flask-WTF`), hashing de contraseñas (`Werkzeug`) y limitación de peticiones (`Flask-Limiter`).
- **Panel de administración:** Dashboard para gestión de productos e inventario (`templates/admin/`).
- **Microservicio de correos:** Servicio independiente en `email-service/` construido con **Hono** y **Resend** para notificaciones transaccionales.

## Stack tecnológico

- **Backend Principal:** Python, Flask, Flask-SQLAlchemy, Flask-Login, Flask-Mail, Flask-WTF, Flask-Limiter, Gunicorn
- **Base de datos:** MySQL (`pymysql`, `cryptography`) / SQLite (desarrollo)
- **Microservicio de Correo:** Node.js, Hono, Resend (Vercel)
- **Frontend:** HTML5 (Jinja2), CSS3, JavaScript Vanilla

## Estructura del proyecto

```text
Ponte-Once-Store/
├── email-service/              # Microservicio serverless de correo (Hono + Resend)
│   ├── api/
│   │   ├── index.js
│   │   └── send-email.js
│   ├── public/
│   └── package.json
├── static/                     # Recursos estáticos (CSS, JS, imágenes y video)
├── templates/                  # Vistas HTML (tienda, auth, admin)
├── app.py                      # Aplicación principal Flask
├── Procfile                    # Configuración de despliegue (Gunicorn / Railway)
├── requirements.txt            # Dependencias de Python
├── .env.example                # Plantilla de variables de entorno
└── SEGURIDAD.md                # Documentación de medidas de seguridad
```

## Capturas de pantalla

<img width="839" height="377" alt="image" src="https://github.com/user-attachments/assets/cbffbdc0-e543-4d1f-abaf-94ac22eb4bc1" />
<img width="840" height="398" alt="image" src="https://github.com/user-attachments/assets/0adc93cc-80f2-495c-8557-429a49b7eba5" />
<img width="847" height="429" alt="image" src="https://github.com/user-attachments/assets/9f9a7c22-8a90-458b-aae3-31ff96e42d17" />





## Instalación y ejecución local

1. **Clonar el repositorio y acceder al directorio:**
```bash
git clone https://github.com/Ordones18/Ponte-Once-Store.git
cd Ponte-Once-Store
```

2. **Crear y activar un entorno virtual:**
```bash
python -m venv .venv
# En Windows (PowerShell):
.\.venv\Scripts\Activate.ps1
# En Linux / macOS:
source .venv/bin/activate
```

3. **Instalar dependencias:**
```bash
pip install -r requirements.txt
```

4. **Configurar variables de entorno:**
```bash
cp .env.example .env
# Editar .env con SECRET_KEY, credenciales de MySQL/DATABASE_URL y correo
```

5. **Ejecutar la aplicación:**
```bash
python app.py
```

## Autor

**Luis Gonzalo Ordoñez Yaguana** — Ciencia de Datos e IA (UNACH) | [LinkedIn](https://www.linkedin.com/in/luisordonez25) | [GitHub](https://github.com/Ordones18)
