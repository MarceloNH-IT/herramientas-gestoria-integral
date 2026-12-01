<p align="center">
  <img src="logo.png" alt="Marcelo Nuñez Gestiones" width="340"/>
</p>

<h1 align="center">⚖️ Marcelo Nuñez Gestiones — Buscador de Infracciones</h1>

<p align="center">
  Aplicación web modular en <strong>Python</strong> para consultar infracciones de tránsito por patente en <strong>13 jurisdicciones de Argentina</strong> (5 con consulta automática asíncrona en paralelo y 8 con acceso directo a portales oficiales), con monitoreo de servidores en tiempo real, lectura automatizada de comprobantes PDF, caché inteligente y exportación estructurada a JSON.
</p>

<p align="center">
  <a href="[https://gestorianunez-multas.streamlit.app](https://gestorianunez-multas.streamlit.app)" target="_blank">
    <img src="[https://img.shields.io/badge/](https://img.shields.io/badge/)🚀_Consultar_Infracciones_Online-c9a84c?style=for-the-badge&logoColor=0a1124" alt="Consultar Online"/>
  </a>
  <a href="[https://wa.me/5491122533325?text=Hola%20Marcelo,%20quiero%20hacer%20una%20consulta](https://wa.me/5491122533325?text=Hola%20Marcelo,%20quiero%20hacer%20una%20consulta)." target="_blank">
    <img src="[https://img.shields.io/badge/WhatsApp_Directo-22c55e?style=for-the-badge&logo=whatsapp&logoColor=white](https://img.shields.io/badge/WhatsApp_Directo-22c55e?style=for-the-badge&logo=whatsapp&logoColor=white)" alt="WhatsApp"/>
  </a>
</p>

<p align="center">
  <img src="[https://img.shields.io/badge/Python-3.10+-3776AB?style=flat-square&logo=python&logoColor=white](https://img.shields.io/badge/Python-3.10+-3776AB?style=flat-square&logo=python&logoColor=white)"/>
  <img src="[https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)"/>
  <img src="[https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)"/>
  <img src="[https://img.shields.io/badge/HTTPX-Async-2C5BB4?style=flat-square](https://img.shields.io/badge/HTTPX-Async-2C5BB4?style=flat-square)"/>
  <img src="[https://img.shields.io/badge/Linter-Flake8-black?style=flat-square](https://img.shields.io/badge/Linter-Flake8-black?style=flat-square)"/>
</p>

---

## 🌐 Acceso a la aplicación

- **Buscador en línea:** 👉 [gestorianunez-multas.streamlit.app](https://gestorianunez-multas.streamlit.app)
- **Bitácora técnica de desarrollo:** Ver [`BITACORA.md`](./BITACORA.md)

---

## ✨ Funcionalidades clave

- **Validación de dominios argentinos:** Soporta patentes formato Mercosur, antiguas y motovehículos (`ABC123`, `AB123CD`, `A123BCD`, `123ABC`).
- **Consultas asíncronas en paralelo:** Ejecución concurrente mediante `asyncio` y `httpx` con reintento automático ante errores de transporte o demoras y *timeout* controlado (150 s).
- **Tablero de estado de servidores:** Verifica la disponibilidad de los portales activos (con caché de 120 s) y omite automáticamente los portales con fallos internos para evitar consumo innecesario de captchas.
- **Caché en memoria (TTL 10 minutos):** Evita consultas duplicadas sobre la misma patente y optimiza el saldo del proveedor anti-captcha.
- **Resolución de desafíos anti-bot:** Soporte para **reCAPTCHA v2** y **Cloudflare Turnstile** mediante proveedor configurable (`CapSolver` por defecto), más modo simulacro sin consumo de saldo.
- **Lectura de comprobantes PDF:** Extracción automática del importe neto a pagar en flujos multipaso ASP.NET (Lomas de Zamora).
- **Exportación y gestión comercial:** Descarga del reporte completo en formato **JSON** y botón de contacto directo por **WhatsApp** con el resumen prearmado (patente, cantidad de multas y monto total).
- **Panel de administración protegido (`?admin=1`):** Acceso autenticado mediante `hmac.compare_digest` para activar modo simulacro, modo demo, selección individual de portales, omisión de caché e inspección de respuestas crudas.

---

## 🗺️ Cobertura de jurisdicciones (13 portales)

### Consulta automática (5 jurisdicciones activas)
| Jurisdicción | Conector | Protección / Desafío | Portal oficial |
| :--- | :--- | :--- | :--- |
| **CABA** | `conectores/caba.py` | reCAPTCHA v2 | Integrado |
| **Provincia de Buenos Aires (PBA)** | `conectores/pba.py` | reCAPTCHA v2 | Integrado |
| **Entre Ríos** | `conectores/entre_rios.py` | Cloudflare Turnstile | [Monitoreo Vial Entre Ríos](https://monitoreovialentrerios.info/#/consulta-infracciones) |
| **Avellaneda** | `conectores/avellaneda.py` | Sin CAPTCHA (API JSON) | [Multas MDA](https://multas.mda.gob.ar) |
| **Lomas de Zamora** | `conectores/lomas.py` | Sin CAPTCHA (ASP.NET + PDF) | Integrado |

### Acceso directo a portales oficiales (8 jurisdicciones)
| Jurisdicción | Protección | Enlace directo | Notas |
| :--- | :--- | :--- | :--- |
| **Vicente López** | Cloudflare Turnstile | [Portal Vicente López](https://infracciones.vicentelopez.gov.ar/causas-vecino) | Conector en `conectores/vicente_lopez.py` (pausado por config) |
| **Posadas (Misiones)** | Sin CAPTCHA | [Portal Posadas](https://sistema.posadas.gov.ar/mp_sistemas/autogestion/consultarmultadominio) | Consulta manual |
| **Rosario** | Sin CAPTCHA | [Portal Rosario](https://www.rosario.gob.ar/gdm/patente.do?accion=ir) | Consulta manual |
| **Ezeiza** | reCAPTCHA | [Portal Ezeiza](https://consulta-web.infratrack.com.ar/consultas.php?municipio=ezeiza) | Consulta manual |
| **Misiones** | CAPTCHA | [Monitoreo Vial Misiones](https://monitoreovialmisiones.info/#/) | Consulta manual |
| **Lanús** | reCAPTCHA | [Lanús Digital](https://tramitesweb.lanus.gob.ar/lanusdigital/mis-dominios) | Consulta manual |
| **Córdoba Caminera** | Sin CAPTCHA | [Rentas Córdoba](https://www.rentascordoba.gob.ar/emision/ver-y-pagar/caminera) | Consulta manual |
| **Santa Fe** | CAPTCHA Texto | [Juzgado Virtual Santa Fe](https://www.santafe.gov.ar/juzgadovirtual/consultaInfraccion.do?method=BusquedaVehiculo) | Consulta manual |

---

## 🏛️ Arquitectura del repositorio

<pre><code>herramientas-gestoria-integral/
├── .streamlit/                 # Configuración de tema y navegador para Streamlit
├── core/
│   ├── modelos.py              # Dataclasses de dominio, estados y excepciones tipadas
│   ├── captcha.py              # Cliente asíncrono anti-captcha + SolverSimulacro
│   └── parser.py               # Normalización, parseo HTML/JSON y zona horaria (TZ_AR)
├── conectores/
│   ├── base.py                 # Cliente HTTP asíncrono (httpx) y utilidades comunes
│   ├── caba.py                 # Conector CABA
│   ├── pba.py                  # Conector PBA
│   ├── entre_rios.py           # Conector Entre Ríos
│   ├── avellaneda.py           # Conector Avellaneda
│   ├── lomas.py                # Conector Lomas de Zamora (ASP.NET + PDF)
│   └── vicente_lopez.py        # Conector Vicente López (desacoplado / pausado)
├── static/                     # Recursos estáticos de la interfaz web
├── api.py                      # Capa API backend
├── GestoriaF.py                # Interfaz principal en Streamlit, caché y monitoreo
├── BITACORA.md                 # Registro técnico de avances y decisiones
├── requirements.txt            # Dependencias Python
├── .flake8                     # Configuración de linting
└── logo.png                    # Identidad visual</code></pre>

---

## ⚙️ Instalación y configuración local

**1. Clonar e instalar dependencias**
<pre><code>git clone [https://github.com/MarceloNH-IT/herramientas-gestoria-integral.git](https://github.com/MarceloNH-IT/herramientas-gestoria-integral.git)
cd herramientas-gestoria-integral

py -m pip install -r requirements.txt</code></pre>

**2. Configurar secretos / variables de entorno (`.streamlit/secrets.toml`)**
<pre><code># Proveedor de resolución de captchas (por defecto: "capsolver")
CAPTCHA_PROVIDER = "capsolver"
CAPSOLVER_API_KEY = "tu_api_key_aqui"

# Contraseña para habilitar el panel de administración (?admin=1)
ADMIN_PASSWORD = "tu_password_seguro"

# Portales automáticos activos (los restantes quedan como acceso directo)
PORTALES_ACTIVOS = "CABA,PBA,Entre Ríos,Avellaneda,Lomas de Zamora"

# Opcional: sobreescribir sitekeys de captchas
# SITEKEY_CABA = ""
# SITEKEY_PBA = ""
# SITEKEY_ENTRERIOS = ""
# SITEKEY_VL = ""</code></pre>

**3. Ejecutar la aplicación**
<pre><code>py -m streamlit run GestoriaF.py</code></pre>

---

## 👤 Autor y contacto

**Horacio Marcelo Nuñez** — Mandatario del Automotor Matriculado & Desarrollador Python  
- **GitHub:** [@MarceloNH-IT](https://github.com/MarceloNH-IT)
- **Instagram:** [@marcelonunezgestiones](https://instagram.com/marcelonunezgestiones)
- **WhatsApp:** [+54 9 11 2253-3325](https://wa.me/5491122533325)
- **Email:** marcelonunezgestiones@gmail.com

> *Aviso: La información se obtiene directamente de los portales oficiales de cada jurisdicción y tiene carácter meramente informativo.*
