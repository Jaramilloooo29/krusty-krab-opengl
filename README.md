# Krusty Krab 3D — Escena Interactiva en OpenGL

Recreación tridimensional interactiva inspirada en el **Crustáceo Cascarudo**, desarrollada en **C++ y OpenGL moderno**. Incluye modelado propio vértice por vértice (VAO/VBO/EBO), carga de modelos `.obj` con Assimp, texturizado UV, iluminación Phong multicapa (direccional, puntual dinámica y *spotlight*) y animaciones controlables en tiempo real.

> **UNAM · Facultad de Ingeniería** — Laboratorio de Computación Gráfica e Interacción Humano-Computadora (6590), Grupo 4 · Semestre 2026-2.

---

## Capturas del proyecto

![Fachada del Crustáceo Cascarudo](media/fachada.png)

| Interior y mobiliario | Animación jerárquica (Plankton) | Entorno submarino y animaciones |
| :---: | :---: | :---: |
| ![Interior del restaurante](media/interior.png) | ![Animación de Plankton](media/plankton.png) | ![Medusas y bus](media/medusas-bus.png) |

---

## Recursos

| Recurso | Enlace |
| :--- | :--- |
| **Video demostrativo** | [Ver explicación y recorrido en Google Drive](https://drive.google.com/file/d/1rGoWlV8qBjKrOUPOdYiMFWbiyhEz-wVK/view) |
| **Ejecutable (Windows 64-bit)** | [Descargar desde Releases](../../releases) |
| **Documentación técnica** | [`docs/documentacion-proyecto-final.pdf`](docs/documentacion-proyecto-final.pdf) |
| **Código fuente y compilación** | [`app/README.md`](app/README.md) |

---

## Características técnicas

* **Geometría propia por código:** Caja, parrilla, estante, soda, caja de cartón, baúl y caja registradora definidos manualmente con arreglos de vértices, normales, coordenadas UV e índices (`VAO`, `VBO`, `EBO`).
* **Modelos externos (`.obj`/`.mtl`):** Estructura del restaurante, mobiliario, señalización y personajes integrados mediante `Assimp` (`Model.h` / `Mesh.h`).
* **Iluminación con Shaders GLSL:** Modelo de Phong con luz direccional ambiental, luz puntual móvil con cambio de color y *spotlight* acoplada a la cámara.
* **Animaciones por código:**
  * *Sencillas:* Apertura simétrica de puertas principales e interiores, flotación senoidal de Amigo Burbuja y desplazamiento del bus.
  * *Complejas:* Máquina de estados jerárquica de Plankton (cuerpo, brazos, piernas y ceja) y nado orgánico de medusas con deformación de cuerpo y rotación de tentáculos.

---

## Controles

| Tecla / Entrada | Acción |
| :--- | :--- |
| `W` `A` `S` `D` o Flechas | Mover la cámara libre por la escena |
| `Mouse` | Rotar la orientación de la vista |
| `SPACE` | Activar / desactivar la luz puntual dinámica |
| `T` / `G` · `Y` / `H` · `U` / `J` | Mover la luz puntual en los ejes `X`, `Y`, `Z` |
| `Z` | Activar / pausar animación compleja de **Plankton** |
| `X` | Activar / pausar animación compleja de **Medusas** |
| `C` | Abrir / cerrar **puertas interiores** |
| `V` | Abrir / cerrar **puertas principales** |
| `B` | Activar / pausar animación de **Amigo Burbuja** |
| `N` | Activar / pausar animación del **Bus** |
| `ESC` | Cerrar la aplicación |

---

## Stack tecnológico

`C++` · `OpenGL` · `GLSL` · `GLFW` · `GLEW` · `GLM` · `Assimp` · `stb_image` / `SOIL2` · `Blender` (mapeo UV)

---

## Autores

* **Alejandro Rodríguez Jaramillo** — `320199866`
* **Luis Ángel Martínez García** — `423035975`

*Profesor: Ing. Eden Espinoza Urzúa*
