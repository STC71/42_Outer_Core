<p align="center">
  <img src="./banner.jpg" alt="🚀 42 Outer Core – sternero – 42 Málaga" width="100%">
</p>

<div align="center">

[![42 School](https://img.shields.io/badge/42-School-000000?style=for-the-badge&logo=42&logoColor=white)](https://www.42malaga.com/)
[![Campus](https://img.shields.io/badge/42-Málaga-00A3E0?style=for-the-badge)](https://www.42malaga.com/)
[![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://docs.python.org/3/)
[![C](https://img.shields.io/badge/C-00599C?style=for-the-badge&logo=c&logoColor=white)](https://en.cppreference.com/w/c)
[![Assembly](https://img.shields.io/badge/Assembly-x86--64-525252?style=for-the-badge)](https://nasm.us/doc/)
[![SQL](https://img.shields.io/badge/SQL-336791?style=for-the-badge&logo=postgresql&logoColor=white)](https://www.postgresql.org/docs/current/tutorial-sql.html)
[![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://docs.docker.com/get-started/)
[![PHP](https://img.shields.io/badge/PHP-8.2-777BB4?style=for-the-badge&logo=php&logoColor=white)](https://www.php.net/)
[![MySQL](https://img.shields.io/badge/MySQL-8.0-4479A1?style=for-the-badge&logo=mysql&logoColor=white)](https://dev.mysql.com/doc/)
[![Machine Learning](https://img.shields.io/badge/Machine_Learning-FF6F00?style=for-the-badge)](https://scikit-learn.org/stable/user_guide.html)
[![Web](https://img.shields.io/badge/Web-HTML%2FCSS%2FJS-1572B6?style=for-the-badge)](https://developer.mozilla.org/es/docs/Web)
[![Mobile](https://img.shields.io/badge/Mobile-Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white)](https://docs.flutter.dev/)
[![Cybersecurity](https://img.shields.io/badge/Cybersecurity-OWASP-111111?style=for-the-badge)](https://owasp.org/www-project-top-ten/)
[![Status](https://img.shields.io/badge/Estado-Activo-green?style=for-the-badge)](#resumen-proyectos)
[![Projects](https://img.shields.io/badge/Proyectos-12%2B-blue?style=for-the-badge)](#resumen-proyectos)

**Colección de proyectos avanzados del currículo Outer Core de 42 School**

[Descripción](#descripcion) · [Resumen](#resumen-proyectos) · [Proyectos](#proyectos) · [Piscines pedagógicas](#piscines-pedagogicas) · [Tecnologías](#tecnologias) · [Configuración](#configuracion) · [Autor](#autor)

</div>

---

<a id="descripcion"></a>

## Descripción

Bienvenido a **42 Outer Core**, una colección de proyectos avanzados desarrollados como parte del trabajo en **42 Málaga**. Este repositorio presenta implementaciones en múltiples dominios:

| Dominio | Enfoque |
|---------|---------|
| 🤖 **Inteligencia Artificial** | Machine Learning, Deep Learning, Data Science |
| 📊 **Piscine Pedago Data Science** | SQL → Warehouse → Viz → EDA → Predicción (módulos 0–4) |
| 🐧 **Unix Kernel** | Assembly, sistemas de bajo nivel |
| 🌐 **Web & Database** | Full-stack development, arquitectura web |
| 📱 **Mobile Development** | Cross-platform apps, Flutter, Dart, Firebase |
| 🔐 **Cybersecurity** | Web security, network security, cryptography, anonymity |
| 🦠 **Virus & Security** | Auto-replicación, metaprogramación |

Cada proyecto está diseñado para empujar los límites del conocimiento técnico, enfatizando **código limpio**, pensamiento algorítmico, documentación didáctica y resolución de problemas del mundo real.

<div align="right">

[⬆️ Volver arriba](#top)

</div>

---


<a id="submodulo-web-database"></a>

### Submódulo Web & Database

El directorio `web_database/` es un **git submodule** ([42_web_database](https://github.com/STC71/42_web_database)). Incluye **Camagru**, **Darkly** y **Matcha**.

```bash
git clone --recurse-submodules https://github.com/STC71/42_Outer_Core.git
# o, si ya clonaste sin submódulos:
git submodule update --init --recursive
```

Documentación del dominio: [README Web & Database](https://github.com/STC71/42_web_database/blob/main/README.md).

<a id="resumen-proyectos"></a>

## 📊 Resumen de proyectos

Vista rápida del estado de cada pieza del Outer Core:

| Proyecto | Dominio | Estado |
|----------|---------|--------|
| [Camagru](./web_database/camagru/) | Web | ✅ 125 % |
| [Darkly](./web_database/darkly/) | Web / Sec | ✅ 125 % |
| [Matcha](./web_database/matcha/) | Web / PostgreSQL | 🚧 En progreso |
| [Dr. Quine](./virus/dr-quine/) | Virus | ✅ 125 % |
| [DSLR](./artificial_intelligence/dslr/) | IA | ✅ 125 % |
| [ft_linear_regression](./artificial_intelligence/ft_linear_regression/) | IA | ✅ 125 % |
| [ft_shield](./virus/ft_shield/) | Virus / Security | ✅ 125 % |
| [libasm](./unix_kernel/libasm/) | Kernel | ✅ 125 % |
| [multilayer-perceptron](./artificial_intelligence/multilayer-perceptron/) | IA | 🚧 En progreso |
| [Piscine Pedago Ciber](./piscine_pedago_ciber/) | Ciber | ✅ 100 % |
| [Piscine Pedago Data Science](./piscine_pedago_data_science/) | Data Science | ✅ 100 % |
| [Piscine Pedago Mobile](./piscine_pedago_mobile/) | Mobile | ✅ 100 % |
| [Snow Crash](./cyber_security/snow-crash/) | Ciber | ✅ 125 % |
| [Woody Woodpacker](./virus/woody-woodpacker/) | Virus | ✅ 125 % |

<div align="right">

[⬆️ Volver arriba](#top)

</div>


<a id="proyectos"></a>

## Proyectos

### 🤖 Inteligencia Artificial

<details open>
<summary>🧮 <b>ft_linear_regression</b> - Fundamentos de Machine Learning</summary>
<br>

Una implementación completa de regresión lineal desde cero, demostrando los fundamentos del aprendizaje automático sin depender de librerías de alto nivel.

**Características:**
- 📊 Entrenamiento del modelo con descenso de gradiente
- 🔮 Sistema de predicción de precios
- 📈 Herramientas de visualización de datos
- 🎯 Métricas de análisis de precisión
- ✅ Suite completa de tests

**Stack Tecnológico:** Python, NumPy, Matplotlib

**Estado:** ✅ Completado

[📂 Ver Proyecto](./artificial_intelligence/ft_linear_regression/)

</details>

---

<details open>
<summary>🏰 <b>DSLR</b> - Data Science × Logistic Regression</summary>
<br>

Clasificador multiclase de Regresión Logística usando estrategia One-vs-All para clasificar estudiantes de Hogwarts en sus casas. Proyecto completo de Data Science con análisis estadístico, visualización y machine learning.

**Características:**
- 📊 **describe.py** - Estadísticas descriptivas sin pandas (mean, std, quartiles)
- 📈 **Visualización de datos** - Histogramas, scatter plots y pair plots
- 🤖 **Regresión Logística One-vs-All** - 4 clasificadores binarios
- 🔄 **Tres algoritmos de Gradient Descent**:
  - Batch GD (obligatorio)
  - Stochastic GD (bonus)
  - Mini-Batch GD (bonus)
- ✅ **99.0% de precisión** (requerido: ≥98%)
- 🎯 **Validación cruzada K-fold** (bonus)
- 🧹 **Preprocesamiento** - Normalización Z-score y manejo de NaN
- 📚 **Documentación exhaustiva**:
  - **MATHS.md** (2700+ líneas) - Teoría matemática completa
  - **PYTHON.md** (1500+ líneas) - Guía de Python específica
  - 80+ videos educativos en español

**Stack Tecnológico:** Python, Matplotlib (csv, pickle, sys - sin numpy/sklearn para algoritmos)

**Documentación:** 📚 [MATHS.md](./artificial_intelligence/dslr/MATHS.md) + [PYTHON.md](./artificial_intelligence/dslr/PYTHON.md) con teoría completa y 80+ videos en español

**Estado:** ✅ Completado (125/100 puntos estimados)

[📂 Ver Proyecto](./artificial_intelligence/dslr/)

</details>

---

<details open>
<summary>🧠 <b>multilayer-perceptron</b> - Deep Learning y Redes Neuronales</summary>
<br>

Red neuronal artificial (Multilayer Perceptron) implementada desde cero para clasificación binaria. Predice diagnósticos de cáncer de mama (maligno/benigno) usando el dataset de Wisconsin Breast Cancer.

**Características:**
- 🧠 **Red neuronal feedforward** - Mínimo 2 capas ocultas
- 🔙 **Backpropagation** - Implementación manual del algoritmo
- 📉 **Gradient Descent** - Optimización de pesos
- 🎲 **Funciones de activación** - Sigmoid, Tanh, ReLU, Softmax
- 📊 **Dataset** - 569 muestras con 30 características
- 📈 **Visualización** - Curvas de Loss y Accuracy (train/validation)
- 🎯 **Métricas** - Binary cross-entropy, precisión
- 🔧 **Configuración flexible** - Arquitectura modular de capas
- ⚙️ **Hiperparámetros** - Learning rate, batch size, epochs ajustables
- 🧹 **Preprocesamiento** - Normalización y división de datos

**Stack Tecnológico:** Python, NumPy, Matplotlib (sin TensorFlow/Keras/PyTorch)

**Conceptos clave:** Feedforward, Backpropagation, Gradient Descent, Activations, Overfitting

**Estado:** 🚧 En progreso

[📂 Ver Proyecto](./artificial_intelligence/multilayer-perceptron/)

</details>

---


<a id="piscines-pedagogicas"></a>

## 📚 Piscines pedagógicas

### 📊 Piscine Pedago Data Science

<details open>
<summary>📊 <b>Piscine Pedago Data Science</b> – De la base de datos al modelo predictivo</summary>
<br>

Recorrido **completo y documentado** (módulos 0 a 4) orientado a compañeros de 42: SQL y Docker, data warehouse, visualización, exploración estadística y clasificación supervisada.

**Flujo didáctico:**

```text
M0  Creation of a DB     →  PostgreSQL, Docker, CSV → tablas
M1  Data Warehouse       →  Limpieza, unificación, deduplicación
M2  Data visualization   →  Gráficos y lectura de distribuciones
M3  The present          →  Histogramas, correlación, escalas, split
M4  The future           →  Métricas, VIF, Tree, KNN, Voting
```

**Características transversales:**
- 📚 **README + guías educativas** (`python.md`, `sql.md`, `docker.md`, …) por ejercicio
- 📐 **Material matemático** (`mates.md`) para los módulos 2, 3 y 4
- 🎨 Documentación orientada a quien **no** parte de conocimientos previos
- 🧪 Scripts `start.sh` y automatización donde aporta
- 🔗 Cada módulo es un **repositorio independiente** (y submódulo del monorepo)

**Módulos y repositorios:**

| Módulo | Tema | Repo |
|--------|------|------|
| **0** | Creation of a DB | [42_data_science_0_creation_db](https://github.com/STC71/42_data_science_0_creation_db) |
| **1** | Data Warehouse | [42_data_science_1_data_warehouse](https://github.com/STC71/42_data_science_1_data_warehouse) |
| **2** | Data visualization | [42_data_science_2_data_viz](https://github.com/STC71/42_data_science_2_data_viz) |
| **3** | The present (EDA) | [42_data_science_3_the_present](https://github.com/STC71/42_data_science_3_the_present) |
| **4** | The future (ML) | [42_data_science_4_the_future](https://github.com/STC71/42_data_science_4_the_future) |

**Stack:** Python, PostgreSQL, Docker, pandas, matplotlib, scikit-learn (según módulo)

**Monorepo:** [42_piscine_pedago_data_science](https://github.com/STC71/42_piscine_pedago_data_science)

**Estado:** ✅ Módulos 0–4 completados

[📂 Ver monorepo](./piscine_pedago_data_science/) · [🌐 Repositorio](https://github.com/STC71/42_piscine_pedago_data_science)

</details>

---

### 🐧 Kernel Unix

<details open>
<summary>⚙️ <b>libasm</b> - Implementación de Librería en Assembly</summary>
<br>

Una librería de bajo nivel que implementa funciones estándar de C en Assembly x86-64, proporcionando conocimientos profundos sobre arquitectura de sistemas y optimización.

**Características:**
- 🔧 Funciones básicas de manipulación de strings (`strlen`, `strcpy`, `strcmp`)
- 📝 Operaciones de I/O (`read`, `write`)
- 💾 Gestión de memoria (`strdup`)
- 🎁 Bonus: Operaciones avanzadas de listas y conversión de bases
- ⚡ Rutinas optimizadas en assembly
- 🧪 Framework completo de testing

**Stack Tecnológico:** Assembly x86-64 (sintaxis Intel), C, Makefile

**Estado:** ✅ Completado

[📂 Ver Proyecto](./unix_kernel/libasm/)

</details>

---

### 🌐 Web & Base de Datos

<details open>
<summary>📸 <b>Camagru</b> - Aplicación Web tipo Instagram</summary>
<br>

Una aplicación web full-stack inspirada en Instagram con captura de fotos desde webcam, edición con stickers y funcionalidades sociales.

**Características Principales:**
- 📸 **Captura desde webcam** con getUserMedia API
- 🎨 **Superposición de stickers** sobre fotos
- 👥 **Sistema completo de autenticación** (registro, login, verificación por email)
- 💬 **Interacción social** (likes y comentarios en tiempo real con AJAX)
- 📤 **Subida de archivos** con validación de seguridad
- 📱 **Diseño responsive** (móvil, tablet, desktop)

**Características BONUS:**
- ✨ Vista previa en vivo de stickers sobre webcam
- ♾️ Scroll infinito con Intersection Observer
- 🎬 Generación de GIFs animados
- 🔗 Compartir en redes sociales

**Stack Tecnológico:** PHP 8.2 (MVC personalizado), MySQL 8.0, JavaScript Vanilla, HTML5/CSS3, Docker

**Arquitectura:** Patrón MVC sin frameworks, PDO para base de datos, AJAX para interactividad

**Documentación:** 📚 [19 README detallados](./web_database/camagru/) explicando cada componente del proyecto + videos educativos en español

**Estado:** ✅ Completado (125/100 puntos estimados)


**Destacado reciente (Outer Core / defensa 125 %):**

- 🌐 **i18n:** español por defecto + EN / PT / DE / FR (selector por banderas)
- 🐳 **Docker “works as is”:** PHP 8.2, GD+JPEG, Imagick (GIF), MySQL, phpMyAdmin
- 🛠️ **Makefile:** `make all`, `make test-full`, `make ext`, `make permissions`
- 🧪 **Evaluación:** `test_auto.sh` (suite) + `test_eval.sh` (guía interactiva tipo hoja de eval)
- 📧 **Notificaciones:** email al autor de la foto **solo al comentar** (preferencia desactivable); no se notifica por like
- 📚 **Documentación por carpetas** + guías `php.md`, `js.md`, `css.md`, `sql.md`, `docker.md` + [app/lang](./web_database/camagru/app/lang/)

**Mapa rápido de documentación:**

| Enlace | Contenido |
|--------|-----------|
| [README Camagru](./web_database/camagru/README.md) | Mapa del proyecto |
| [QUICKSTART](./web_database/camagru/QUICKSTART.md) | Arranque Docker + Mailtrap |
| [COMPLIANCE](./web_database/camagru/COMPLIANCE.md) | Checklist subject / eval |
| [Repo dedicado](https://github.com/STC71/42_camagru) | Historial y commits del proyecto |
| [Web & Database](https://github.com/STC71/42_web_database) | Submódulo dominio web |

[📂 Ver Proyecto](./web_database/camagru/) | [🚀 Guía Rápida](./web_database/camagru/QUICKSTART.md) | [📋 Compliance](./web_database/camagru/COMPLIANCE.md)

</details>

---

<details open>
<summary>🍵 <b>Matcha</b> - Aplicación de citas web</summary>
<br>

Aplicación full-stack Flask y PostgreSQL para descubrir perfiles compatibles, crear matches recíprocos y conversar en tiempo real.

**Características:** perfiles y galería de fotos, sugerencias y filtros, likes/matches, notificaciones, chat, visitas, citas, mapa con consentimiento de ubicación, llamadas WebRTC y OAuth opcional con 42 Intra. Incluye selector de idioma para inglés, español, francés, alemán, portugués, italiano, ucraniano, japonés, coreano y árabe (RTL); las 228 cadenas literales de interfaz pasadas por el traductor están cubiertas en los nueve idiomas destino, aunque algunos estados JavaScript y errores dinámicos del servidor aún pueden mostrarse en inglés.

**Stack:** Python 3.12, Flask, PostgreSQL, Redis, Socket.IO y Docker Compose.

**Documentación y arranque:** [README de Matcha](./web_database/matcha/README.md).

### Ejecutar Matcha localmente

**Requisitos previos**

- Git con soporte para submódulos.
- Docker Engine/Desktop con Docker Compose v2.
- Puertos locales disponibles: `5000` (aplicación), `5432` (PostgreSQL), `6380` (Redis) y `8025` (MailHog).
- Conexión a Internet para descargar imágenes de Docker y recursos externos del navegador.

Node.js/npm no son necesarios para ejecutar Matcha: Tailwind ya se entrega como CSS compilado localmente. Solo hacen falta para reconstruir los estilos tras cambiar plantillas o JavaScript; los pasos están en el [README de Matcha](./web_database/matcha/README.md#-flujo-de-desarrollo-previsto).

Desde una terminal:

```bash
git clone --recurse-submodules https://github.com/STC71/42_Outer_Core.git
cd 42_Outer_Core/web_database/matcha
cp .env.example .env
```

Edita `.env` localmente. Define un secreto para Flask y una contraseña local para PostgreSQL; actualiza `DATABASE_URL` con la misma contraseña y conserva el hostname `db` dentro de Compose. No publiques ni compartas el archivo `.env`.

```bash
openssl rand -hex 32
# Copia el resultado como SECRET_KEY en .env
```

Arranca los servicios y crea los perfiles de demostración:

```bash
docker compose up --build -d
docker compose exec app python -m scripts.seed
```

Abre <http://localhost:5000>. Los correos de verificación y recuperación se pueden consultar en <http://localhost:8025> (MailHog local de desarrollo). Las migraciones se aplican automáticamente en una base nueva; consulta el README de Matcha antes de actualizar una base existente.

**OAuth de 42 Intra es opcional:** para activarlo, registra una aplicación en 42 Intra y configura `FORTYTWO_CLIENT_ID`, `FORTYTWO_CLIENT_SECRET` y `FORTYTWO_REDIRECT_URI` en `.env`; en desarrollo local el callback es `http://localhost:5000/auth/42/callback`. No se requieren credenciales OAuth para registro, login y uso local normal.

Para acceso desde otros equipos de una red local, configura `APP_URL` y el callback OAuth con la dirección accesible del equipo anfitrión, permite el puerto de la aplicación en el firewall y sigue la documentación de Matcha. WebRTC entre redes restrictivas puede requerir un servidor TURN; el STUN de ejemplo no garantiza conectividad universal. No expongas directamente los servicios de desarrollo a Internet.

Para probar audio/vídeo WebRTC entre dos dispositivos, sigue la [guía paso a paso de Matcha](./web_database/matcha/README.md#prueba-real-de-webrtc-entre-dos-dispositivos), incluida la preparación HTTPS, permisos de cámara/micrófono y diagnóstico STUN/TURN.

Comprobaciones automatizadas:

```bash
docker compose run --rm --no-deps app python -m unittest discover -s tests -v
```

</details>

---

<details open>
<summary>🛡️ <b>Darkly</b> - Auditoría de Seguridad Web</summary>
<br>

Proyecto de introducción a ciberseguridad web y OWASP. Audita un sitio web vulnerable para descubrir 14 vulnerabilidades de seguridad comunes.

**Características:**
- 🔍 **14 Vulnerabilidades a descubrir** - OWASP Top 10
- 🎯 **SQL Injection** - Básica y avanzada
- 💉 **Cross-Site Scripting (XSS)** - Reflected y stored
- 📁 **File Inclusion** - Local y remote file inclusion
- 🍪 **Cookie Manipulation** - Session hijacking
- 🌐 **HTTP Header Spoofing** - User-Agent, Referer
- 🔐 **Authentication Bypass** - Weak passwords, brute force
- 📤 **File Upload** - Extension bypass
- 🔀 **Open Redirect** - Phishing vectors
- 📝 **Comprehensive Documentation** - Exploitation steps + prevention

**Bonus:**
- 🎓 5 explicaciones avanzadas con demostración de prevención

**Stack Tecnológico:** Web Security, HTTP, curl, Browser DevTools, Burp Suite

**Documentación:** 📚 [README](./web_database/darkly/README.md) + [Implementation Guide](./web_database/darkly/IMPLEMENTATION_GUIDE.md) con guía paso a paso de explotación

**Estado:** ✅ Completado + bonus (14/14 obligatorias)

[📂 Ver Proyecto](./web_database/darkly/) | [📖 Guía de Implementación](./web_database/darkly/IMPLEMENTATION_GUIDE.md)

</details>

---

### 📱 Desarrollo Móvil

<details open>
<summary>📱 <b>Piscine Pedago Mobile</b> - Desarrollo Cross-platform con Flutter</summary>
<br>

Un viaje intensivo de aprendizaje desde los cimientos de la programación móvil hasta la creación de aplicaciones robustas, conectadas y profesionales utilizando el ecosistema de Flutter y Dart.

**Características:**
- 🧱 **Módulo 00-01**: Cimientos, árboles de widgets y navegación avanzada.
- 📡 **Módulo 02-03**: Conectividad API (Open-Meteo), geolocalización real y visualización de datos con gráficos dinámicos.
- ☁️ **Módulo 04-05**: Ecosistema Firebase (Auth & Firestore), persistencia en la nube y UX/UI avanzada con calendarios interactivos.
- 📱 **Apps Desarrolladas**: Calculadora, Weather App y Advanced Diary App.
- ⚡ **Cross-platform**: Desarrollo único para Android e iOS.

**Stack Tecnológico:** Flutter, Dart, Firebase (Auth, Firestore, Storage), Google Sign-In

**Documentación:** 📚 [README General](./piscine_pedago_mobile/README.md) + [FLUTTER.md](./piscine_pedago_mobile/FLUTTER.md) con teoría completa y [CONFIG.md](./piscine_pedago_mobile/CONFIG.md) para entorno.

**Estado:** ✅ Completado

[📂 Ver Proyecto](./piscine_pedago_mobile/)

</details>

---

### 🔐 Ciberseguridad

<details open>
<summary>❄️ <b>Snow Crash</b> - Introducción a Ciberseguridad</summary>
<br>

Proyecto estilo Capture The Flag (CTF) para descubrir debilidades comunes del sistema desde la base, desarrollando pensamiento lógico para explotar vulnerabilidades sin margen de error.

**Características:**
- 🛡️ **15 niveles incrementales** - Desde level00 hasta level14
- 🔑 **Escalada de privilegios** - Técnicas de exploiting en entornos Linux locales
- 💉 **Command Injection** - Explotación de binarios y scripts vulnerables
- 🧠 **Pensamiento analítico** - Trabajo de recolección de *flags*
- 🔐 **Permisos de Archivos** - Trabajo con ejecutables aislados y comprensión de roles de usuario

**Stack Tecnológico:** Linux, Bash, C, Exploiting (Entorno: Máquina Virtual Linux ISO)

**Estado:** ✅ 125 %

[📂 Ver Proyecto](./cyber_security/snow-crash/)

</details>

---

<details open>
<summary>🔐 <b>Piscine Pedagógico Ciber</b> - Colección de Proyectos de Ciberseguridad</summary>
<br>

Colección de 4 proyectos de la Piscina de Ciberseguridad de 42 School, cubriendo seguridad web, análisis de red, criptografía y anonimato.

#### 🕷️ **01 - Arachnida** (Web Scraping & Metadata)
- **Spider**: Web scraper recursivo para extraer imágenes
- **Scorpion**: Analizador de metadatos EXIF
- **Skills**: Python, HTTP, Beautiful Soup, Pillow

#### 🧅 **02 - ft_onion** (Tor Hidden Service)
- Desplegar servicio web en la red Tor
- Configuración de Nginx + Tor + SSH
- **Skills**: Nginx, Tor, SSH hardening, Docker

#### 🔑 **03 - ft_otp** (Time-based OTP)
- Implementación de TOTP (RFC 6238)
- Sistema de autenticación 2FA
- **Skills**: HMAC, Cryptography, Time synchronization

#### 🔍 **04 - Inquisitor** (ARP Poisoning)
- Ataque Man-in-the-Middle con ARP spoofing
- Interceptación de tráfico FTP
- **Skills**: Network security, libpcap, Packet sniffing

#### 🛡️ **06 - Iron Dome** (Ransomware Detector)
- Daemon multi-hilo en background (>125%)
- Detección de abuso I/O y Entropía de Shannon
- **Skills**: OS Monitoring, System Signals, Heuristics

#### 💉 **08 - Vaccine** (SQLi Scanner)
- Web Scanner y Data Dumper con múltiples exploits (>125%)
- Extracción dinámica Error-based, Union, Time-based
- **Skills**: Web pentesting, SQL Injection vulnerabilities

**Stack Tecnológico:** Python, C/C++, Shell, Tor, Nginx, Docker, libpcap

**Documentación:** 📚 Cada proyecto con README detallado + [README General](./piscine_pedago_ciber/README.md)

**Estado:** ✅ Completado (Todos los proyectos con sus Bonus integrados)

[📂 Ver Proyectos](./piscine_pedago_ciber/)

</details>

---

### 🦠 Virus & Security

<details open>
<summary>🧬 <b>Dr. Quine</b> - Recursión y Auto-replicación</summary>
<br>

Proyecto introductorio al teorema de recursión de Kleene mediante la implementación de quines - programas que se auto-replican imprimiendo su propio código fuente.

**Características:**
- 🔄 **Quines básicos** - Programas que imprimen su propio código
- 🧬 **Auto-replicación controlada** - Propagación con N generaciones
- 🔬 **Fundamentos de malware** - Conceptos de virus informáticos
- 🧠 **Teorema de Kleene** - Recursión y puntos fijos en computación
- 📝 **Implementación triple** - C, Assembly x86-64 y Python (bonus)
- 🎯 **Tres programas**: Colleen (quine básico), Grace (auto-escritura), Sully (replicación N veces)

**Stack Tecnológico:** C, Assembly x86-64 (NASM), Python

**Conceptos clave:** Metaprogramación, auto-replicación, teorema de recursión, puntos fijos

**Estado:** ✅ Completado

[📂 Ver Proyecto](./virus/dr-quine/)

</details>

---

<details open>
<summary>🛡️ <b>ft_shield</b> - Troyano educativo y daemon persistente</summary>
<br>

Proyecto de sistemas y seguridad centrado en empaquetado, ejecución como daemon y
comunicación remota, documentado para trabajar dentro de un entorno controlado.

**Stack Tecnológico:** C, System & Kernel, Network Communication, Daemon Process

**Estado:** ✅ Completado + bonus

[📂 Ver Proyecto](./virus/ft_shield/)

</details>

---

<details open>
<summary>📦 <b>Woody Woodpacker</b> - Inyección de Memoria y Criptografía</summary>
<br>

Desarrollo de un packer/crypter polimórfico que inyecta cargas asíncronas en formato ELF 64-bits utilizando rutinas en lenguaje ensamblador bajo cifrado estático RC4.

**Características:**
- 💉 **Payloads ASM** - Inyección in-memory de virus benignos.
- 🔐 **RC4 Simétrico** - Criptografía profunda desde cero (KSA + PRGA).
- 🧩 **Parser ELF** - Deconstrucción estática de las tripas de un binario en Linux.
- 🧪 **Eval Engine** - Framework exhaustivo de control de límites con 20+ tests en sed/awk.
- 🧠 Documentación teórica absoluta en español de los módulos.

**Stack Tecnológico:** C, Assembly x86-64, Bash

**Conceptos clave:** Packer, Crypter, Code Caves, Syscalls, mmap, PIE obfuscation.

**Estado:** ✅ Completado

[📂 Ver Proyecto](./virus/woody-woodpacker/)

</details>


<div align="right">

[⬆️ Volver arriba](#top)

</div>

<a id="tecnologias"></a>

## Tecnologías

<div align="center">

### Lenguajes
[![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://docs.python.org/es/3/)
[![C](https://img.shields.io/badge/C-A8B9CC?style=for-the-badge&logo=c&logoColor=black)](https://en.cppreference.com/w/c)
[![Assembly](https://img.shields.io/badge/Assembly-654FF0?style=for-the-badge&logo=assemblyscript&logoColor=white)](https://nasm.us/doc/)
[![Bash](https://img.shields.io/badge/Bash-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white)](https://www.gnu.org/software/bash/manual/)
[![PHP](https://img.shields.io/badge/PHP-777BB4?style=for-the-badge&logo=php&logoColor=white)](https://www.php.net/manual/es/)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/es/docs/Web/JavaScript)
[![Dart](https://img.shields.io/badge/Dart-0175C2?style=for-the-badge&logo=dart&logoColor=white)](https://dart.dev/language)
[![HTML](https://img.shields.io/badge/HTML-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org/es/docs/Web/HTML)
[![CSS](https://img.shields.io/badge/CSS-1572B6?style=for-the-badge&logo=css3&logoColor=white)](https://developer.mozilla.org/es/docs/Web/CSS)

### Herramientas & Frameworks
[![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)](https://numpy.org/doc/stable/)
[![pandas](https://img.shields.io/badge/pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)](https://pandas.pydata.org/docs/)
[![Matplotlib](https://img.shields.io/badge/Matplotlib-11557c?style=for-the-badge)](https://matplotlib.org/stable/users/index.html)
[![scikit--learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)](https://scikit-learn.org/stable/user_guide.html)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)](https://www.postgresql.org/docs/current/)
[![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)](https://dev.mysql.com/doc/)
[![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://docs.docker.com/get-started/)
[![Nginx](https://img.shields.io/badge/Nginx-009639?style=for-the-badge&logo=nginx&logoColor=white)](https://nginx.org/en/docs/)
[![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)](https://git-scm.com/book/es/v2)
[![GNU Make](https://img.shields.io/badge/GNU_Make-6D00CC?style=for-the-badge)](https://www.gnu.org/software/make/manual/)
[![Flutter](https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white)](https://docs.flutter.dev/)
[![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=for-the-badge&logo=firebase&logoColor=black)](https://firebase.google.com/docs?hl=es)
[![Android Studio](https://img.shields.io/badge/Android_Studio-3DDC84?style=for-the-badge&logo=android-studio&logoColor=white)](https://developer.android.com/studio?hl=es-419)
[![Open-Meteo](https://img.shields.io/badge/Open--Meteo-Climate-2E7D32?style=for-the-badge)](https://open-meteo.com/en/docs)
[![Google Sign-In](https://img.shields.io/badge/Google_Sign--In-4285F4?style=for-the-badge&logo=google&logoColor=white)](https://firebase.google.com/docs/auth/flutter/federated-auth?hl=es)
[![Vagrant](https://img.shields.io/badge/Vagrant-1868F2?style=for-the-badge&logo=vagrant&logoColor=white)](https://developer.hashicorp.com/vagrant/docs)

### Security & Network
[![OWASP](https://img.shields.io/badge/OWASP-000000?style=for-the-badge&logo=owasp&logoColor=white)](https://owasp.org/www-project-top-ten/)
[![Tor](https://img.shields.io/badge/Tor-7D4698?style=for-the-badge&logo=tor-project&logoColor=white)](https://support.torproject.org/es/)
[![libpcap](https://img.shields.io/badge/libpcap-1679A7?style=for-the-badge)](https://www.tcpdump.org/)
[![curl](https://img.shields.io/badge/curl-073551?style=for-the-badge&logo=curl&logoColor=white)](https://curl.se/docs/)
[![SSH](https://img.shields.io/badge/SSH-222222?style=for-the-badge)](https://www.openssh.com/manual.html)
[![Wireshark](https://img.shields.io/badge/Wireshark-1679A7?style=for-the-badge&logo=wireshark&logoColor=white)](https://www.wireshark.org/docs/)

</div>

<div align="right">

[⬆️ Volver arriba](#top)

</div>

<a id="configuracion"></a>

## Configuración

Cada proyecto contiene sus propias instrucciones de configuración y dependencias. Navega al directorio del proyecto específico y consulta su README individual para información detallada.

### 📦 Trabajando con Git Submodules

Este repositorio utiliza **Git Submodules** para organizar cada proyecto de forma independiente. Cada proyecto (dslr, ft_linear_regression, libasm, camagru) es un repositorio separado que puede clonarse y trabajarse individualmente o como parte de esta colección.

#### 🔽 Clonar el Repositorio Completo

Para obtener todos los proyectos con sus contenidos:

```bash
# Opción 1: Clonar con submódulos (recomendado)
git clone --recursive https://github.com/STC71/42_Outer_Core.git

# Opción 2: Si ya clonaste sin --recursive
git clone https://github.com/STC71/42_Outer_Core.git
cd 42_Outer_Core
git submodule update --init --recursive
```

#### 🔄 Actualizar Submódulos

Para obtener las últimas actualizaciones de todos los proyectos:

```bash
# Actualizar todos los submódulos a sus últimos commits
git submodule update --remote --merge

# Actualizar el repositorio principal y todos los submódulos
git pull --recurse-submodules
```


### 🚀 Publicar la cadena de repos: `update.sh`

El portfolio anida **repositorios Git** (proyecto → tema/piscine → Outer Core). Un solo `git push` en el nivel interno no actualiza los padres.

En la **raíz de este monorepo** tienes:

| Recurso | Rol |
|---------|-----|
| [`update.sh`](./update.sh) | Script bash que publica la cadena **de dentro hacia fuera** (submódulo → padres → repo principal), con confirmaciones y soporte de GitHub CLI (`gh`) |
| [`update.md`](./update.md) | Guía completa: objetivo, conceptos (gitlink `160000`), uso, dry-run, modo `--split-submodule`, casos reales, FAQ y checklist |

**Uso típico** (desde la carpeta del submódulo o del nivel que quieras publicar; ver detalles en la guía):

```bash
# Leer antes la documentación
less update.md   # o abrir update.md en el navegador de GitHub

chmod +x update.sh
./update.sh --help
# Recomendado: simular primero
./update.sh --dry-run
```

No sustituye el flujo manual de `git submodule update`; lo **ordena y documenta** cuando hay que subir cambios en varios remotos encadenados.

#### 📝 Trabajar en un Submódulo

Si quieres hacer cambios en un proyecto específico:

```bash
# 1. Navegar al submódulo
cd artificial_intelligence/dslr

# 2. El submódulo está en "detached HEAD", crear/cambiar a una rama
git checkout main  # o git checkout -b mi-feature

# 3. Hacer cambios y commit normalmente
echo "# Cambio" >> README.md
git add .
git commit -m "Actualización del README"

# 4. Push al repositorio del submódulo
git push origin main

# 5. Volver al repositorio principal y actualizar la referencia
cd ../..
git add artificial_intelligence/dslr
git commit -m "Actualizar submódulo dslr"
git push
```

#### 🎯 Clonar Solo un Proyecto Específico

Si solo necesitas trabajar con un proyecto individual:

```bash
# Clonar directamente el repositorio del proyecto
git clone https://github.com/STC71/42_ft_linear_regression.git
git clone https://github.com/STC71/42_dslr.git
git clone https://github.com/STC71/42_multilayer-perceptron.git
git clone https://github.com/STC71/42_libasm.git
git clone https://github.com/STC71/42_camagru.git
git clone https://github.com/STC71/42_piscine_pedago_mobile.git
git clone https://github.com/STC71/42_dr-quine.git
```

#### ⚠️ Consideraciones Importantes

- Los submódulos **no se actualizan automáticamente** con `git pull` del repositorio principal
- Cada submódulo apunta a un **commit específico**, no a una rama
- Al hacer cambios en un submódulo, necesitas hacer commit **primero en el submódulo** y **luego en el repositorio principal**
- Usa `git status` en el repositorio principal para ver si hay actualizaciones pendientes en los submódulos

#### 📚 Comandos Útiles

```bash
# Ver el estado de todos los submódulos
git submodule status

# Ejecutar un comando en todos los submódulos
git submodule foreach 'git pull origin main'

# Ver diferencias en submódulos
git diff --submodule

# Eliminar un submódulo (si es necesario)
git submodule deinit -f ruta/al/submodulo
git rm -f ruta/al/submodulo
rm -rf .git/modules/ruta/al/submodulo
```

### Requisitos Generales

```bash
# Clonar el repositorio con submódulos
git clone --recursive https://github.com/STC71/42_Outer_Core.git
cd 42_Outer_Core

# Navegar al proyecto específico
cd [categoría]/[nombre_proyecto]

# Seguir las instrucciones del README del proyecto
```

### Enlaces Rápidos a Guías de Configuración

**Inteligencia Artificial:**
- [Configuración ft_linear_regression](./artificial_intelligence/ft_linear_regression/README.md)
- [Configuración DSLR](./artificial_intelligence/dslr/README.md)
- [Configuración multilayer-perceptron](./artificial_intelligence/multilayer-perceptron/README.md)
- [**Piscine Pedago Data Science** (monorepo)](https://github.com/STC71/42_piscine_pedago_data_science)
  - [M0 Creation DB](https://github.com/STC71/42_data_science_0_creation_db)
  - [M1 Warehouse](https://github.com/STC71/42_data_science_1_data_warehouse)
  - [M2 Viz](https://github.com/STC71/42_data_science_2_data_viz)
  - [M3 The present](https://github.com/STC71/42_data_science_3_the_present)
  - [M4 The future](https://github.com/STC71/42_data_science_4_the_future)

**Unix Kernel:**
- [Configuración libasm](./unix_kernel/libasm/README.md)

**Web & Database:**
- [Configuración Camagru (Docker + Manual)](./web_database/camagru/QUICKSTART.md)
- [Configuración Darkly (VM + ISO)](./web_database/darkly/README.md)

**Desarrollo Móvil:**
- [Configuración Piscine Mobile (Flutter/Firebase)](./piscine_pedago_mobile/CONFIG.md)

**Cybersecurity Piscine:**
- [Arachnida (Web Scraping)](./piscine_pedago_ciber/01_arachnida_Web/README.md)
- [ft_onion (Tor)](./piscine_pedago_ciber/02_ft_onion_Web/README.md)
- [ft_otp (TOTP)](./piscine_pedago_ciber/03_ft_otp_OTP/README.md)
- [Inquisitor (ARP)](./piscine_pedago_ciber/04_Inquisitor_Network/README.md)

**Virus & Security:**
- [Configuración Dr. Quine](./virus/dr-quine/README.md)
- [Documentación de ft_shield](./virus/ft_shield/README.md)

<div align="right">

[⬆️ Volver arriba](#top)

</div>


## Objetivos de Aprendizaje

Este repositorio demuestra competencia en:

- **Machine Learning**: Construcción de algoritmos de ML desde cero
- **Programación de Bajo Nivel**: Lenguaje ensamblador y llamadas al sistema
- **Desarrollo Web**: Arquitectura de aplicaciones full-stack
- **Seguridad Informática**: Auto-replicación, malware y teoría de la computación
- **Ingeniería de Software**: Código limpio, testing, documentación
- **Resolución de Problemas**: Pensamiento algorítmico y optimización

<div align="right">

[⬆️ Volver arriba](#top)

</div>

## Documentación

Cada proyecto incluye documentación exhaustiva:

### ft_linear_regression
- ✅ README principal con teoría matemática
- ✅ Documentación de uso y testing
- ✅ Guías de precisión y visualización
- ✅ MATHS.md y PYTHON.md con teoría completa

### DSLR (Documentación Destacada)
- ✅ **MATHS.md (2700+ líneas)** - Fundamentos completos de Regresión Logística
- ✅ **PYTHON.md (1500+ líneas)** - Guía exhaustiva de Python para ML
- ✅ **80+ videos educativos en español** sobre cada concepto
- ✅ Ejemplos numéricos paso a paso (3 estudiantes, 2 features)
- ✅ Derivaciones matemáticas completas (sigmoid, cost, gradient)
- ✅ Código comentado línea por línea sin numpy/sklearn
- ✅ Diagramas de flujo y visualizaciones
- ✅ README técnico con arquitectura One-vs-All

### libasm
- ✅ README técnico con explicaciones de Assembly
- ✅ Documentación de cada función
- ✅ Tests unitarios y de integración

### Piscine Pedago Data Science (Documentación)

- Monorepo y módulos 0–4 con README, guías (`python.md`, `sql.md`, …) y scripts por ejercicio
- Enfoque pedagógico para compañeros de 42
- [Monorepo](https://github.com/STC71/42_piscine_pedago_data_science) · [M4 The future](https://github.com/STC71/42_data_science_4_the_future)

### Camagru (Documentación Destacada)
- ✅ README en raíz del proyecto + **README por subcarpeta** (`app/`, `core/`, `public/`, `config/`, …)
- ✅ Guías tech con ejemplos del código: `php.md`, `js.md`, `css.md`, `sql.md`, `docker.md`
- ✅ i18n documentado en `app/lang/README.md`
- ✅ QUICKSTART, COMPLIANCE, PROJECT_OVERVIEW, SUMMARY, DATABASE_INITIALIZATION
- ✅ Suite `test_auto.sh` y guía de defensa `test_eval.sh`
- ✅ Arquitectura MVC, seguridad (hash, PDO, CSRF, XSS) y bonus (AJAX, preview, GIF)
- ✅ Explicación del **qué / por qué / para qué** de cada capa (documentación didáctica 42)
- ✅ Recursos educativos en español enlazados desde los README de carpeta (vídeos y referencias)


### Piscine Pedago Mobile
- ✅ **README general** con el mapa de los 6 módulos
- ✅ **FLUTTER.md** - Compendio educativo de Flutter y Dart
- ✅ **CONFIG.md** - Guía de configuración de entorno y Firebase
- ✅ Documentación específica para cada uno de los 6 módulos

<div align="right">

[⬆️ Volver arriba](#top)

</div>

## Contribuciones

Este repositorio es parte de mi viaje personal de aprendizaje en 42 School. Aunque actualmente no se aceptan contribuciones, ¡el feedback y las sugerencias siempre son bienvenidos!

<div align="right">

[⬆️ Volver arriba](#top)

</div>

## Licencia

Este proyecto es parte del currículo de 42 Málaga. Por favor, respeta las políticas de integridad académica de la escuela.

<div align="right">

[⬆️ Volver arriba](#top)

</div>

<a id="autor"></a>

## Autor

**sternero**

- 42 Intra: `sternero`
- GitHub: [@STC71](https://github.com/STC71)
<div align="right">

[⬆️ Volver arriba](#top)

</div>

---

<div align="center">

**Hecho con ❤️ en 42 Málaga**

*Última actualización: Octubre 2026 — Proyectos Outer Core al 125 % (piscines 100 %); multilayer-perceptron en progreso; Camagru docs/tests alineados al eval*

</div>
