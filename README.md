## $\color{#0969DA}{\textsf{\textbf{Audiencia: Todo público (seguidores del canal y autodidactas)}}}$ $\color{#0969DA}{\textsf{\textbf{ e instructores programadores que busquen material didáctico de apoyo.}}}$
## $\color{#0969DA}{\textsf{\textbf{ e instructores programadores que busquen material didáctico de apoyo.}}}$
# Licencia Creative Commons Atribución-CompartirIgual 4.0 Internacional (CC BY-SA 4.0)

Copyright (c) 2026 CreaAvatar

Este repositorio (incluyendo guías PDF, archivos editables de LibreOffice, modelos y avatares) se distribuye bajo la licencia Creative Commons Atribución-CompartirIgual 4.0 Internacional.

Usted es libre de:
- **Compartir:** copiar y redistribuir el material en cualquier medio o formato.
- **Adaptar:** remezclar, transformar y construir a partir del material para cualquier propósito.

Bajo los siguientes términos:
- **Atribución:** Debe dar crédito de manera adecuada al proyecto CreaAvatar, brindar un enlace a la licencia e indicar si se han realizado cambios.
- **CompartirIgual:** Si remezcla, transforma o crea a partir del material, debe distribuir su contribución bajo la misma licencia del original.

Texto legal completo: https://creativecommons.org
---

## Definición de Avatar

Un **avatar** es una **representación gráfica o virtual de una persona o usuario dentro de un entorno digital**, como un videojuego, una red social, una plataforma de realidad virtual o un canal de transmisión en vivo.

### Características principales
* **Identidad visual:** Funciona como la presencia o "rostro" del usuario ante una audiencia sin necesidad de mostrar su identidad física real.
* **Formatos variados:** Abarca desde una imagen estática en **2D** (como una foto de perfil o ilustración) hasta un **modelo tridimensional (3D) articulado** capaz de imitar movimientos y expresiones faciales en tiempo real.
* **Origen del término:** Proviene del sánscrito *avatāra* ("descenso" o encarnación). En la informática y los videojuegos se popularizó entre las décadas de 1980 y 1990 para nombrar al cuerpo virtual que controla un usuario dentro de mundos digitales.

## ¿Qué es un formato y qué relación tiene con un Avatar?

Un **formato** (o formato de archivo) es **el estándar técnico o la estructura en la que una computadora guarda, organiza y lee la información digital**, identificable casi siempre por la extensión al final del nombre del archivo (como `.jpg`, `.mp4` o `.vrm`).

### Relación con un Avatar
Un avatar necesita "vivir" dentro de un archivo digital para que los programas puedan abrirlo, mostrarlo y animarlo. El formato define **qué puede hacer tu avatar y en qué programas es compatible**:

* **Avatares 2D (estáticos o animados):** Usan formatos de imagen como **`.png`** (ideal porque conserva el fondo transparente) o **`.gif`** (para animaciones cortas). Solo almacenan píxeles planos.
* **Avatares 3D genéricos:** Usan formatos tridimensionales como **`.fbx`**, **`.obj`** o **`.glb`**. Estos archivos guardan la malla 3D (la forma), las texturas (los colores) y, en algunos casos, el esqueleto interno para moverse.
* **Avatares 3D para VTubing:** Usan el formato **`.vrm`**. Es un estándar especializado para personajes humanoides que, además del modelo 3D y el esqueleto, incluye **expresiones faciales preprogramadas** (parpadeo, movimiento de boca al hablar, emociones) y reglas físicas (movimiento del cabello o la ropa) para animarse en tiempo real con una cámara web.

**En resumen:** El avatar es el personaje que diseñas, y el formato es el "envase" tecnológico que le permite cobrar vida en pantalla.

## **VRoid Studio**
**VRoid Studio** es un programa gratuito de **Pixiv** para crear personajes humanoides en 3D estilo anime sin tener que modelar desde cero en herramientas tradicionales como Blender. Te permite armar, pintar y ajustar un avatar en tiempo real y exportarlo en formato **VRM** para llevarlo a apps de VTubing, juegos o motores 3D.

### Qué puedes hacer en él
* **Rostro y cuerpo con controles:** Ajustas proporciones, ojos, nariz, expresiones y vocales (lip-sync), además de pintar texturas directamente sobre el modelo o en UV.
* **Cabello 3D por trazos:** Creas mechones con rebote y físicas dinámicas para que se muevan de forma natural.
* **Ropa y accesorios:** Combinas plantillas, superpones capas y agregas detalles rápidos (como lentes u orejas), o importas recursos de la comunidad (por ejemplo en Booth).
* **Exportación e integración:** Guarda en **VRM** (con opciones para reducir materiales/polígonos) y se conecta con **VRoid Hub** para gestionar permisos y compartir.

### Plataformas y requisitos base
* **Disponible en:** Windows, macOS, Steam y iPad (iPadOS 15+ en modelos compatibles).
* **Requisitos típicos en PC (64 bits):** Windows 10/11, Intel Core i5 de 6.ª gen o AMD Ryzen 5 de 3.ª gen (o superior), 8 GB de RAM, gráficos Intel Iris 540+ y 10 GB de espacio.

### Limitaciones habituales
* Brilla en estética anime/VTuber; para geometría compleja, retopología fina o *rigging* fuera del estándar VRM suele requerir un paso posterior en Blender o Unity.
* Al exportar, conviene revisar el *clipping* de ropa y el peso de materiales según el destino (por ejemplo, *tracking* en vivo vs. mundos sociales).
## **XR Animator**
**XR Animator** es una aplicación gratuita y de código abierto de **captura de movimiento (mocap) impulsada por inteligencia artificial** que permite animar avatares 3D (como los creados en VRoid Studio) en tiempo real usando únicamente una cámara web estándar, un video o una imagen.

### Características principales
* **Seguimiento completo con una sola cámara:** Utiliza modelos de aprendizaje automático (como Google MediaPipe) para rastrear rostro, manos y cuerpo completo sin necesidad de trajes especiales ni sensores externos. Puedes elegir rastrear solo el torso/rostro (ideal para grabar sentado) o el cuerpo entero.
* **Compatibilidad con avatares:** Soporta modelos en formato **VRM** y **MMD**, además de contar con expresiones faciales detalladas (compatibles con los 52 *blendshapes* de ARKit).
* **Integración para grabación y streaming:** Permite usar fondo transparente o pantalla verde (*chroma key*) para superponer tu avatar directamente en programas como **OBS Studio**. También soporta el **protocolo VMC** para enviar los datos de movimiento en vivo a otras aplicaciones o motores como Blender, Unity, Unreal Engine, VSeeFace o Warudo.
* **Exportación de animaciones:** Puedes grabar tus movimientos y exportarlos en formatos estándar como **VMD, BVH, glTF o VRMA** para reutilizarlos en otros proyectos 3D.

### Disponibilidad y requisitos
* **Plataformas:** Tiene una [versión web oficial en AnimeTheme](https://animetheme.com) que corre directo en el navegador y aplicaciones descargables desde el [repositorio de ButzYung en GitHub](https://github.com) para **Windows, Linux, macOS y Android**.
* **Rendimiento:** Funciona con requisitos moderados; en laptops con doble tarjeta gráfica (integrada y dedicada), conviene forzar el uso de la GPU dedicada para mantener una tasa de cuadros fluida.

### Limitaciones a considerar
* Al depender de la visión por computadora de una sola cámara, requiere **buena iluminación y un fondo despejado**.
* Si cruzas los brazos o una extremidad tapa a otra, el rastreo puede perder precisión temporalmente.

## **VRoid Studio** y **XR Animator**
**VRoid Studio** y **XR Animator** son herramientas complementarias que forman un flujo de trabajo completo para crear y dar vida a un avatar 3D, conectadas entre sí mediante el formato de archivo estándar **VRM**.

Mientras que VRoid Studio funciona como el "taller" donde diseñas y construyes el personaje estático, XR Animator actúa como el "estudio de captura" que lo mueve en tiempo real frente a tu cámara.

### El flujo de trabajo entre ambos programas
1. **Creación (VRoid Studio):** Diseñas la apariencia de tu avatar (rostro, cabello, ropa) y lo exportas como un archivo `.vrm`. Este archivo ya incluye el esqueleto interno (*rigging*), las expresiones faciales (*blendshapes*) y las físicas del cabello.
2. **Importación (XR Animator):** Abres XR Animator y cargas directamente ese archivo `.vrm`. Como ambos programas siguen el estándar VRM, XR Animator reconoce automáticamente las articulaciones, los ojos y la boca del personaje sin que tengas que configurarlos manualmente.
3. **Animación en tiempo real (XR Animator):** Enciendes tu cámara web y la inteligencia artificial de XR Animator detecta tus gestos, parpadeos, movimiento de labios y postura, transfiriendo esos datos al esqueleto del modelo de VRoid en vivo.
4. **Salida o grabación (Opcional):** Desde XR Animator puedes enviar ese avatar ya animado a **OBS Studio** (con fondo transparente) para grabar videos o hacer directos, o exportar la animación grabada en formatos como `.vrma`, `.bvh` o `.gltf`.

### Resumen de sus roles

| **Aspecto** | **VRoid Studio** | **XR Animator** |
|---|---|---|
| **Función principal** | Modelado y diseño de personajes 3D. | Captura de movimiento (*mocap*) y animación en vivo. |
| **Entrada** | Parámetros visuales, pinceles y plantillas. | Cámara web, videos o archivos de audio/movimiento. |
| **Salida principal** | Archivo de avatar **`.vrm`**. | Video en tiempo real (para OBS), señal VMC o archivos de animación. |
| **¿Se puede usar solo?** | Sí, para exportar modelos a juegos o motores 3D. | Sí, incluye avatares predeterminados si no tienes uno propio. |
