<p align="center">
  <img src="logo.png" alt="Marcelo Nuñez Gestiones" width="160"/>
</p>

<h1 align="center">⚖️ Marcelo Nuñez Gestiones — Buscador de Infracciones</h1>

<p align="center">
  Aplicación web modular en <strong>Python</strong> para consultar infracciones de tránsito por patente en <strong>13 jurisdicciones de Argentina</strong> (6 con consulta automática asíncrona en paralelo y 7 con acceso directo a portales oficiales), con monitoreo de servidores en tiempo real, caché inteligente y exportación estructurada a JSON.
</p>

<p align="center">
  <a href="https://gestorianunez-multas.streamlit.app" target="_blank">
    <img src="https://img.shields.io/badge/🚀_Consultar_Infracciones_Online-c9a84c?style=for-the-badge&logoColor=0a1124" alt="Consultar Online"/>
  </a>
  <a href="https://wa.me/5491122533325?text=Hola%20Marcelo,%20quiero%20hacer%20una%20consulta." target="_blank">
    <img src="https://img.shields.io/badge/WhatsApp_Directo-22c55e?style=for-the-badge&logo=whatsapp&logoColor=white" alt="WhatsApp"/>
  </a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.10+-3776AB?style=flat-square&logo=python&logoColor=white"/>
  <img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white"/>
  <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white"/>
  <img src="https://img.shields.io/badge/HTTPX-Async-2C5BB4?style=flat-square"/>
  <img src="https://img.shields.io/badge/Linter-Flake8-black?style=flat-square"/>
</p>

---

## 🌐 Acceso a la aplicación

* **Buscador en línea:** 👉 [gestorianunez-multas.streamlit.app](https://gestorianunez-multas.streamlit.app)
* **Bitácora técnica de desarrollo:** Ver [`BITACORA.md`](./BITACORA.md)

---

## ✨ Funcionalidades clave

* **Validación de dominios argentinos:** Soporta patentes formato Mercosur, antiguas y motovehículos (`ABC123`, `AB123CD`, `A123BCD`, `123ABC`).
* **Consultas asíncronas en paralelo:** Ejecución concurrente mediante `asyncio` y `httpx` con reintento automático ante errores de transporte y *timeout* controlado (150 s).
* **Tablero de estado de servidores:** Verifica la disponibilidad de los portales activos (con caché de 120 s) y omite automáticamente los portales caídos para evitar consumo innecesario de captchas.
* **Caché en memoria (TTL 10 minutos):** Evita consultas duplicadas sobre la misma patente y optimiza el saldo del proveedor anti-captcha.
* **Resolución de desafíos anti-bot:** Soporte para **reCAPTCHA v2** y **Cloudflare Turnstile** mediante proveedor configurable (`CapSolver` por defecto), más modo simulacro sin consumo de saldo.
* **Exportación y gestión comercial:** Descarga del reporte completo en formato **JSON** y botón de contacto directo por **WhatsApp** con el resumen prearmado (patente, cantidad de multas y monto total).
* **Panel de administración protegido (`?admin=1`):** Acceso autenticado mediante `hmac.compare_digest` para activar modo simulacro, modo demo, selección individual de portales, omisión de caché e inspección de respuestas crudas.

---

## 🗺️ Cobertura de jurisdicciones (13 portales)

### Consulta automática (6 jurisdicciones)
| Jurisdicción | Conector | Protección / Desafío | Portal oficial |
| :--- | :--- | :--- | :--- |
| **CABA** | `conectores/caba.py` | reCAPTCHA v2 | Integrado |
| **Provincia de Buenos Aires (PBA)** | `conectores/pba.py` | reCAPTCHA v2 | Integrado |
| **Entre Ríos** | `conectores/entre_rios.py` | Cloudflare Turnstile | [Monitoreo Vial Entre Ríos](https://monitoreovialentrerios.info/#/consulta-infracciones) |
| **Avellaneda** | `conectores/avellaneda.py` | Sin CAPTCHA (API JSON) | [Multas MDA](https://multas.mda.gob.ar) |
| **Lomas de Zamora** | `conectores/lomas.py` | Sin CAPTCHA (ASP.NET + PDF) | Integrado |
| **Vicente López** | `conectores/vicente_lopez.py` | Cloudflare Turnstile | Integrado |

### Acceso directo a portales oficiales (7 jurisdicciones)
| Jurisdicción | Protección | Enlace directo |
| :--- | :--- | :--- |
| **Posadas (Misiones)** | Sin CAPTCHA | [Portal Posadas](https://sistema.posadas.gov.ar/mp_sistemas/autogestion/consultarmultadominio) |
| **Rosario** | Sin CAPTCHA | [Portal Rosario](https://www.rosario.gob.ar/gdm/patente.do?accion=ir) |
| **Ezeiza** | reCAPTCHA | [Portal Ezeiza](https://consulta-web.infratrack.com.ar/consultas.php?municipio=ezeiza) |
| **Misiones** | CAPTCHA | [Monitoreo Vial Misiones](https://monitoreovialmisiones.info/#/) |
| **Lanús** | reCAPTCHA | [Lanús Digital](https://tramitesweb.lanus.gob.ar/lanusdigital/mis-dominios) |
| **Córdoba Caminera** | Sin CAPTCHA | [Rentas Córdoba](https://www.rentascordoba.gob.ar/emision/ver-y-pagar/caminera) |
| **Santa Fe** | CAPTCHA Texto | [Juzgado Virtual Santa Fe](https://www.santafe.gov.ar/juzgadovirtual/consultaInfraccion.do?method=BusquedaVehiculo) |

---

## 🏛️ Arquitectura del repositorio

```text
herramientas-gestoria-integral/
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
│   ├── lomas.py                # Conector Lomas de Zamora
│   └── vicente_lopez.py        # Conector Vicente López
├── static/                     # Recursos estáticos de la interfaz web
├── api.py                      # Capa API backend
├── GestoriaF.py                # Interfaz principal en Streamlit, caché y monitoreo
├── BITACORA.md                 # Registro técnico de avances y decisiones
├── requirements.txt            # Dependencias Python
├── .flake8                     # Configuración de linting
└── logo.png                    # Identidad visual
```


👤 Autor y contacto
Horacio Marcelo Nuñez — Mandatario del Automotor Matriculado & Desarrollador Python

GitHub: @MarceloNH-IT

Instagram: @marcelonunezgestiones

WhatsApp: +54 9 11 2253-3325

Email: marcelonunezgestiones@gmail.com

Aviso: La información se obtiene directamente de los portales oficiales de cada jurisdicción y tiene carácter meramente informativo.
