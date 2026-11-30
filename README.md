# OpenGL Solar System

Representación animada del sistema solar hecha en **C++ y OpenGL 3.3** (SDL3 + GLM). Cada planeta orbita alrededor del Sol y rota sobre su propio eje, y los satélites heredan la transformación de su planeta mediante matrices jerárquicas.

## Características

- Sol y los ocho planetas con texturas reales, cada uno con su radio de órbita, velocidad orbital, rotación propia y escala.
- Satélites con transformaciones jerárquicas: la **Luna** alrededor de la Tierra y **Fobos** y **Deimos** alrededor de Marte.
- **Anillos de Saturno** con textura transparente (alpha blending) a partir de una esfera aplanada.
- Fondo de estrellas sobre una esfera gigante vista desde dentro, con rotación lenta.
- Una única malla de esfera reutilizada para todos los cuerpos.
- Shaders GLSL propios, depth test y back-face culling.

> Las distancias, tamaños y velocidades no son reales: están ajustados para que todos los cuerpos y sus movimientos se vean a la vez en pantalla.

## Requisitos

- Windows 10 u 11
- Visual Studio 2022 con el componente *Desarrollo para el escritorio con C++*
- Python 3 (para descargar las librerías)

## Compilar y ejecutar

1. Descargar las librerías externas (SDL3, glad, GLM, SOIL2, assimp…):

   ```powershell
   cd libraries
   python download-libraries.py
   ```

2. Abrir `solar-system/projects/visual-studio-2022/OpenGL example.sln`.
3. Seleccionar `x64` (`Debug` o `Release`) y ejecutar.

Las texturas se cargan desde `shared/assets/` con rutas relativas al directorio del proyecto de Visual Studio, así que conviene lanzarlo desde el propio Visual Studio.

## Estructura

```text
shared/
├── assets/        Texturas de planetas, anillos, estrellas y skybox
└── code/          Ventana SDL3, buffers de color y utilidades OpenGL comunes
solar-system/
├── code/          Scene, Sphere, Cube, Skybox, Texture, Texture_Cube, main.cpp
└── projects/      Solución de Visual Studio 2022
libraries/         Script de descarga de dependencias
```

## Créditos

- Texturas de planetas: [Solar System Scope](https://www.solarsystemscope.com/textures/)
- Modelo de esfera: [melfm/openGL-shading-texture](https://github.com/melfm/openGL-shading-texture/blob/master/Models/sphere.obj)
- Código base de ventana y utilidades OpenGL proporcionado en la asignatura (dominio público).
