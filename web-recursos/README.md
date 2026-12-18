# Recursos didácticos · 2.º Iluminación, captación y tratamiento de la imagen

IFP Carlos María Rodríguez de Valcárcel · Departamento de Imagen y Sonido

Web estática con simuladores para el aula. Se publica con GitHub Pages.

| Carpeta | Contenido |
|---|---|
| `index.html` | Portada con los recursos |
| `ccu/` | Simulador CCU · ATEM Camera Control Panel (fotos del plató en `ccu/fotos/`) |
| `pocket/` | Simulador Blackmagic Pocket Cinema Camera 6K Pro en plató 3D (figuras de los actores en `pocket/figuras/`) |
| `flujo-senal/` | Diagrama interactivo del flujo de señal en el plató |
| `backfocus/` | Guía de ajuste de backfocus (URSA + zoom Canon) con práctica en el visor |

## Publicar

1. Sube todo el contenido de esta carpeta a la raíz del repositorio, incluido el archivo oculto `.nojekyll`.
2. En el repositorio: **Settings › Pages › Build and deployment › Source: Deploy from a branch**, rama `main`, carpeta `/ (root)`.
3. En uno o dos minutos la web estará en `https://<usuario>.github.io/<repositorio>/`.

## Añadir un simulador nuevo

Crea una carpeta con su `index.html` (y un enlace `href="../"` para volver) y añade su tarjeta en `index.html`.

## Requisitos

- Navegador actual con conexión a internet (tipografías de Google Fonts y, en `pocket/`, la librería three.js r128 desde cdnjs y jsDelivr).
- `pocket/` necesita WebGL.

Datos de cámara: manual de la Blackmagic Pocket Cinema Camera (enero 2021). Las fotos de producto de la portada son de Blackmagic Design.
