<div align="center">

<img src="assets/banner.svg" alt="Terminal: Alfonso // Ciberseguridad + IA" width="100%">

<br>

![Ciberseguridad](https://img.shields.io/badge/-Ciberseguridad-0a0e14?style=flat-square&labelColor=0a0e14&color=0a0e14)
![IA aplicada](https://img.shields.io/badge/-IA%20aplicada-0a0e14?style=flat-square&logo=python&logoColor=00d1ff)
![Full-stack](https://img.shields.io/badge/-Full--stack-0a0e14?style=flat-square&logo=react&logoColor=00ff9c)
![Homelab](https://img.shields.io/badge/-Homelab-0a0e14?style=flat-square&logo=linux&logoColor=00d1ff)

[![LinkedIn](https://img.shields.io/badge/-LinkedIn-0a0e14?style=flat-square&logo=linkedin&logoColor=00ff9c)](https://www.linkedin.com/in/alfonso-del-alamo-ochoa-5b2b61281)

</div>

<img src="assets/divider.svg" alt="" width="100%">

## 🖥️ `> whoami`

Estudiante de **4.º del Grado en Ciberseguridad e Inteligencia Artificial** en la **Universidad de Málaga**. Me interesa la intersección entre la **ciberseguridad** y el **aprendizaje profundo**, y lo practico con proyectos reales, retos y mi propio laboratorio.
Busco mi **primer empleo (perfil junior)** para aportar desde el primer día y seguir aprendiendo en un equipo.

```text
$ cat perfil.txt
rol        : estudiante -> junior en ciberseguridad / IA
estudios   : Grado en Ciberseguridad e IA (UMA), 4.º curso
enfoque    : defender, medir y automatizar
favoritos  : informática forense | análisis de malware | pentesting
laboratorio: homelab propio (Raspberry Pi + Home Assistant)
idiomas    : ES nativo | EN B2 | FR B1
fuera_del_terminal: deporte de alto nivel (Campeón de España)
```

<img src="assets/divider.svg" alt="" width="100%">

## 🎯 `> favoritos`

| | Área | Dónde lo practico |
|---|---|---|
| 🧬 | **Informática forense** | Mi TFG trata sobre la cadena de custodia y el almacenamiento de evidencias forenses en un entorno post-cuántico |
| 🦠 | **Análisis de malware** | Análisis con CAPEv2, Ghidra, DIE, pefile y VirusTotal |
| 🔓 | **Pentesting** | Auditorías web y de infraestructura en entornos controlados: reconocimiento, explotación y post-explotación |

<img src="assets/divider.svg" alt="" width="100%">

## 📡 `> status --now`

| | En qué estoy |
|---|---|
| 🧪 | **Homelab:** servidor doméstico en **Raspberry Pi 4** con Docker y **Home Assistant** (con un gemelo digital 3D de mi casa) para mejorar mi manejo de redes, montar servicios útiles para mi casa y practicar seguridad defensiva en un entorno controlado |
| 🛠️ | **Asistente de comandos para pentesting** (en desarrollo): autocompletado en zsh que explica cada opción y avisa de requisitos y ruido |
| 🎓 | **TFG:** almacenamiento de **evidencias forenses en un entorno post-cuántico** (cadena de custodia y firma digital post-cuántica) |
| 📈 | **Asistente de trading con dinero ficticio** y precios reales de mercado (Python + Streamlit), para probar decisiones asistidas por IA sin riesgo |
| 🛡️ | **Portfolio** de proyectos de seguridad, IA aplicada y full-stack, publicados aquí con README, demo y tests |

<img src="assets/divider.svg" alt="" width="100%">

## 📂 `> ls ~/proyectos`

### 🔐 [JumeXBiometrics](https://github.com/Viiktor08/JumeXBiometrics) &nbsp;·&nbsp; *colaboración*

> Sistema de **reconocimiento facial** en Python para la asignatura de *Sistemas Biométricos*: encuentra la cara, genera el *template* y permite **inscribir, verificar e identificar** personas.

- **Seguridad:** base de datos protegida con **firma criptográfica**, **modelo de amenazas** documentado (qué ataque para cada defensa y cómo se comprueba) y defensas con tests.
- **Biometría:** **ArcFace** como extractor principal, con umbrales calibrados sobre LFW y evaluación con curvas DET/ROC/CMC.
- **Producto:** CLI y web (**JumeX Lens**), todo en **Docker** y arrancable con un solo comando.

### 📊 [Malackathon 2026: segmentación de clientes de Mercedes-Benz](https://github.com/Viiktor08/Malackathon2026) &nbsp;·&nbsp; *colaboración* &nbsp;·&nbsp; [📈 dashboard](https://viiktor08.github.io/Malackathon2026/outputs/dashboard_segmentos.html)

> Reto de Mercedes-Benz Group Services Madrid en el **III Malackathon (UMA)**: segmentar con aprendizaje no supervisado una base de unos 300.000 registros para que marketing pueda personalizar sus acciones. Equipo Benji, **🥇 1.er puesto**: 4 retos básicos y 3 avanzados en una jornada.

- **Datos y modelo:** de una fila por vehículo a **173.456 clientes**, pipeline de scikit-learn con 28 variables y **K-Means con k = 7** (codo, silhouette, Davies-Bouldin y estabilidad entre semillas).
- **Validación:** comparativa con GMM, Ward y DBSCAN, PCA y **Jackknife** (20 submuestras) con un 99,8 % de clientes que mantienen segmento de media.
- **Entrega:** informe en PDF, dashboard interactivo y tests.

### 🧪 [Formulatex](https://github.com/Alfon2705/Formulatex) &nbsp;·&nbsp; [🌐 demo en vivo](https://formuocr.vercel.app/)

> De una foto de una ecuación (manuscrita o impresa) a **código LaTeX limpio y editable**, con vista previa en tiempo real para comprobar el resultado.

- **IA:** reconocimiento de estructuras complejas (matrices, integrales, símbolos griegos) con la API de Gemini.
- **Frontend:** React + Vite + TypeScript, renderizado con KaTeX y estilos con Tailwind.
- **Despliegue:** publicado en Vercel.

### 🛠️ Asistente de comandos para pentesting &nbsp;·&nbsp; *en desarrollo*

> Herramienta de terminal para **Kali** que no se limita a repetir el `man`: ayuda a **escribir y entender** comandos de herramientas de pentesting. Repositorio privado por ahora.

- **Mientras escribes:** al pulsar Tab en **zsh**, sugiere solo las opciones que tienen sentido con lo ya escrito, explica cada una y propone valores reales del sistema (listas de contraseñas, interfaces de red, scripts instalados).
- **Antes de ejecutar:** explica el comando completo sin lanzarlo y avisa de requisitos (root), opciones incompatibles y nivel de ruido.
- **Catálogo por fases** del pentesting, con herramientas de línea de comandos y de consola (planificado).
- **Diseño:** Python y una ficha YAML por herramienta. No ejecuta ninguna herramienta ni toca objetivos, y está pensado solo para laboratorio propio o con autorización.

<details>
<summary><b>🗂️ Otros trabajos (sin repositorio público)</b></summary>

<br>

- **Análisis SBOM:** co-desarrollo de una plataforma web para gestionar componentes de software a partir de SBOM, con IA para priorizar y analizar vulnerabilidades de forma automatizada.
- **Deep Learning:** evaluación de la capacidad predictiva de redes **LSTM** sobre criptoactivos (datasets de Kaggle), con arquitecturas como Transformers, GANs, CNN y RNN.
- **Pentesting:** auditorías web y de infraestructura **en entornos controlados**: reconocimiento, explotación y post-explotación.
- **Reto Enseña 4.0 2026 (Oracle):** aplicación del Mundial 2026 con herramientas de Oracle.

</details>

<!--
=====================================================================
PROYECTOS FUTUROS (descomenta cuando los empieces, y enlaza el repo)
Quita lo que no vayas a hacer: un roadmap sin cumplir resta.

### 🔎 DetectCI
> Tests automáticos para reglas de detección (Sigma): mide verdaderos y falsos positivos en cada PR.

### 🧱 InjectionLab
> Agente de IA deliberadamente vulnerable + defensas comparadas con la tasa de éxito del ataque. Solo en laboratorio propio.

### 📦 FreshDep
> GitHub Action que avisa de dependencias recién publicadas o con cambios sospechosos (cadena de suministro).
=====================================================================
-->

<img src="assets/divider.svg" alt="" width="100%">

## 🏠 `> homelab`

Servidor doméstico propio sobre una **Raspberry Pi 4** con el que automatizo y monitorizo mi casa. Lo diseño, lo mantengo y lo voy ampliando por mi cuenta.

```text
$ ./homelab --resumen
hardware  : Raspberry Pi 4 · Debian
servicios : Docker Compose (un único proyecto declarativo)
casa      : Home Assistant + gemelo digital 3D
acceso    : VPN mesh (Tailscale), nada expuesto a Internet
copias    : automáticas, cifradas, con verificación de restauración
```

### 🧱 Infraestructura

- **Debian + Docker Compose:** todos los servicios en un único proyecto declarativo, con imágenes **fijadas por digest** para actualizar de forma reproducible y poder volver atrás.
- **Home Assistant** como centro de la casa, actualizado con un procedimiento que incluye copia previa de la configuración y plan de rollback.
- **Acceso remoto sin abrir puertos** con una VPN mesh (**Tailscale**).
- **Endurecimiento:** actualizaciones de seguridad automáticas, rotación de logs, revisión de la superficie de ataque (puertos, tokens, redes, IPv6) y secretos fuera del código.
- **Copias de seguridad** automáticas y cifradas a la nube, con verificación de restauración.
- **Observabilidad:** panel de estado, métricas del sistema, gestor de contenedores y test de velocidad periódico.

### 🔌 Integración de dispositivos

Luces, enchufes y relés de varios fabricantes (Wi-Fi, Zigbee, BLE), mandos IR/RF, TV y sensores de energía y temperatura, unificados en una sola plataforma. Incluye el diagnóstico de problemas reales: IPs que cambian por DHCP, integraciones que dejan de responder o redes con dos subredes.

### 🧊 Gemelo digital 3D de la casa

Visor 3D hecho a medida con **Three.js**, incrustado en el panel de Home Assistant y alimentado con el estado real de los dispositivos.

- La casa modelada por plantas, con mobiliario y objetos, **generada desde datos** (plano en JSON, sin editor 3D).
- **Estado en vivo:** lo encendido brilla y un clic enciende o apaga el dispositivo real.
- **Ciclo día/noche** según la posición real del sol, con sombras, cielo, estrellas y niebla.
- **Vinculación objeto ↔ dispositivo** configurable desde la propia interfaz.
- Animaciones (puertas, ventiladores, luces navideñas) y modo de prueba sin conexión.
- Un único fichero HTML autocontenido, sin dependencias externas en ejecución.

### 🧩 Otras piezas

- **Panel propio** con estética tipo iOS, generado por script a partir de las entidades reales.
- **Inventario de red automático** (script + cron) con detección de dispositivos nuevos.

<img src="assets/divider.svg" alt="" width="100%">

## 🧰 `> stack`

![Python](https://img.shields.io/badge/-Python-0a0e14?style=flat-square&logo=python&logoColor=00ff9c)
![C](https://img.shields.io/badge/-C-0a0e14?style=flat-square&logo=c&logoColor=00d1ff)
![R](https://img.shields.io/badge/-R-0a0e14?style=flat-square&logo=r&logoColor=00ff9c)
![SQL](https://img.shields.io/badge/-SQL-0a0e14?style=flat-square&labelColor=0a0e14&color=0a0e14)
![JavaScript](https://img.shields.io/badge/-JavaScript-0a0e14?style=flat-square&logo=javascript&logoColor=00d1ff)
![TypeScript](https://img.shields.io/badge/-TypeScript-0a0e14?style=flat-square&logo=typescript&logoColor=00ff9c)
![HTML5](https://img.shields.io/badge/-HTML%2FCSS-0a0e14?style=flat-square&logo=html5&logoColor=00d1ff)
![React](https://img.shields.io/badge/-React-0a0e14?style=flat-square&logo=react&logoColor=00ff9c)
![Docker](https://img.shields.io/badge/-Docker-0a0e14?style=flat-square&logo=docker&logoColor=00d1ff)
![Home Assistant](https://img.shields.io/badge/-Home%20Assistant-0a0e14?style=flat-square&logo=homeassistant&logoColor=00ff9c)
![Three.js](https://img.shields.io/badge/-Three.js-0a0e14?style=flat-square&logo=threedotjs&logoColor=00d1ff)
![Git](https://img.shields.io/badge/-Git-0a0e14?style=flat-square&logo=git&logoColor=00ff9c)

```text
redes     : Wireshark · GNS3 · Burp Suite · Snort · Hping3
malware   : CAPEv2 · DIE · Ghidra · VirusTotal · pefile · VirtualBox · VMware
ml / ia   : librerías de ML · LSTM · Transformers · GANs · CNN/RNN
homelab   : Raspberry Pi · Debian · Docker Compose · Home Assistant · Tailscale · Three.js · Bash
```

<img src="assets/divider.svg" alt="" width="100%">

## 🏆 `> logros`

- 🥇 **Deportista de Alto Nivel de la UMA** y **Campeón de España**.
- 🎓 **Premio Ciudad de Málaga 2023** a la excelencia académica (Bachillerato con 10 de media y matrícula de honor).
- 📜 **Certificaciones:** *Generative AI with Diffusion Models* (NVIDIA), Desarrollo con IA, Ciberseguridad y Hacking Ético, Google AI.
- 🥇 **1.er puesto en el III Malackathon 2026** (UMA), reto de Mercedes-Benz. También participé en el **Malackathon 2025**, con una aplicación de apoyo a facultativos de salud mental.
- 🏁 **Reto Enseña 4.0 2026** (Oracle).
- 🎤 **init.g (Málaga) 2026:** asistí y salí con muchos conocimientos nuevos y más ganas de seguir aprendiendo.

<!-- CONTACTO ADICIONAL: si quieres mostrar tu correo públicamente, añade aquí una línea con él. -->

<img src="assets/divider.svg" alt="" width="100%">

<div align="center">

```text
$ echo "Seguro por diseño. Curioso por defecto."
Seguro por diseño. Curioso por defecto.
```

</div>
