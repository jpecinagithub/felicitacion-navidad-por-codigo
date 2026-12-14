# Vídeo por código — Navidad y La llave del faro

Web app autocontenida que reproduce vídeos **generados por código** (Canvas
2D, funciones deterministas de dibujo según el tiempo), sin archivos de
imagen, vídeo ni audio. Hay **tres templates elegibles** en la propia página,
y las cuatro caras subidas se comparten entre todos: dos felicitaciones
navideñas de 30 segundos y una aventura ciclista de 60.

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

## Template 3 · La llave del faro

Aventura de **60 segundos** con lenguaje cinematográfico: tabla de 18 planos
con cámara en movimiento y parallax multiplane, fondos pintados por capas
(planchas precalculadas con pinceles sembrados), personajes ciclistas
articulados con pedaleo real, una luz declarada por plano, grade de color y
grano de película, subtítulos de diálogo y sonido diseñado sobre una única
tabla de cues. Cuatro amigos —Lúa (amarillo/bici roja), Marco (verde/azul),
Nerea (coral/turquesa) y Bruno (morado/naranja)— deben llevar la gran llave
de latón al faro antes de que oscurezca:

1. **0–10 s · La misión** — plaza mediterránea a la hora dorada, fuente, mapa
   y llave; salida en fila.
2. **10–20 s · La cadena** — sendero de acantilados; a Bruno se le sale la
   cadena y Lúa la repara.
3. **20–30 s · El puente** — tablones y cuerdas sobre la garganta del río;
   Bruno cruza guiado por el faro de Lúa.
4. **30–40 s · El árbol caído** — bosque en penumbra con luciérnagas; las
   bicis pasan por encima entre todos.
5. **40–50 s · La cuesta** — hora azul, faros de bicicleta en cadena y Marco
   empujando a Bruno.
6. **50–60 s · Cuatro dinamos** — la llave gira, pedalean en los soportes y
   el haz del faro barre el mar; el barco responde a salvo.

La paleta evoluciona con la cuenta atrás del sol: dorado, naranja, verde
azulado, índigo y noche con el haz cálido. Música de aventura sintetizada
con motivo de cuatro notas y efectos (timbres, cadena, tablones, río,
dinamos, bocina) sincronizados; apagada por defecto. Los subtítulos se
pueden mostrar u ocultar con el botón **Subtítulos**.

## Cómo elegir template

Con las tres tarjetas de la parte superior de la página: «1 · La estrella de
Navidad», «2 · Carrera de trineos» y «3 · La llave del faro». Cambiar de
template reinicia la secuencia sin perder las caras subidas, y la barra de
tiempo se adapta a la duración (30 o 60 segundos). También por URL:
`index.html?template=3` abre directamente la aventura.

## Cómo abrirlo

- Doble clic en `index.html`, o
- servidor estático: `python3 -m http.server 8000` y abrir
  `http://localhost:8000`.

No tiene dependencias externas: ni CDN ni fuentes remotas.

## Cómo subir las caras

En la propia página, cada personaje —1 · Lúa, 2 · Marco, 3 · Nerea y
4 · Bruno— tiene un botón **Subir cara** para elegir un JPG o PNG. La cara
no se modifica: solo se encuadra en un óvalo para montarla como cabeza del
personaje, en los tres templates. Sin foto, se dibuja
una cara por código. Botón **Quitar** para volver a la cara dibujada.

Controles comunes: reproducir/pausar, reiniciar, barra de tiempo, etiqueta de
escena/fase, pantalla completa y música sintetizada (apagada por defecto).
Con `?t=SEGUNDOS` en la URL (p. ej. `index.html?template=3&t=25`) la página
se abre pausada en ese instante del template elegido.

## Privacidad

Las imágenes se procesan **solo en el navegador** (`URL.createObjectURL`).
Nunca se suben a ningún servidor.

## Pendiente

La exportación a MP4 es una fase posterior; de momento las secuencias se
reproducen en la página.
