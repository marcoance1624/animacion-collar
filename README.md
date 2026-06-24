# Collar con resorte sobre barra curva

Animación interactiva (HTML5 Canvas) de un collar sin fricción unido a un resorte,
que desciende por una trayectoria formada por un arco circular y un tramo horizontal.
Usa conservación de energía para calcular la rapidez en cada punto.

## Uso

Es una página estática autónoma: no requiere instalación ni build.

- **Local:** abre `index.html` en cualquier navegador moderno.
- **En línea:** desplegado como sitio estático (Vercel).

## Controles

- **Masa (m)** y **Constante del resorte (k)**: deslizadores ajustables en tiempo real.
- **Pausar / Reproducir** y **Reiniciar**.
- Lecturas de tiempo, posición, longitud del resorte, rapidez instantánea y rapidez esperada en B.

## Física

Se aplica la conservación de la energía mecánica:

½·m·v² + ½·k·(ℓ − ℓ₀)² − m·g·y = constante
