# Pokésort Solver 🧩⚡

Una aplicación web ultraligera, responsive y sin dependencias externas, diseñada para resolver automáticamente los acertijos de **Pokésort** mediante permutaciones en tiempo real y extracción de datos desde la **PokéAPI**.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-222222?style=for-the-badge&logo=github&logoColor=white)

---

## ✨ Características

* ⚡ **Zero Dependencies**: Desarrollado en HTML5, CSS3 puro y JavaScript Vainilla (ES6+) dentro de un único archivo estático (`index.html`). No requiere *bundlers* (Vite, Webpack) ni *frameworks*.
* 🔍 **Buscador interactivo de Pokémon**: Integración completa con PokéAPI (1025+ especies) con autocompletado, previsualización de sprites oficiales y control de cupo máximo (6 Pokémon).
* ⚙️ **Motor de reglas flexible**:
  * Incluye de fábrica las reglas estándar: **Generación**, **Etapa evolutiva**, **Color**, **Tipos en común/iguales** y la regla especial **SUPERA** (efectividad de tipo principal Gen 6+).
  * **Creador de reglas dinámicas**: Permite añadir comparadores al vuelo para **BST (Total Stats)**, **Altura**, **Peso**, **Grupos Huevo**, **Forma/Silueta** o **Ratio de captura** con operadores (`>`, `<`, `=`, `~`).
* 🚀 **Algoritmo de permutación rápido**: Evalúa y filtra las $6! = 720$ combinaciones posibles en milisegundos directamente en el navegador del usuario.
* 💾 **Caché en `localStorage`**: Almacena localmente las respuestas de la PokéAPI (tipos, color, etapas evolutivas, stats) para acelerar futuras búsquedas y evitar límites de peticiones (*rate limiting*).
* 🎨 **Diseño adaptativo & Tema Oscuro**: Interfaz estilizada en tono oscuro, optimizada tanto para smartphones como para escritorio con soporte para zonas seguras (`viewport-fit=cover`).

---

## 🎮 Guía de uso

1. **Añadir la alineación**: Usa el buscador interactivo para agregar los 6 Pokémon presentes en el puzzle del día.
2. **Definir reglas de tramo**: Selecciona en cada desplegable la norma que aplica a cada enlace (Enlace 1 al Enlace 5).
3. **Crear reglas personalizadas (opcional)**: Si el juego introduce una regla con un parámetro nuevo (ej. *Peso mayor que*), créala en la sección *➕ Crear una regla nueva* para que esté disponible al instante.
4. **Resolver**: Haz clic en **Resolver** para obtener el orden único que satisface las 5 condiciones a la vez, acompañado de los metadatos de cada Pokémon.

---

## 🛠️ Estructura y Tecnologías

* **Frontend**: HTML5, CSS Variables (Dark Theme), Vanilla JS (Async/Await, Fetch API, LocalStorage).
* **Consumo de datos**: [PokéAPI v2 REST](https://pokeapi.co/) (`/pokemon`, `/pokemon-species`, `/evolution-chain`).
* **Sprites**: Repositorio de sprites oficiales de PokéAPI.

---

## 📄 Licencia

Este proyecto es de código abierto y está disponible bajo la licencia [MIT](LICENSE).
