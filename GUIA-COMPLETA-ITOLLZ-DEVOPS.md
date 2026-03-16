# Guía Completa de Deployment - iTollz.com

Esta guía documenta todo el proceso de deployment del proyecto iTollz, desde la creación de la infraestructura en AWS hasta la configuración final con Cloudflare.

---

## Tabla de Contenidos

1. [Arquitectura General](#arquitectura-general)
2. [Flujo Completo de una Petición](#flujo-completo-de-una-petición)
3. [Curso de Nginx](#curso-de-nginx)
4. [Guía Paso a Paso - Replicar Todo desde Cero](#guía-paso-a-paso---replicar-todo-desde-cero)
5. [Comandos de Referencia Rápida](#comandos-de-referencia-rápida)
6. [Troubleshooting](#troubleshooting)

---

# Arquitectura General

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                        ARQUITECTURA iTollz.com                               │
└─────────────────────────────────────────────────────────────────────────────┘

    ┌──────────┐      ┌──────────────┐      ┌─────────────────────────────────┐
    │ USUARIO  │ ───► │  CLOUDFLARE  │ ───► │         SERVIDOR AWS            │
    │(Navegador)│      │  (CDN + SSL)  │      │       (EC2 + IP Elástica)       │
    └──────────┘      └──────────────┘      │                                 │
                                            │  ┌─────────────────────────────┐│
                                            │  │          NGINX              ││
                                            │  │   (Puerto 80 y 443)         ││
                                            │  │                             ││
                                            │  │  /  ──────► Frontend        ││
                                            │  │             (React Build)   ││
                                            │  │                             ││
                                            │  │  /api ────► Backend         ││
                                            │  │             (localhost:5000)││
                                            │  └─────────────────────────────┘│
                                            │                                 │
                                            │  ┌─────────────────────────────┐│
                                            │  │       PostgreSQL            ││
                                            │  │     (localhost:5432)        ││
                                            │  └─────────────────────────────┘│
                                            │                                 │
                                            │  ┌─────────────────────────────┐│
                                            │  │    Archivos del Proyecto    ││
                                            │  │   /var/www/itollz.com/      ││
                                            │  │    ├── backend/             ││
                                            │  │    └── frontend/build/      ││
                                            │  └─────────────────────────────┘│
                                            └─────────────────────────────────┘
```

---

# Flujo Completo de una Petición

## Flujo Visual Detallado

```
┌─────────────────────────────────────────────────────────────────────────────┐
│            FLUJO COMPLETO: Usuario visita https://www.itollz.com            │
└─────────────────────────────────────────────────────────────────────────────┘

PASO 1: RESOLUCIÓN DNS
════════════════════════════════════════════════════════════════════════════════

   Usuario escribe                    Consulta DNS              Respuesta
   ┌──────────────┐                 ┌─────────────┐          ┌─────────────────┐
   │ itollz.com   │ ──────────────► │ Servidor DNS │ ───────► │ IP: 143.198.x.x │
   └──────────────┘                 │ (Cloudflare) │          │ (Cloudflare)    │
                                    └─────────────┘          └─────────────────┘

   * El navegador pregunta: "¿Cuál es la IP de itollz.com?"
   * Cloudflare responde con SU IP (no la del servidor directamente)


PASO 2: CONEXIÓN A CLOUDFLARE
════════════════════════════════════════════════════════════════════════════════

   ┌──────────────┐     HTTPS (443)     ┌─────────────────────┐
   │   Navegador  │ ─────────────────► │    CLOUDFLARE       │
   │   del User   │                     │                     │
   └──────────────┘                     │ ✓ Verifica SSL      │
                                        │ ✓ Revisa caché      │
                                        │ ✓ Protección DDoS   │
                                        │ ✓ Firewall          │
                                        └─────────────────────┘

   * Cloudflare establece conexión segura (SSL/TLS)
   * Verifica que no sea un ataque
   * Si tiene la página en caché, la devuelve directamente (más rápido)


PASO 3: CLOUDFLARE REENVÍA AL SERVIDOR
════════════════════════════════════════════════════════════════════════════════

   ┌─────────────────────┐    HTTPS    ┌─────────────────────────────────────┐
   │    CLOUDFLARE       │ ──────────► │     SERVIDOR AWS (EC2)              │
   │                     │             │     IP Elástica: 143.198.x.x        │
   └─────────────────────┘             │     Puerto: 443                     │
                                       └─────────────────────────────────────┘

   * La petición llega al servidor en el puerto 443 (HTTPS)


PASO 4: NGINX RECIBE Y DECIDE
════════════════════════════════════════════════════════════════════════════════

   ┌──────────────────────────────────────────────────────────────────────────┐
   │                              NGINX                                        │
   │                                                                           │
   │   Petición: GET /                                                         │
   │   ────────────────────                                                    │
   │                                                                           │
   │   location / {                     location /api {                        │
   │     root /var/www/.../build;  ──►    proxy_pass http://localhost:5000;   │
   │     try_files ...;                 }                                      │
   │   }                                                                       │
   │                                                                           │
   │   ┌─────────────────┐              ┌─────────────────┐                   │
   │   │ SI URL es /     │              │ SI URL es /api  │                   │
   │   │ o /dashboard    │              │ o /api/users    │                   │
   │   │ o /login...     │              │ o /api/auth...  │                   │
   │   └────────┬────────┘              └────────┬────────┘                   │
   │            │                                │                             │
   │            ▼                                ▼                             │
   │   ┌─────────────────┐              ┌─────────────────┐                   │
   │   │    FRONTEND     │              │     BACKEND     │                   │
   │   │  (Archivos      │              │  (localhost:    │                   │
   │   │   estáticos)    │              │   5000)         │                   │
   │   └─────────────────┘              └─────────────────┘                   │
   └──────────────────────────────────────────────────────────────────────────┘


PASO 5A: FLUJO FRONTEND (Primera carga de página)
════════════════════════════════════════════════════════════════════════════════

   Usuario pide: https://itollz.com/dashboard
   ─────────────────────────────────────────────

   ┌───────────┐    GET /dashboard    ┌───────────┐
   │  NGINX    │ ◄───────────────── │ Cloudflare │ ◄─── Usuario
   └─────┬─────┘                      └───────────┘
         │
         │  Nginx busca en: /var/www/itollz.com/frontend/build/dashboard
         │  NO EXISTE (React es SPA)
         │
         │  try_files $uri $uri/ /index.html
         │  ─────────────────────────────────
         │  Nginx sirve: /var/www/itollz.com/frontend/build/index.html
         │
         ▼
   ┌─────────────────────────────────────────────────────────────────────┐
   │  /var/www/itollz.com/frontend/build/                                │
   │                                                                      │
   │  ├── index.html ◄──── Nginx sirve este archivo                      │
   │  ├── static/                                                         │
   │  │   ├── css/                                                        │
   │  │   │   └── main.abc123.css                                        │
   │  │   └── js/                                                         │
   │  │       └── main.xyz789.js ◄──── React se carga aquí               │
   │  └── assets/                                                         │
   │      └── images/...                                                  │
   └─────────────────────────────────────────────────────────────────────┘
         │
         ▼
   ┌─────────────────────────────────────────────────────────────────────┐
   │                    RESPUESTA AL NAVEGADOR                            │
   │                                                                      │
   │  1. Nginx envía index.html                                          │
   │  2. Navegador lo recibe                                             │
   │  3. Navegador ve que necesita main.css y main.js                    │
   │  4. Navegador pide esos archivos                                    │
   │  5. Nginx los envía                                                 │
   │  6. React se ejecuta en el navegador                                │
   │  7. React Router ve la URL /dashboard                               │
   │  8. React renderiza el componente Dashboard                         │
   └─────────────────────────────────────────────────────────────────────┘


PASO 5B: FLUJO FRONTEND → BACKEND → FRONTEND (Petición de datos)
════════════════════════════════════════════════════════════════════════════════

   El usuario ya cargó la página. Ahora React necesita datos.
   React hace: fetch('/api/tolls')

   ┌────────────────────────────────────────────────────────────────────────────┐
   │                                                                             │
   │  1. REACT (en el navegador del usuario)                                    │
   │     ┌─────────────────────────────────────────────────────────────────┐    │
   │     │  // Código React ejecutándose en el navegador                   │    │
   │     │  useEffect(() => {                                              │    │
   │     │    fetch('/api/tolls')  // ◄─── Petición HTTP                   │    │
   │     │      .then(res => res.json())                                   │    │
   │     │      .then(data => setTolls(data))                              │    │
   │     │  }, []);                                                        │    │
   │     └─────────────────────────────────────────────────────────────────┘    │
   │                           │                                                 │
   │                           │ GET /api/tolls                                  │
   │                           ▼                                                 │
   │  2. CLOUDFLARE ──────────────────────────────────────────────────────────  │
   │                           │                                                 │
   │                           │ Reenvía al servidor                             │
   │                           ▼                                                 │
   │  3. NGINX                                                                   │
   │     ┌─────────────────────────────────────────────────────────────────┐    │
   │     │  location /api {                                                │    │
   │     │    proxy_pass http://localhost:5000;  ◄─── Redirige al backend  │    │
   │     │    proxy_http_version 1.1;                                      │    │
   │     │    proxy_set_header Host $host;                                 │    │
   │     │    proxy_set_header X-Real-IP $remote_addr;                     │    │
   │     │  }                                                              │    │
   │     └─────────────────────────────────────────────────────────────────┘    │
   │                           │                                                 │
   │                           │ GET /api/tolls → localhost:5000/api/tolls       │
   │                           ▼                                                 │
   │  4. BACKEND (Node.js/Express en puerto 5000)                               │
   │     ┌─────────────────────────────────────────────────────────────────┐    │
   │     │  // routes/tolls.js                                             │    │
   │     │  app.get('/api/tolls', async (req, res) => {                    │    │
   │     │    const tolls = await db.query('SELECT * FROM tolls');         │    │
   │     │    res.json(tolls);  // ◄─── Responde con JSON                  │    │
   │     │  });                                                            │    │
   │     └─────────────────────────────────────────────────────────────────┘    │
   │                           │                                                 │
   │                           │ Consulta a PostgreSQL                           │
   │                           ▼                                                 │
   │  5. BASE DE DATOS (PostgreSQL en puerto 5432)                              │
   │     ┌─────────────────────────────────────────────────────────────────┐    │
   │     │  SELECT * FROM tolls;                                           │    │
   │     │                                                                 │    │
   │     │  Resultado:                                                     │    │
   │     │  ┌────┬───────────┬─────────┬────────┐                         │    │
   │     │  │ id │   name    │  price  │ active │                         │    │
   │     │  ├────┼───────────┼─────────┼────────┤                         │    │
   │     │  │  1 │ Toll A    │  15.00  │  true  │                         │    │
   │     │  │  2 │ Toll B    │  20.00  │  true  │                         │    │
   │     │  └────┴───────────┴─────────┴────────┘                         │    │
   │     └─────────────────────────────────────────────────────────────────┘    │
   │                           │                                                 │
   │                           │ Devuelve datos al Backend                       │
   │                           ▼                                                 │
   │  6. BACKEND procesa y responde                                             │
   │     ┌─────────────────────────────────────────────────────────────────┐    │
   │     │  Respuesta JSON:                                                │    │
   │     │  {                                                              │    │
   │     │    "success": true,                                             │    │
   │     │    "data": [                                                    │    │
   │     │      {"id": 1, "name": "Toll A", "price": 15.00, "active": true}│    │
   │     │      {"id": 2, "name": "Toll B", "price": 20.00, "active": true}│    │
   │     │    ]                                                            │    │
   │     │  }                                                              │    │
   │     └─────────────────────────────────────────────────────────────────┘    │
   │                           │                                                 │
   │                           │ JSON viaja de regreso                           │
   │                           ▼                                                 │
   │  7. NGINX recibe la respuesta del backend y la reenvía                     │
   │                           │                                                 │
   │                           ▼                                                 │
   │  8. CLOUDFLARE recibe y reenvía al usuario                                 │
   │                           │                                                 │
   │                           ▼                                                 │
   │  9. REACT recibe los datos                                                 │
   │     ┌─────────────────────────────────────────────────────────────────┐    │
   │     │  .then(data => setTolls(data))                                  │    │
   │     │                                                                 │    │
   │     │  // React actualiza el estado                                   │    │
   │     │  // El componente se re-renderiza                               │    │
   │     │  // El usuario ve la lista de tolls                             │    │
   │     └─────────────────────────────────────────────────────────────────┘    │
   │                                                                             │
   └────────────────────────────────────────────────────────────────────────────┘


RESUMEN DEL FLUJO IDA Y VUELTA:
════════════════════════════════════════════════════════════════════════════════

   IDA (Request):
   ──────────────
   Usuario → Cloudflare → Nginx → Backend → PostgreSQL

   VUELTA (Response):
   ──────────────────
   PostgreSQL → Backend → Nginx → Cloudflare → Usuario (React)


   ┌─────────┐    ┌───────────┐    ┌───────┐    ┌─────────┐    ┌────────────┐
   │ Usuario │◄──►│ Cloudflare│◄──►│ Nginx │◄──►│ Backend │◄──►│ PostgreSQL │
   └─────────┘    └───────────┘    └───────┘    └─────────┘    └────────────┘
       ▲                                             │
       │                                             │
       │         ┌──────────────────────────────────┘
       │         │
       │         ▼
       │    ┌─────────┐
       └────│ Frontend│  (El frontend se ejecuta en el navegador del usuario,
            │ (React) │   pero los archivos vienen del servidor via Nginx)
            └─────────┘
```

---

# Curso de Nginx

## ¿Qué es Nginx?

Nginx (pronunciado "engine-x") es un servidor web de alto rendimiento que también puede funcionar como:

- **Servidor web:** Sirve archivos estáticos (HTML, CSS, JS, imágenes)
- **Proxy reverso:** Redirige peticiones a otros servidores/puertos
- **Balanceador de carga:** Distribuye tráfico entre múltiples servidores
- **Caché:** Almacena respuestas para servirlas más rápido

## Estructura de Archivos de Nginx

```
/etc/nginx/
├── nginx.conf                    # Configuración principal (global)
├── sites-available/              # Configuraciones disponibles (no activas)
│   ├── default                   # Sitio por defecto
│   └── itollz.com               # Configuración de iTollz
├── sites-enabled/                # Configuraciones activas (enlaces simbólicos)
│   └── itollz.com → ../sites-available/itollz.com
├── conf.d/                       # Configuraciones adicionales
└── snippets/                     # Fragmentos reutilizables
```

## Configuración Real de iTollz

```nginx
# /etc/nginx/sites-available/itollz.com

# Redirección HTTP → HTTPS
server {
    listen 80;                              # Escucha en puerto 80 (HTTP)
    listen [::]:80;                         # También IPv6
    server_name itollz.com www.itollz.com;  # Dominios que maneja
    
    # Redirige TODO el tráfico HTTP a HTTPS
    return 301 https://$server_name$request_uri;
}

# Servidor HTTPS principal
server {
    listen 443 ssl http2;                   # Puerto 443 con SSL y HTTP/2
    listen [::]:443 ssl http2;              # También IPv6
    server_name itollz.com www.itollz.com;
    
    # ═══════════════════════════════════════════════════════════════
    # CERTIFICADOS SSL (Let's Encrypt o Cloudflare)
    # ═══════════════════════════════════════════════════════════════
    ssl_certificate /etc/letsencrypt/live/itollz.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/itollz.com/privkey.pem;
    
    # Configuración SSL segura
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_prefer_server_ciphers on;
    ssl_ciphers ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256;
    
    # ═══════════════════════════════════════════════════════════════
    # FRONTEND - Archivos estáticos de React
    # ═══════════════════════════════════════════════════════════════
    root /var/www/itollz.com/frontend/build;
    index index.html;
    
    # Para cualquier ruta que no sea /api
    location / {
        # try_files intenta en orden:
        # 1. $uri - El archivo exacto pedido (/dashboard busca /dashboard)
        # 2. $uri/ - Como directorio (/dashboard/)
        # 3. /index.html - Si nada existe, sirve index.html (React Router maneja)
        try_files $uri $uri/ /index.html;
        
        # Headers de caché para archivos estáticos
        location ~* \.(js|css|png|jpg|jpeg|gif|ico|svg|woff|woff2)$ {
            expires 1y;
            add_header Cache-Control "public, immutable";
        }
    }
    
    # ═══════════════════════════════════════════════════════════════
    # BACKEND - Proxy reverso a la API
    # ═══════════════════════════════════════════════════════════════
    location /api {
        # Redirige todas las peticiones /api/* al backend
        proxy_pass http://localhost:5000;
        
        # Configuración del proxy
        proxy_http_version 1.1;
        
        # Headers importantes para el backend
        proxy_set_header Host $host;                    # Dominio original
        proxy_set_header X-Real-IP $remote_addr;        # IP real del cliente
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;     # HTTP o HTTPS
        
        # Para WebSockets (si los usas)
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        
        # Timeouts
        proxy_connect_timeout 60s;
        proxy_send_timeout 60s;
        proxy_read_timeout 60s;
    }
    
    # ═══════════════════════════════════════════════════════════════
    # ARCHIVOS ESTÁTICOS SUBIDOS (uploads, media, etc.)
    # ═══════════════════════════════════════════════════════════════
    location /uploads {
        alias /var/www/itollz.com/backend/uploads;
        expires 30d;
        add_header Cache-Control "public";
    }
    
    # ═══════════════════════════════════════════════════════════════
    # SEGURIDAD
    # ═══════════════════════════════════════════════════════════════
    # Ocultar versión de Nginx
    server_tokens off;
    
    # Headers de seguridad
    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header X-XSS-Protection "1; mode=block" always;
    
    # ═══════════════════════════════════════════════════════════════
    # LOGS
    # ═══════════════════════════════════════════════════════════════
    access_log /var/log/nginx/itollz.com.access.log;
    error_log /var/log/nginx/itollz.com.error.log;
    
    # ═══════════════════════════════════════════════════════════════
    # GZIP - Compresión
    # ═══════════════════════════════════════════════════════════════
    gzip on;
    gzip_vary on;
    gzip_min_length 1024;
    gzip_types text/plain text/css text/xml text/javascript 
               application/javascript application/json application/xml;
}
```

## Explicación de Cada Directiva

### Directivas de Servidor

| Directiva | Qué hace | Ejemplo |
|-----------|----------|---------|
| `listen` | Puerto donde escucha | `listen 80;` |
| `server_name` | Dominios que maneja | `server_name itollz.com;` |
| `root` | Carpeta raíz de archivos | `root /var/www/...;` |
| `index` | Archivo por defecto | `index index.html;` |

### Directivas de Location

| Directiva | Qué hace | Ejemplo |
|-----------|----------|---------|
| `location /` | Coincide con rutas que empiezan con / | Maneja el frontend |
| `location /api` | Coincide con rutas que empiezan con /api | Maneja el backend |
| `location ~* \.(js|css)$` | Regex para extensiones | Archivos estáticos |
| `location = /favicon.ico` | Coincidencia exacta | Un archivo específico |

### Directivas de Proxy

| Directiva | Qué hace |
|-----------|----------|
| `proxy_pass` | A dónde redirigir la petición |
| `proxy_set_header Host` | Pasa el dominio original al backend |
| `proxy_set_header X-Real-IP` | Pasa la IP del cliente |
| `proxy_set_header X-Forwarded-For` | Lista de IPs en la cadena |
| `proxy_set_header X-Forwarded-Proto` | Si es HTTP o HTTPS |

### Directivas de SSL

| Directiva | Qué hace |
|-----------|----------|
| `ssl_certificate` | Ruta al certificado público |
| `ssl_certificate_key` | Ruta a la clave privada |
| `ssl_protocols` | Versiones de TLS permitidas |

## Comandos Esenciales de Nginx

```bash
# Verificar sintaxis de configuración (MUY IMPORTANTE antes de reiniciar)
sudo nginx -t

# Ver configuración actual
sudo nginx -T

# Reiniciar Nginx (aplica cambios)
sudo systemctl restart nginx

# Recargar sin downtime (recomendado)
sudo systemctl reload nginx

# Ver estado
sudo systemctl status nginx

# Ver logs en tiempo real
sudo tail -f /var/log/nginx/error.log
sudo tail -f /var/log/nginx/access.log
sudo tail -f /var/log/nginx/itollz.com.access.log

# Habilitar/deshabilitar sitio
sudo ln -s /etc/nginx/sites-available/itollz.com /etc/nginx/sites-enabled/
sudo rm /etc/nginx/sites-enabled/itollz.com
```

---

# Guía Paso a Paso - Replicar Todo desde Cero

## Fase 1: Configuración en AWS

### 1.1 Crear cuenta AWS (si no tienes)

```
1. Ir a https://aws.amazon.com
2. Click en "Crear cuenta de AWS"
3. Seguir el proceso de registro
4. Agregar método de pago (tarjeta de crédito)
5. Verificar identidad
```

### 1.2 Crear Instancia EC2

```bash
# ═══════════════════════════════════════════════════════════════════════════
# PASO A PASO EN LA CONSOLA DE AWS
# ═══════════════════════════════════════════════════════════════════════════

1. Ir a AWS Console → EC2 → "Launch Instance"

2. NOMBRE:
   - Nombre: itollz-server (o el nombre que quieras)

3. SISTEMA OPERATIVO:
   - Seleccionar: Ubuntu Server 22.04 LTS (64-bit x86)
   - Es gratis y estable

4. TIPO DE INSTANCIA:
   - t2.micro (gratis en free tier)
   - t2.small o t2.medium (si necesitas más poder)

5. KEY PAIR (para conectarte por SSH):
   - Click en "Create new key pair"
   - Nombre: itollz-key
   - Tipo: RSA
   - Formato: .pem (para Mac/Linux) o .ppk (para Windows con PuTTY)
   - DESCARGAR Y GUARDAR EN LUGAR SEGURO
   - NUNCA PERDER ESTE ARCHIVO

6. CONFIGURACIÓN DE RED:
   - VPC: default
   - Subnet: No preference
   - Auto-assign public IP: Enable
   
   Security Group (Firewall):
   ┌─────────────────────────────────────────────────────────────────┐
   │ Crear nuevo security group: itollz-sg                          │
   │                                                                 │
   │ Reglas de entrada (Inbound):                                   │
   │ ┌──────────┬──────────┬─────────────┬────────────────────────┐ │
   │ │ Tipo     │ Puerto   │ Origen      │ Descripción            │ │
   │ ├──────────┼──────────┼─────────────┼────────────────────────┤ │
   │ │ SSH      │ 22       │ Mi IP       │ Acceso SSH             │ │
   │ │ HTTP     │ 80       │ 0.0.0.0/0   │ Tráfico web            │ │
   │ │ HTTPS    │ 443      │ 0.0.0.0/0   │ Tráfico web seguro     │ │
   │ │ Custom   │ 5000     │ 0.0.0.0/0   │ Backend (temporal)     │ │
   │ │ Custom   │ 5432     │ Mi IP       │ PostgreSQL (opcional)  │ │
   │ └──────────┴──────────┴─────────────┴────────────────────────┘ │
   └─────────────────────────────────────────────────────────────────┘

7. ALMACENAMIENTO:
   - 20-30 GB gp3 (suficiente para empezar)

8. Click en "Launch Instance"
```

### 1.3 Crear IP Elástica (IP fija)

```bash
# ═══════════════════════════════════════════════════════════════════════════
# SIN IP ELÁSTICA: Cada vez que reinicias el servidor, cambia la IP
# CON IP ELÁSTICA: La IP permanece igual siempre
# ═══════════════════════════════════════════════════════════════════════════

1. Ir a EC2 → Elastic IPs → "Allocate Elastic IP address"

2. Click en "Allocate"

3. Seleccionar la IP recién creada

4. Click en "Actions" → "Associate Elastic IP address"

5. Seleccionar:
   - Resource type: Instance
   - Instance: Tu instancia EC2 (itollz-server)

6. Click en "Associate"

# IMPORTANTE: La IP elástica es GRATIS mientras esté asociada a una instancia
# Si la desasocias y no la usas, AWS te cobra ~$4/mes
```

### 1.4 Crear Bucket S3 (para backups/archivos - OPCIONAL)

```bash
# ═══════════════════════════════════════════════════════════════════════════
# S3 es almacenamiento de archivos en la nube
# Útil para: backups de base de datos, archivos subidos por usuarios, etc.
# ═══════════════════════════════════════════════════════════════════════════

1. Ir a S3 → "Create bucket"

2. Configuración:
   - Bucket name: itollz-backups (debe ser único globalmente)
   - Region: us-east-1 (o la misma que tu EC2)
   - Block all public access: ON (mantener privado)

3. Click en "Create bucket"

# Para subir archivos desde el servidor necesitarás:
# - AWS CLI instalado en el servidor
# - Credenciales IAM configuradas
```

---

## Fase 2: Conectarse al Servidor y Configuración Inicial

### 2.1 Conectarse por SSH

```bash
# ═══════════════════════════════════════════════════════════════════════════
# DESDE TU MAC/LINUX
# ═══════════════════════════════════════════════════════════════════════════

# Primero, dar permisos correctos a la key
chmod 400 ~/Downloads/itollz-key.pem

# Conectarse (reemplaza con tu IP elástica)
ssh -i ~/Downloads/itollz-key.pem ubuntu@TU_IP_ELASTICA

# Ejemplo:
ssh -i ~/Downloads/itollz-key.pem ubuntu@143.198.123.456

# ═══════════════════════════════════════════════════════════════════════════
# DESDE WINDOWS (con PowerShell o PuTTY)
# ═══════════════════════════════════════════════════════════════════════════

# PowerShell:
ssh -i C:\Users\TuUsuario\Downloads\itollz-key.pem ubuntu@TU_IP_ELASTICA

# Con PuTTY necesitas convertir .pem a .ppk con PuTTYgen
```

### 2.2 Actualizar el Sistema

```bash
# ═══════════════════════════════════════════════════════════════════════════
# SIEMPRE ACTUALIZAR PRIMERO
# ═══════════════════════════════════════════════════════════════════════════

# Actualizar lista de paquetes
sudo apt update

# Actualizar paquetes instalados
sudo apt upgrade -y

# Instalar herramientas básicas
sudo apt install -y curl wget git vim htop unzip
```

### 2.3 Instalar Node.js

```bash
# ═══════════════════════════════════════════════════════════════════════════
# INSTALAR NODE.JS (versión LTS)
# ═══════════════════════════════════════════════════════════════════════════

# Instalar NVM (Node Version Manager)
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.0/install.sh | bash

# Cargar NVM en la sesión actual
source ~/.bashrc

# Instalar Node.js LTS
nvm install --lts

# Verificar instalación
node --version    # Debería mostrar v20.x.x o similar
npm --version     # Debería mostrar 10.x.x o similar

# Instalar PM2 (gestor de procesos para Node.js)
npm install -g pm2
```

### 2.4 Instalar PostgreSQL

```bash
# ═══════════════════════════════════════════════════════════════════════════
# INSTALAR POSTGRESQL
# ═══════════════════════════════════════════════════════════════════════════

# Instalar PostgreSQL
sudo apt install -y postgresql postgresql-contrib

# Verificar que está corriendo
sudo systemctl status postgresql

# Conectarse a PostgreSQL
sudo -u postgres psql

# ═══════════════════════════════════════════════════════════════════════════
# DENTRO DE POSTGRESQL (el prompt cambia a postgres=#)
# ═══════════════════════════════════════════════════════════════════════════

-- Crear usuario para la aplicación
CREATE USER itollz_user WITH PASSWORD 'TuPasswordSeguro123!';

-- Crear base de datos
CREATE DATABASE itollz_db OWNER itollz_user;

-- Dar todos los privilegios
GRANT ALL PRIVILEGES ON DATABASE itollz_db TO itollz_user;

-- Salir
\q

# ═══════════════════════════════════════════════════════════════════════════
# PROBAR CONEXIÓN
# ═══════════════════════════════════════════════════════════════════════════

# Conectarse con el nuevo usuario
psql -h localhost -U itollz_user -d itollz_db

# Si pide password, ingresa: TuPasswordSeguro123!
# Salir con: \q
```

### 2.5 Instalar Nginx

```bash
# ═══════════════════════════════════════════════════════════════════════════
# INSTALAR NGINX
# ═══════════════════════════════════════════════════════════════════════════

# Instalar
sudo apt install -y nginx

# Verificar que está corriendo
sudo systemctl status nginx

# Habilitar para que inicie con el sistema
sudo systemctl enable nginx

# Probar: visita http://TU_IP_ELASTICA en el navegador
# Deberías ver la página de bienvenida de Nginx
```

---

## Fase 3: Desplegar el Proyecto

### 3.1 Crear Estructura de Carpetas

```bash
# ═══════════════════════════════════════════════════════════════════════════
# CREAR CARPETAS
# ═══════════════════════════════════════════════════════════════════════════

# Crear directorio para el proyecto
sudo mkdir -p /var/www/itollz.com

# Dar permisos al usuario ubuntu
sudo chown -R ubuntu:ubuntu /var/www/itollz.com

# Navegar al directorio
cd /var/www/itollz.com
```

### 3.2 Clonar el Proyecto

```bash
# ═══════════════════════════════════════════════════════════════════════════
# OPCIÓN A: Clonar desde GitHub
# ═══════════════════════════════════════════════════════════════════════════

# Si el repo es privado, primero configura SSH key o token

# Clonar el repositorio
git clone https://github.com/tu-usuario/itollz.git .

# O si ya tienes backend y frontend separados:
git clone https://github.com/tu-usuario/itollz-backend.git backend
git clone https://github.com/tu-usuario/itollz-frontend.git frontend

# ═══════════════════════════════════════════════════════════════════════════
# OPCIÓN B: Subir archivos con SCP
# ═══════════════════════════════════════════════════════════════════════════

# Desde tu máquina local:
scp -i ~/Downloads/itollz-key.pem -r ./mi-proyecto/* ubuntu@TU_IP:/var/www/itollz.com/

# ═══════════════════════════════════════════════════════════════════════════
# OPCIÓN C: Subir archivos con FileZilla (SFTP)
# ═══════════════════════════════════════════════════════════════════════════

# 1. Abrir FileZilla
# 2. Archivo → Gestor de sitios → Nuevo sitio
# 3. Protocolo: SFTP
# 4. Servidor: TU_IP_ELASTICA
# 5. Puerto: 22
# 6. Tipo de acceso: Archivo de claves
# 7. Usuario: ubuntu
# 8. Archivo de claves: Seleccionar itollz-key.pem
# 9. Conectar y arrastrar archivos
```

### 3.3 Configurar el Backend

```bash
# ═══════════════════════════════════════════════════════════════════════════
# CONFIGURAR BACKEND
# ═══════════════════════════════════════════════════════════════════════════

cd /var/www/itollz.com/backend

# Instalar dependencias
npm install

# Crear archivo de variables de entorno
nano .env
```

**Contenido del archivo `.env`:**

```env
# ═══════════════════════════════════════════════════════════════════════════
# ARCHIVO .env DEL BACKEND
# ═══════════════════════════════════════════════════════════════════════════

# Servidor
NODE_ENV=production
PORT=5000

# Base de datos
DB_HOST=localhost
DB_PORT=5432
DB_NAME=itollz_db
DB_USER=itollz_user
DB_PASSWORD=TuPasswordSeguro123!

# O como URL de conexión:
DATABASE_URL=postgresql://itollz_user:TuPasswordSeguro123!@localhost:5432/itollz_db

# JWT Secret (generar uno aleatorio)
JWT_SECRET=tu_secret_super_seguro_aleatorio_123456789

# Otras variables que necesites...
```

```bash
# Guardar: Ctrl+O, Enter, Ctrl+X

# ═══════════════════════════════════════════════════════════════════════════
# EJECUTAR MIGRACIONES (si usas Prisma, Sequelize, etc.)
# ═══════════════════════════════════════════════════════════════════════════

# Con Prisma:
npx prisma migrate deploy
npx prisma generate

# Con Sequelize:
npx sequelize-cli db:migrate

# ═══════════════════════════════════════════════════════════════════════════
# INICIAR EL BACKEND CON PM2
# ═══════════════════════════════════════════════════════════════════════════

# Iniciar la aplicación
pm2 start npm --name "itollz-backend" -- start

# O si tienes un archivo específico:
pm2 start server.js --name "itollz-backend"
pm2 start app.js --name "itollz-backend"
pm2 start index.js --name "itollz-backend"

# Ver que está corriendo
pm2 list

# Ver logs
pm2 logs itollz-backend

# Guardar la configuración para que inicie con el sistema
pm2 save
pm2 startup
# Ejecutar el comando que te muestra pm2 startup
```

### 3.4 Configurar el Frontend

```bash
# ═══════════════════════════════════════════════════════════════════════════
# CONFIGURAR FRONTEND
# ═══════════════════════════════════════════════════════════════════════════

cd /var/www/itollz.com/frontend

# Instalar dependencias
npm install

# Crear archivo .env si es necesario
nano .env
```

**Contenido del archivo `.env` del frontend:**

```env
# ═══════════════════════════════════════════════════════════════════════════
# ARCHIVO .env DEL FRONTEND (React)
# ═══════════════════════════════════════════════════════════════════════════

# En React las variables deben empezar con REACT_APP_
REACT_APP_API_URL=https://itollz.com/api
# O si usas Vite:
VITE_API_URL=https://itollz.com/api
```

```bash
# ═══════════════════════════════════════════════════════════════════════════
# COMPILAR EL FRONTEND
# ═══════════════════════════════════════════════════════════════════════════

# Construir para producción
npm run build

# Esto crea la carpeta 'build' (React) o 'dist' (Vite) con los archivos estáticos

# Verificar que se creó
ls -la build/  # o dist/

# Deberías ver:
# - index.html
# - static/
#   - css/
#   - js/
```

---

## Fase 4: Configurar Nginx

### 4.1 Crear Configuración del Sitio

```bash
# ═══════════════════════════════════════════════════════════════════════════
# CREAR ARCHIVO DE CONFIGURACIÓN
# ═══════════════════════════════════════════════════════════════════════════

sudo nano /etc/nginx/sites-available/itollz.com
```

**Contenido completo del archivo de configuración:**

```nginx
# ═══════════════════════════════════════════════════════════════════════════
# CONFIGURACIÓN NGINX PARA iTollz.com
# /etc/nginx/sites-available/itollz.com
# ═══════════════════════════════════════════════════════════════════════════

# Bloque 1: Servidor HTTP (puerto 80) - Redirige a HTTPS
server {
    listen 80;
    listen [::]:80;
    server_name itollz.com www.itollz.com;
    
    # Redirigir todo el tráfico HTTP a HTTPS
    return 301 https://$server_name$request_uri;
}

# Bloque 2: Servidor HTTPS (puerto 443) - El principal
server {
    listen 443 ssl http2;
    listen [::]:443 ssl http2;
    server_name itollz.com www.itollz.com;
    
    # ───────────────────────────────────────────────────────────────────────
    # SSL - Certificados (se agregarán después con Certbot)
    # ───────────────────────────────────────────────────────────────────────
    # ssl_certificate /etc/letsencrypt/live/itollz.com/fullchain.pem;
    # ssl_certificate_key /etc/letsencrypt/live/itollz.com/privkey.pem;
    
    # ───────────────────────────────────────────────────────────────────────
    # FRONTEND - React
    # ───────────────────────────────────────────────────────────────────────
    root /var/www/itollz.com/frontend/build;
    index index.html;
    
    # Manejo de rutas de React (SPA)
    location / {
        try_files $uri $uri/ /index.html;
    }
    
    # Caché para archivos estáticos
    location ~* \.(js|css|png|jpg|jpeg|gif|ico|svg|woff|woff2|ttf|eot)$ {
        expires 1y;
        add_header Cache-Control "public, immutable";
        access_log off;
    }
    
    # ───────────────────────────────────────────────────────────────────────
    # BACKEND - API
    # ───────────────────────────────────────────────────────────────────────
    location /api {
        proxy_pass http://localhost:5000;
        proxy_http_version 1.1;
        
        # Headers importantes
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        
        # Para WebSockets (si los usas)
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        
        # Timeouts
        proxy_connect_timeout 60s;
        proxy_send_timeout 60s;
        proxy_read_timeout 60s;
    }
    
    # ───────────────────────────────────────────────────────────────────────
    # UPLOADS (si manejas archivos subidos)
    # ───────────────────────────────────────────────────────────────────────
    location /uploads {
        alias /var/www/itollz.com/backend/uploads;
        expires 30d;
        add_header Cache-Control "public";
    }
    
    # ───────────────────────────────────────────────────────────────────────
    # SEGURIDAD
    # ───────────────────────────────────────────────────────────────────────
    server_tokens off;
    
    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header X-XSS-Protection "1; mode=block" always;
    add_header Referrer-Policy "strict-origin-when-cross-origin" always;
    
    # ───────────────────────────────────────────────────────────────────────
    # LOGS
    # ───────────────────────────────────────────────────────────────────────
    access_log /var/log/nginx/itollz.com.access.log;
    error_log /var/log/nginx/itollz.com.error.log;
    
    # ───────────────────────────────────────────────────────────────────────
    # GZIP
    # ───────────────────────────────────────────────────────────────────────
    gzip on;
    gzip_vary on;
    gzip_proxied any;
    gzip_comp_level 6;
    gzip_min_length 1024;
    gzip_types
        text/plain
        text/css
        text/xml
        text/javascript
        application/javascript
        application/json
        application/xml
        application/rss+xml
        image/svg+xml;
}
```

### 4.2 Habilitar el Sitio

```bash
# ═══════════════════════════════════════════════════════════════════════════
# HABILITAR CONFIGURACIÓN
# ═══════════════════════════════════════════════════════════════════════════

# Eliminar el sitio default (opcional)
sudo rm /etc/nginx/sites-enabled/default

# Crear enlace simbólico para habilitar el sitio
sudo ln -s /etc/nginx/sites-available/itollz.com /etc/nginx/sites-enabled/

# Verificar que la configuración es correcta
sudo nginx -t

# Si dice "syntax is ok" y "test is successful", continuar

# Reiniciar Nginx
sudo systemctl restart nginx

# Verificar que está corriendo
sudo systemctl status nginx
```

---

## Fase 5: Configurar SSL (HTTPS)

### 5.1 Opción A: Usar Let's Encrypt (Certbot)

```bash
# ═══════════════════════════════════════════════════════════════════════════
# INSTALAR CERTBOT
# ═══════════════════════════════════════════════════════════════════════════

# Instalar Certbot y el plugin de Nginx
sudo apt install -y certbot python3-certbot-nginx

# Obtener certificado (Certbot configura Nginx automáticamente)
sudo certbot --nginx -d itollz.com -d www.itollz.com

# Seguir las instrucciones:
# 1. Ingresar email
# 2. Aceptar términos
# 3. Opcionalmente compartir email con EFF
# 4. Certbot obtiene el certificado y configura Nginx

# ═══════════════════════════════════════════════════════════════════════════
# RENOVACIÓN AUTOMÁTICA
# ═══════════════════════════════════════════════════════════════════════════

# Certbot crea un timer automático para renovar
sudo systemctl status certbot.timer

# Probar renovación
sudo certbot renew --dry-run
```

### 5.2 Opción B: Usar SSL de Cloudflare

```
Si usas Cloudflare con modo "Full (strict)":

1. En Cloudflare → SSL/TLS → Origin Server
2. Click en "Create Certificate"
3. Generar certificado (válido por 15 años)
4. Copiar el certificado y la clave privada
5. En el servidor:

   sudo nano /etc/ssl/cloudflare/itollz.com.pem
   # Pegar el certificado

   sudo nano /etc/ssl/cloudflare/itollz.com.key
   # Pegar la clave privada

6. En Nginx, usar estas rutas:
   ssl_certificate /etc/ssl/cloudflare/itollz.com.pem;
   ssl_certificate_key /etc/ssl/cloudflare/itollz.com.key;
```

---

## Fase 6: Configurar Cloudflare

### 6.1 Agregar Sitio a Cloudflare

```
1. Crear cuenta en https://cloudflare.com (gratis)

2. Click en "Add a Site"

3. Ingresar: itollz.com

4. Seleccionar plan: Free (gratis)

5. Cloudflare escanea los registros DNS existentes

6. Click en "Continue"
```

### 6.2 Configurar DNS

```
1. En la sección DNS de Cloudflare, agregar/verificar estos registros:

┌──────────┬─────────────┬─────────────────────┬───────────┬──────────┐
│ Tipo     │ Nombre      │ Contenido           │ Proxy     │ TTL      │
├──────────┼─────────────┼─────────────────────┼───────────┼──────────┤
│ A        │ @           │ TU_IP_ELASTICA      │ Proxied   │ Auto     │
│ A        │ www         │ TU_IP_ELASTICA      │ Proxied   │ Auto     │
│ CNAME    │ api         │ itollz.com          │ Proxied   │ Auto     │
└──────────┴─────────────┴─────────────────────┴───────────┴──────────┘

Nota: "@" representa el dominio raíz (itollz.com)
      "Proxied" (nube naranja) = Tráfico pasa por Cloudflare
      "DNS only" (nube gris) = Tráfico va directo al servidor
```

### 6.3 Cambiar Nameservers en el Registrador

```
1. Cloudflare te dará dos nameservers, ejemplo:
   - aria.ns.cloudflare.com
   - bob.ns.cloudflare.com

2. Ir a donde compraste el dominio (Namecheap, GoDaddy, etc.)

3. Buscar la opción "Nameservers" o "DNS"

4. Cambiar a "Custom nameservers"

5. Ingresar los nameservers de Cloudflare

6. Guardar cambios

7. Esperar 24-48 horas (generalmente menos) para que se propaguen
```

### 6.4 Configurar SSL en Cloudflare

```
1. Ir a SSL/TLS → Overview

2. Seleccionar modo de encriptación:
   - "Flexible": Cloudflare→Usuario con HTTPS, Cloudflare→Servidor con HTTP
   - "Full": HTTPS en ambos lados (servidor puede tener certificado self-signed)
   - "Full (strict)": HTTPS en ambos lados (servidor necesita certificado válido)
   
   RECOMENDADO: "Full (strict)" si tienes Let's Encrypt o certificado de Cloudflare

3. Ir a SSL/TLS → Edge Certificates

4. Habilitar:
   - "Always Use HTTPS": ON
   - "Automatic HTTPS Rewrites": ON
   - "Minimum TLS Version": TLS 1.2
```

### 6.5 Configuraciones Adicionales de Cloudflare

```
SPEED → Optimization:
- Auto Minify: HTML, CSS, JS ✓
- Brotli: ON

CACHING → Configuration:
- Browser Cache TTL: 1 month
- Caching Level: Standard

SECURITY → Settings:
- Security Level: Medium
- Challenge Passage: 30 minutes
- Browser Integrity Check: ON

PAGE RULES (opcional):
- Agregar regla para cache de archivos estáticos
```

---

## Fase 7: Verificación Final

### 7.1 Checklist de Verificación

```bash
# ═══════════════════════════════════════════════════════════════════════════
# EN EL SERVIDOR
# ═══════════════════════════════════════════════════════════════════════════

# 1. Verificar que PostgreSQL está corriendo
sudo systemctl status postgresql

# 2. Verificar que el backend está corriendo
pm2 list
pm2 logs itollz-backend --lines 50

# 3. Verificar que Nginx está corriendo
sudo systemctl status nginx
sudo nginx -t

# 4. Verificar puertos en uso
sudo netstat -tlnp | grep -E '80|443|5000|5432'

# Deberías ver algo como:
# tcp  0.0.0.0:80     LISTEN  nginx
# tcp  0.0.0.0:443    LISTEN  nginx
# tcp  127.0.0.1:5000 LISTEN  node
# tcp  127.0.0.1:5432 LISTEN  postgres

# ═══════════════════════════════════════════════════════════════════════════
# DESDE TU NAVEGADOR
# ═══════════════════════════════════════════════════════════════════════════

# 1. Visitar https://itollz.com
# - ¿Carga la página?
# - ¿Tiene candado verde (HTTPS)?

# 2. Visitar https://itollz.com/api (o alguna ruta de tu API)
# - ¿Responde el backend?

# 3. Probar rutas de React
# - ¿Funcionan las rutas como /dashboard, /login?

# ═══════════════════════════════════════════════════════════════════════════
# HERRAMIENTAS ONLINE
# ═══════════════════════════════════════════════════════════════════════════

# 1. SSL Labs - Verificar certificado SSL
# https://www.ssllabs.com/ssltest/analyze.html?d=itollz.com

# 2. DNS Checker - Verificar propagación DNS
# https://dnschecker.org/#A/itollz.com

# 3. PageSpeed Insights - Verificar rendimiento
# https://pagespeed.web.dev/
```

---

# Comandos de Referencia Rápida

## Comandos del Servidor

```bash
# ═══════════════════════════════════════════════════════════════════════════
# CONEXIÓN SSH
# ═══════════════════════════════════════════════════════════════════════════
ssh -i ~/Downloads/itollz-key.pem ubuntu@TU_IP_ELASTICA

# ═══════════════════════════════════════════════════════════════════════════
# NGINX
# ═══════════════════════════════════════════════════════════════════════════
sudo nginx -t                          # Probar configuración
sudo systemctl restart nginx           # Reiniciar
sudo systemctl reload nginx            # Recargar (sin downtime)
sudo systemctl status nginx            # Ver estado
sudo tail -f /var/log/nginx/error.log  # Ver errores en tiempo real
sudo tail -f /var/log/nginx/itollz.com.access.log  # Ver accesos

# ═══════════════════════════════════════════════════════════════════════════
# PM2 (Backend)
# ═══════════════════════════════════════════════════════════════════════════
pm2 list                               # Ver procesos
pm2 logs itollz-backend                # Ver logs
pm2 logs itollz-backend --lines 100    # Ver últimas 100 líneas
pm2 restart itollz-backend             # Reiniciar
pm2 stop itollz-backend                # Detener
pm2 delete itollz-backend              # Eliminar
pm2 monit                              # Monitor en tiempo real
pm2 save                               # Guardar configuración

# ═══════════════════════════════════════════════════════════════════════════
# POSTGRESQL
# ═══════════════════════════════════════════════════════════════════════════
sudo systemctl status postgresql       # Ver estado
sudo systemctl restart postgresql      # Reiniciar
sudo -u postgres psql                  # Conectarse como admin
psql -h localhost -U itollz_user -d itollz_db  # Conectarse como app

# ═══════════════════════════════════════════════════════════════════════════
# CERTBOT (SSL)
# ═══════════════════════════════════════════════════════════════════════════
sudo certbot renew                     # Renovar certificados
sudo certbot renew --dry-run           # Probar renovación
sudo certbot certificates              # Ver certificados instalados

# ═══════════════════════════════════════════════════════════════════════════
# SISTEMA
# ═══════════════════════════════════════════════════════════════════════════
htop                                   # Ver recursos del sistema
df -h                                  # Ver espacio en disco
free -m                                # Ver memoria RAM
sudo reboot                            # Reiniciar servidor
```

## Comandos de Deployment

```bash
# ═══════════════════════════════════════════════════════════════════════════
# ACTUALIZAR CÓDIGO
# ═══════════════════════════════════════════════════════════════════════════

# Backend
cd /var/www/itollz.com/backend
git pull origin main
npm install
pm2 restart itollz-backend

# Frontend
cd /var/www/itollz.com/frontend
git pull origin main
npm install
npm run build
# Nginx sirve automáticamente los nuevos archivos

# ═══════════════════════════════════════════════════════════════════════════
# SCRIPT DE DEPLOYMENT (crear en ~/deploy.sh)
# ═══════════════════════════════════════════════════════════════════════════

#!/bin/bash
echo "=== Actualizando Backend ==="
cd /var/www/itollz.com/backend
git pull origin main
npm install
pm2 restart itollz-backend

echo "=== Actualizando Frontend ==="
cd /var/www/itollz.com/frontend
git pull origin main
npm install
npm run build

echo "=== Deploy completado ==="

# Dar permisos y ejecutar:
chmod +x ~/deploy.sh
~/deploy.sh
```

---

# Troubleshooting

## Problemas Comunes y Soluciones

### 502 Bad Gateway

```bash
# El backend no está corriendo
pm2 list                               # Verificar si está activo
pm2 logs itollz-backend                # Ver errores
pm2 restart itollz-backend             # Reiniciar

# Verificar que el puerto es correcto
# En Nginx: proxy_pass http://localhost:5000
# En Backend: PORT=5000
```

### 403 Forbidden

```bash
# Problema de permisos
sudo chown -R www-data:www-data /var/www/itollz.com
# O
sudo chown -R ubuntu:ubuntu /var/www/itollz.com
sudo chmod -R 755 /var/www/itollz.com
```

### 404 Not Found (en rutas de React)

```bash
# Asegúrate de que Nginx tiene try_files
location / {
    try_files $uri $uri/ /index.html;
}

# Reiniciar Nginx después de cambios
sudo nginx -t && sudo systemctl reload nginx
```

### SSL Certificate Error

```bash
# Verificar que Certbot configuró correctamente
sudo certbot certificates

# Forzar renovación
sudo certbot renew --force-renewal

# Verificar configuración de Nginx
sudo nginx -t
```

### Cannot Connect to Database

```bash
# Verificar que PostgreSQL está corriendo
sudo systemctl status postgresql

# Verificar credenciales en .env
cat /var/www/itollz.com/backend/.env

# Probar conexión manualmente
psql -h localhost -U itollz_user -d itollz_db
```

### Site Not Loading (DNS not propagated)

```bash
# Verificar DNS
nslookup itollz.com
dig itollz.com

# Esperar propagación (24-48h máximo)
# Mientras tanto, probar con IP directa:
http://TU_IP_ELASTICA
```

---

# Resumen Visual del Proceso Completo

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    PROCESO COMPLETO DE DEPLOYMENT                            │
└─────────────────────────────────────────────────────────────────────────────┘

FASE 1: AWS
───────────
□ Crear cuenta AWS
□ Crear instancia EC2 (Ubuntu)
□ Configurar Security Group (puertos 22, 80, 443, 5000)
□ Crear IP Elástica y asociarla
□ Descargar key pair (.pem)

FASE 2: SERVIDOR
────────────────
□ Conectarse por SSH
□ Actualizar sistema (apt update && upgrade)
□ Instalar Node.js (via nvm)
□ Instalar PostgreSQL
□ Instalar Nginx
□ Crear carpetas en /var/www/

FASE 3: PROYECTO
────────────────
□ Clonar/subir código
□ Configurar backend (.env, dependencias)
□ Crear base de datos y usuario
□ Ejecutar migraciones
□ Iniciar backend con PM2
□ Construir frontend (npm run build)

FASE 4: NGINX
─────────────
□ Crear configuración del sitio
□ Habilitar sitio (sites-enabled)
□ Probar configuración (nginx -t)
□ Reiniciar Nginx

FASE 5: SSL
───────────
□ Instalar Certbot
□ Obtener certificado
□ Configurar renovación automática

FASE 6: CLOUDFLARE
──────────────────
□ Agregar sitio
□ Configurar registros DNS
□ Cambiar nameservers en registrador
□ Configurar SSL mode (Full strict)
□ Habilitar optimizaciones

FASE 7: VERIFICACIÓN
────────────────────
□ Probar https://itollz.com
□ Verificar API
□ Verificar rutas de React
□ Probar en SSL Labs
□ Probar en PageSpeed

¡LISTO! 🎉
```

---

**Documento creado:** Enero 2026
**Proyecto:** iTollz.com
**Autor:** Guía de referencia personal

---

# Notas Adicionales

- **Backups:** Configura backups automáticos de PostgreSQL
- **Monitoreo:** Considera usar servicios como UptimeRobot para monitorear uptime
- **Logs:** Revisa los logs regularmente para detectar problemas
- **Actualizaciones:** Mantén el servidor actualizado con parches de seguridad
- **Escalamiento:** Si el tráfico crece, considera usar un balanceador de carga
