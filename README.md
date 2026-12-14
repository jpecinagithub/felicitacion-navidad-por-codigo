# Felicitación de Navidad — vídeo por código

Web app autocontenida que reproduce una felicitación navideña de **30 segundos
generada por código** (Canvas 2D, función determinista `draw(t)`), sin archivos
de imagen, vídeo ni audio. Un solo template con una historia en 5 escenas:

1. **0–6 s · La estrella y el nacimiento** — portal de Belén con María, José y
   el Niño; los cuatro personajes entran como pastores.
2. **6–12 s · El árbol de Navidad** — los personajes decoran el árbol de la
   plaza y las luces se encienden en secuencia.
3. **12–18 s · Los Reyes Magos** — caravana de camellos siguiendo la estrella.
4. **18–24 s · Papá Noel** — trineo con renos cruzando la luna y regalos que
   caen flotando.
5. **24–30 s · ¡Feliz Navidad!** — los cuatro protagonistas saludan en primer
   plano con todos los personajes de la historia presentes.

## Cómo abrirlo

- Doble clic en `index.html`, o
- servidor estático: `python3 -m http.server 8000` y abrir
  `http://localhost:8000`.

No tiene dependencias externas: ni CDN ni fuentes remotas.

## Cómo subir las caras

En la propia página, cada «Personaje 1–4» tiene un botón **Subir cara** para
elegir un JPG o PNG. La cara no se modifica: solo se encuadra en un óvalo para
montarla como cabeza del personaje. Sin foto, se dibuja una cara por código.
Botón **Quitar** para volver a la cara dibujada.

Controles: reproducir/pausar, reiniciar, barra de tiempo, etiqueta de escena,
pantalla completa y música de campanas sintetizada con WebAudio (apagada por
defecto). Con `?t=SEGUNDOS` en la URL (p. ej. `index.html?t=15`) la página se
abre pausada en ese instante.

## Privacidad

Las imágenes se procesan **solo en el navegador** (`URL.createObjectURL`).
Nunca se suben a ningún servidor.

## Pendiente

La exportación a MP4 es una fase posterior; de momento la secuencia se
reproduce en la página.
