# Felicitación de Navidad — vídeo por código

Web app autocontenida que reproduce felicitaciones navideñas de **30 segundos
generadas por código** (Canvas 2D, funciones deterministas de dibujo según el
tiempo), sin archivos de imagen, vídeo ni audio. Hay **dos templates
elegibles** en la propia página, y las cuatro caras subidas se comparten entre
ambos.

## Template 1 · La estrella de Navidad

Historia clásica en 5 escenas de 6 segundos:

1. **0–6 s · La estrella y el nacimiento** — portal de Belén con María, José y
   el Niño; los cuatro personajes entran como pastores.
2. **6–12 s · El árbol de Navidad** — los personajes decoran el árbol de la
   plaza y las luces se encienden en secuencia.
3. **12–18 s · Los Reyes Magos** — caravana de camellos siguiendo la estrella.
4. **18–24 s · Papá Noel** — trineo con renos cruzando la luna y regalos que
   caen flotando.
5. **24–30 s · ¡Feliz Navidad!** — los cuatro protagonistas saludan en primer
   plano con todos los personajes de la historia presentes.

Música de campanas sintetizada con WebAudio (melodía original, apagada por
defecto).

## Template 2 · Carrera de trineos

Descenso a toda velocidad al amanecer, con parallax, iluminación cálida,
estelas de nieve y líneas de velocidad. Fases:

1. **0–4 s · La salida** — arco de salida, banderines, público de muñecos de
   nieve y cuenta atrás 3-2-1-¡YA!
2. **4–11 s · Descenso** — adelantamientos, cambios de posición y saltos en
   los badenes.
3. **11–17 s · El oso** — un oso grande con bufanda aparece en la pista; los
   trineos derrapan para esquivarlo y uno hace un trompo.
4. **17–23 s · Choques y riesgo** — placa de hielo, choque cómico con
   estrellitas, bola de nieve gigante rodando y rampa con salto largo.
5. **23–27 s · Final de foto** — recta final con arco de meta a cuadros y
   llegada muy ajustada.
6. **27–30 s · Podio** — los cuatro en el podio con medallas y trofeo,
   confeti, árboles iluminados y «¡Feliz Navidad!».

Música rápida sintetizada (campanas con bajo rítmico, melodía original,
apagada por defecto) con pitidos de cuenta atrás y efectos de derrape,
choque y llegada sincronizados cuando la música está activada.

## Cómo elegir template

Con las dos tarjetas de la parte superior de la página: «1 · La estrella de
Navidad» y «2 · Carrera de trineos». Cambiar de template reinicia la
secuencia sin perder las caras subidas. También por URL:
`index.html?template=2` abre directamente la carrera.

## Cómo abrirlo

- Doble clic en `index.html`, o
- servidor estático: `python3 -m http.server 8000` y abrir
  `http://localhost:8000`.

No tiene dependencias externas: ni CDN ni fuentes remotas.

## Cómo subir las caras

En la propia página, cada «Personaje 1–4» tiene un botón **Subir cara** para
elegir un JPG o PNG. La cara no se modifica: solo se encuadra en un óvalo para
montarla como cabeza del personaje, en los dos templates. Sin foto, se dibuja
una cara por código. Botón **Quitar** para volver a la cara dibujada.

Controles comunes: reproducir/pausar, reiniciar, barra de tiempo, etiqueta de
escena/fase, pantalla completa y música sintetizada (apagada por defecto).
Con `?t=SEGUNDOS` en la URL (p. ej. `index.html?template=2&t=14`) la página
se abre pausada en ese instante del template elegido.

## Privacidad

Las imágenes se procesan **solo en el navegador** (`URL.createObjectURL`).
Nunca se suben a ningún servidor.

## Pendiente

La exportación a MP4 es una fase posterior; de momento las secuencias se
reproducen en la página.
