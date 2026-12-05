# ⚡ EV Drive Simulator 3D — Web Edition

> **Aviso Importante (Disclaimer):** Este simulador 3D es un proyecto independiente **fan-made** y de código abierto creado con fines educativos y de entretenimiento. **No está afiliado, patrocinado, asociado ni respaldado oficialmente por Tesla, Inc.**  
> Web oficial de Tesla: [https://www.tesla.com](https://www.tesla.com)

---

## 🌐 Jugar Online (Servidor Principal & Respaldo)

Este proyecto utiliza una arquitectura dual para garantizar disponibilidad continua:

| Rol | Plataforma | Enlace | Descripción |
| :--- | :--- | :--- | :--- |
| ▲ **Servidor Principal** | **Vercel** | [vercel](https://ev-drive-simulator-3d.vercel.app) | Despliegue principal de alta velocidad |
| 🛡️ **Servidor de Respaldo** | **GitHub Pages** | [github page](https://anyelo888ra-ux.github.io/ev-drive-simulator-3d/) | Espejo automático por si Vercel cae o está en mantenimiento |

- **Selector de Versiones (`index.html`):** Detecta automáticamente si estás en Vercel o en GitHub Pages y ofrece acceso directo a ambos nodos.
- **Carpeta `versions/`:** Contiene cada lanzamiento en un único archivo HTML autocontenido (`v1.html`, `v2.html`, `v3.html`) con rutas relativas compatibles en ambos servidores.

---

## 📁 Estructura del Repositorio

```text
ev-drive-simulator-3d/
├── index.html              # Selector de versiones + estado Vercel (Principal) / GitHub Pages (Respaldo)
├── README.md               # Documentación del proyecto público
└── versions/
    ├── v3.html             # v3.0 Final Launch (Versión actual estable)
    ├── v2.html             # v2.0 Mega Update
    └── v1.html             # v1.0 Base Simulator

```

---

## ✨ Características de la v3.0 (Final Launch)

* **🚘 8 Vehículos Eléctricos Únicos:**
* *Model 3 Highland*, *Model Y Juniper*, *Cybercab Robotaxi* (sin volante ni pedales), *Cybertruck Cyberbeast*, *Model X Plaid* (puertas *Falcon Wing* animadas), *Model S Plaid* (volante *Yoke*), *Tesla Semi Truck* (asiento central) y *Roadster SpaceX*.


* **🌍 6 Biomas 3D Conectados:**
* *Ciudad Neon* (tráfico IA, peatones y farolas), *Supercharger V4* (recarga ultrarrápida a 250 kW), *Autopista y Playa*, *Desierto de Mojave*, *Bosque y Zona Camper* (fogata y descanso) y *Gigafactory & Pista* (con rampa de salto).


* **📻 Radio FM Digital (15 Emisoras):**
* Dial sintonizable desde `88.1 FM` hasta `108.5 FM` (*Phonk Drift*, *Synthwave 80s*, *Lo-Fi Chill*, *Cyberpunk Bass*, *House Nocturno*, *Rock/Metal EV*, *Retro Arcade*, *Jazz Café*, *Urbano/Trap*, *Ambient Espacial*, *Tropical/Latina*, *Techno Gigafactory*, *Acoustic Camper*, *Traffic/Info EV* y *Night Drive*) con síntesis Web Audio por género.


* **🛞 FSD Real (Full Self-Driving):**
* Perfiles **Chill**, **Standard** y **Mad Max** con adaptación de velocidad, detección de tráfico y radar en tiempo real en la pantalla central.


* **👁️ Sentry Mode 360° Real:**
* Vigilancia de proximidad de vehículos IA y peatones cercanos con alerta visual/sonora y registro de eventos.


* **🤖 Grok / Tesla AI + Multi-LLM Config:**
* Comandos por voz (`V`) o texto para controlar el vehículo y soporte configurable en `localStorage` para **ChatGPT (OpenAI)**, **Google Gemini**, **Groq**, **DeepSeek**, **OpenRouter** o **Modo Local** sin API key.


* **🕹️ Tesla Arcade (4 Minijuegos Jugables):**
* *CyberFlappy*, *Neon Snake EV*, *SpaceX Falcon Lander* y *Neon Dodger EV*.


* **🎁 Tesla Toybox:**
* *Light Show* sincronizado, *Modo Santa Claus* con nieve 3D, *Emissions Testing Mode* y *Sketchpad* táctil.


* **🌐 Multijugador P2P Serverless (3 Servidores Globales):**
* Selector entre 3 nodos de señalización PeerJS, chat en vivo, modo **Subirse al Carro** (*Ride-Along* como pasajero) y **Beta de Llamadas de Voz WebRTC** en cabina.


* **🪙 Economía Persistente en `localStorage`:**
* `+5 Coins/min` activo en la web y `+10 Coins/min` viendo YouTube (*No-Cookie*) dentro de la pantalla del vehículo.



---

## 🎮 Controles Rápidos

| Tecla / Acción | Función |
| --- | --- |
| `W` `A` `S` `D` / Flechas | Acelerar, frenar/reversa y girar |
| `Espacio` | Freno de mano |
| `C` | Cambiar cámara (Interior / Exterior) |
| `T` | Abrir / Cerrar Pantalla Central Tesla OS |
| `P` | Activar / Desactivar FSD Autopilot |
| `V` | Hablar con Grok / Tesla AI |
| `G` | Abrir / Cerrar Alas de Halcón o puertas |
| Ratón / Táctil | Rotar vista libremente en cabina o exterior |
| Gamepad / VR | Soporte para mandos Bluetooth/USB y gafas WebXR |

---

## 🗺️ Próximamente — Hoja de Ruta v3.1 (Coming Soon)

* 🏆 **Sistema de Logros con Persistencia y Hash (`SHA-256`):**
* **"Yes, I'm Real":** Se desbloquea cuando el creador (`c00lkidd_v2ytoficial`) se une a la partida, protegido con login de Discord en `localStorage` y validación anti-fake.
* **"What the hell—what is a bot or AI doing here?":** Detector de entidades IA/bots basado en el análisis literal de sus patrones de movimiento.
* Logros de exploración, carga al 100% en Supercharger, FSD *Mad Max* y multijugador *Ride-Along*.



---

## 🛠️ Despliegue Dual (Vercel Principal + GitHub Pages Respaldo)

1. **Vercel (Principal):** Importa el repositorio en [vercel.com](https://vercel.com) con **Framework Preset: Other** (estático). Cada `push` a `main` actualiza automáticamente el servidor principal.
2. **GitHub Pages (Respaldo):** En **Settings → Pages**, selecciona `Deploy from a branch` → rama `main` y carpeta `/ (root)`. Cada `push` sincroniza el espejo de respaldo al instante.

---

## 📄 Licencia

Desarrollado por **anyelo888ra-ux** bajo licencia **MIT**.
