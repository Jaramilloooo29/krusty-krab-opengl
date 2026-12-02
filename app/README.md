# Código Fuente — OpenGL / C++

Contiene el proyecto de Visual Studio, los *shaders* GLSL y los activos 3D del entorno.

## Estructura

* `PROYECTO.cpp` — Inicialización de ventana (GLFW/GLEW), carga de modelos/texturas, configuración de buffers (`VAO`/`VBO`/`EBO`), *Game Loop* y lógica de animaciones.
* `Camera.h`, `Shader.h`, `Model.h`, `Mesh.h` — Clases auxiliares para cámara FPS, compilación de *shaders* y renderizado de mallas con Assimp.
* `Shader/` — *Vertex* y *Fragment Shaders* (`lighting.vs/.frag`, `lamp.vs/.frag`, `modelLoading.vs/.frag`, `core.vs/.frag`).
* `Models/` — Archivos `.obj` y `.mtl` separados en `MODELOS_CREADOS/` y `MODELOS_DESCARGADOS/`.
* `images/` — Texturas `.png` en `TEXTURAS_CREADAS/` y `TEXTURAS_DESCARGADAS/`.
* `SOIL2/` y `stb_image.h` — Carga de texturas en memoria.

## Cómo compilar (Windows · Visual Studio)

1. Abre `confinginicial.vcxproj` en Visual Studio (con soporte de escritorio para C++).
2. Verifica que las rutas de inclusión y librerías apunten a tus instalaciones locales de **GLFW**, **GLEW**, **GLM** y **Assimp**.
3. Asegúrate de que `glew32.dll` y `assimp-vc140-mt.dll` estén junto al ejecutable generado.
4. Compila y ejecuta en modo `Release` o `Debug` con `app/` como directorio de trabajo para que se resuelvan las rutas `Shader/`, `Models/` e `images/`.

> Si solo deseas ejecutar la escena sin compilar, descarga el paquete listo para Windows en la sección [Releases](../../../releases).

---

[← Volver al README principal](../README.md)
