# Diario de desarrollo

Las entradas van de la más reciente a la más antigua. La presentación del proyecto está en el [README](README.md) y los próximos pasos, en la [hoja de ruta](HOJA_DE_RUTA.md).

- [Dos jugadores, un solo South Park: nuestro primer movimiento simultáneo dentro del juego](#dos-jugadores-un-solo-south-park) · 22 de diciembre de 2026
- [El segundo personaje da sus primeros pasos](#el-segundo-personaje-da-sus-primeros-pasos) · 20 de diciembre de 2026
- [Antes de caminar: verlo en pantalla](#antes-de-caminar-verlo-en-pantalla) · 17 de diciembre de 2026
- [Cómo llegamos hasta aquí](#cómo-llegamos-hasta-aquí)

<a id="dos-jugadores-un-solo-south-park"></a>

## 🎉 Dos jugadores, un solo South Park: nuestro primer movimiento simultáneo dentro del juego

**22 de diciembre de 2026 · Pruebas 16 a 26 en la guarida de Cartman**

![A cámara lenta, el protagonista con afro y el niño de chaqueta roja se ponen de espaldas y suben juntos; después se dan la vuelta y bajan a la vez.](media/movimiento-simultaneo-b5r7.gif)

*Prueba 26, a la mitad de la velocidad real.*

Una mano en `W` y `S`. La otra en el `8` y el `5` del teclado numérico. En la pantalla, el protagonista y el segundo personaje suben juntos, se dan la vuelta juntos y bajan juntos. Cada uno obedece a sus propias teclas.

Empezamos el 2 de diciembre sin saber si el juego admitiría un segundo personaje. Veinte días después hay dos, y se mueven a la vez.

En la entrada anterior, el segundo personaje caminaba porque el juego lo trataba como a un compañero y lo hacía seguir a su líder. Nos quedaba la pregunta importante: ¿podíamos decidir nosotros adónde va? **Sí.** Esto es lo que pasó en las once pruebas siguientes, incluidas las que salieron mal.

### Primero, que nos hiciera caso

El segundo personaje no es un dibujo puesto encima de la imagen. Es un personaje del propio motor, con su cuerpo, sus animaciones y su inteligencia artificial. Eso es lo bueno y también lo difícil: esa inteligencia tiene sus propios planes.

En las pruebas 16 y 17 pausamos su inteligencia artificial y le pedimos un paso. El juego aceptó la orden, pero él no se movió. Pausarla no bastaba: también había que ponerlo en un modo de movimiento que le permitiera andar, y darle la orden en el momento justo.

- **Prueba 18.** Por fin anduvo por orden nuestra, con el protagonista quieto. Recorrió 0,53 unidades del juego. Lo frenamos nosotros, así que quedaba por saber si llegaría solo a su destino.
- **Prueba 19.** Llegó solo y se detuvo sin ayuda, con el sistema de caminar original del juego.
- **Prueba 20.** Dos órdenes seguidas, ida y vuelta. Terminó a 0,0003 unidades del punto de partida.

### Después, cambiar de rumbo y pasarle el mando

Una persona no camina en línea recta y espera. Cambia de idea a mitad de camino, y el personaje tiene que poder hacerlo también.

- **Prueba 21.** Cambió de dirección dos veces sin detenerse. Al girar en diagonal, su velocidad interna superó un límite que habíamos medido solo en línea recta, y el mod canceló la prueba por seguridad. El límite estaba mal, no el personaje. Así supimos que la velocidad depende de la dirección.
- **Prueba 22.** Primera vez que alguien lo movió con el teclado. Anduvo 0,73 unidades hacia el protagonista, se acercó demasiado y el mod lo frenó y cerró la prueba.
- **Prueba 23.** Obedeció a las teclas durante 1,51 unidades y se paró al soltarlas. Pero otra protección, pensada para pruebas más antiguas, consideró que se había alejado demasiado y lo retiró. La retirada también falló, y el sistema de vigilancia cerró el juego. Las partidas guardadas quedaron intactas. Fue la peor prueba de la serie y la que más errores nos ayudó a corregir.

### Y entonces, los dos a la vez

En la **prueba 24**, por primera vez, los dos personajes se movieron al mismo tiempo, cada uno con sus teclas. Fueron cinco instantes sueltos, unas décimas de segundo en total. Suficiente para saber que era posible.

También se notaba que algo no iba bien. El segundo personaje era más lento, los toques cortos lo giraban sin moverlo y en las medias vueltas se quedaba atrás. Las dos pruebas siguientes fueron para eso:

- **Prueba 25. La misma velocidad.** Caminaba con una marcha más lenta que la del protagonista. Le dimos la misma, y un toque corto pasó a ser un paso.
- **Prueba 26. Girar a tiempo.** Tardaba un tercio de segundo en darse la vuelta antes de andar. Ahora gira tres veces más rápido y sale casi a la vez que el protagonista.

| | Prueba 24 | Prueba 25 | Prueba 26 |
|---|---:|---:|---:|
| Instantes con los dos en movimiento ¹ | 5 | 8 | **25** |
| Tiempo aproximado con los dos en movimiento | 0,2 s | 0,3 s | **0,8 s** |
| Recorrido del segundo personaje en la fase conjunta ² | 0,24 | 0,64 | **2,20** |
| Recorrido total del protagonista en la fase conjunta | 3,93 | 2,42 | 2,92 |
| Recorrido del protagonista mientras se movían los dos | 0,45 | 0,70 | **2,15** |
| Marcha del segundo personaje (la del protagonista es 18) | 12 | **18** | 18 |
| Velocidad de giro del segundo personaje | 720 °/s | 720 °/s | **2160 °/s** |
| De la orden al primer paso tras media vuelta | ≈ 0,3 s | ≈ 0,33 s | **≈ 0,14 s** |

¹ El juego actualiza los personajes unas 30 veces por segundo. Contamos las actualizaciones en las que ambos avanzaron y cada avance correspondía a las teclas de su jugador.

² En unidades del juego. En las tres pruebas, todo lo que anduvo el segundo personaje en esta fase coincidió con movimiento del protagonista. El protagonista, en cambio, también se movió por su cuenta, y por eso tiene dos filas.

En estas tres pruebas se pulsaron teclas distintas durante tiempos distintos. La tabla muestra cómo avanzó el proyecto, no una comparación de laboratorio.

### Lo que hubo que resolver

- **Tener un segundo personaje de verdad.** Creado con los sistemas del juego, visible y a su tamaño correcto.
- **Separarlo de su inteligencia artificial.** La pausamos solo en él mientras lo maneja una persona y se la devolvemos al terminar.
- **Usar los controles de movimiento originales.** Le pedimos al juego que lo lleve a un sitio. No lo arrastramos cambiando su posición, y por eso camina, gira y se anima como los demás.
- **Saber de quién es cada tecla.** Cada paso debe corresponder a las teclas de su jugador. Si el protagonista se mueve sin que nadie lo haya pedido, la prueba se cancela.
- **Poder parar siempre.** Hay frenos antes de que se acerquen demasiado, límites de tiempo y distancia, y una retirada segura. Cada prueba se hace en una copia aparte del juego, y al acabar comprobamos que las partidas guardadas no han cambiado.

### Lo que todavía no es

En las pruebas 24, 25 y 26 se cumplieron todos los objetivos del experimento. Es una demostración corta y muy acotada, **no una campaña cooperativa**:

- El control manual dura unos once segundos, en una sola escena y con una apariencia de prueba.
- Usamos un único teclado. Aún no hemos verificado una sesión con dos personas jugando.
- El segundo personaje no puede acompañar al protagonista a otra zona, luchar ni hablar con nadie.
- Al dar media vuelta todavía sale alrededor de una décima de segundo después que el protagonista.

### Un cambio de rumbo: primero, en la misma pantalla

Al principio queríamos conectar dos ordenadores desde el primer día. Ver a los dos personajes juntos en una sola pantalla nos ha hecho cambiar el orden. **La primera versión, SOTT 1.0, será cooperativo local:** una computadora, una pantalla y una historia compartida. El juego en línea sigue siendo un objetivo, para más adelante. Lo explicamos en la [hoja de ruta](HOJA_DE_RUTA.md).

### Próximo paso

En una partida normal se cruzan puertas continuamente. El siguiente reto es que el segundo personaje desaparezca limpiamente al cambiar de zona, **veinte veces seguidas**, sin que el juego se cierre ni quede nada suyo por detrás.

<details>
<summary>Versiones internas y resultado de cada prueba</summary>

| Prueba | Fecha | Versión | Qué se buscaba | Resultado |
|---:|---|---|---|---|
| 16 | 20 dic | B | Un paso por orden nuestra | Orden aceptada, sin movimiento |
| 17 | 20 dic | B2 r1 | Lo mismo, cambiando el modo de movimiento | Orden aceptada, sin movimiento |
| 18 | 20 dic | B2 r3.1 | Primer movimiento independiente | Conseguido; lo frenamos nosotros |
| 19 | 20 dic | B3 | Llegar y detenerse solo | Conseguido |
| 20 | 21 dic | B4 r1 | Ida y vuelta | Conseguido |
| 21 | 21 dic | B5 r2 | Cambiar de dirección en marcha | Cancelación segura en la diagonal |
| 22 | 21 dic | B5 r3 | Primer control manual | Se movió; cancelación segura por cercanía |
| 23 | 21 dic | B5 r4 | Control manual más largo | Se movió; fallo en la retirada |
| 24 | 22 dic | B5 r5 | Los dos a la vez | Todos los objetivos cumplidos |
| 25 | 22 dic | B5 r6 | Igualar la velocidad | Todos los objetivos cumplidos |
| 26 | 22 dic | B5 r7 | Mejorar el giro | Todos los objetivos cumplidos |

Los datos salen de los registros que guarda el mod en cada prueba. En las pruebas 24 a 26, además, un programa aparte volvió a calcular el resultado y coincidió.

</details>

## El segundo personaje da sus primeros pasos

**20 de diciembre de 2026 · Decimoquinta prueba en la guarida de Cartman**

![A cámara lenta, el niño de chaqueta roja se gira hacia el protagonista con afro, camina hasta acercarse y se detiene.](media/primeros-pasos-y0j.gif)

*Imagen a cámara lenta.*

¡Ya camina! El protagonista se alejó y, por primera vez, el segundo personaje lo siguió. Se giró hacia él, anduvo con las animaciones originales del juego y se paró solo al acercarse.

No le dimos ninguna orden de movimiento. El juego lo trató como a un compañero, con el protagonista como líder, y su propia inteligencia artificial decidió cuándo echar a andar y cuándo parar. Recorrió 2,0076 unidades del juego. Al terminar la prueba se retiró correctamente, sin anomalías en el registro. El vídeo coincide con los datos.

### Qué significa para el cooperativo

Hasta ahora el segundo personaje solo podía aparecer y quedarse quieto. Ahora sabemos que puede moverse por el escenario usando los sistemas del propio juego: girar, caminar, animarse y detenerse. Es una base importante para que algún día lo maneje otra persona.

**Todavía no es el jugador 2.** Nadie lo controla: sigue al protagonista por su cuenta. La prueba se hizo en un solo PC, en una sola escena y con una apariencia de prueba. Falta el control independiente y la conexión entre dos equipos, y aún no hay una versión cooperativa para descargar.

## Antes de caminar: verlo en pantalla

**17 de diciembre de 2026 · Novena prueba en la guarida de Cartman**

![Un niño de chaqueta roja aparece a la izquierda del protagonista con afro, parpadea y desaparece mientras el protagonista permanece en su sitio.](media/kupa-keep-y0i.gif)

En la grabación, el personaje de chaqueta roja aparece a la escala correcta desde el primer fotograma. Se queda junto al protagonista durante casi diez segundos, parpadea y mueve los ojos. Al terminar la prueba, el juego lo retira sin dejar rastro en pantalla.

## Cómo llegamos hasta aquí

- **Crear el personaje.** Al principio podíamos localizar al segundo personaje en la memoria del juego durante 20 segundos, pero no se veía en pantalla.
- **Hacerlo visible.** Al activar la colocación en escena, apareció con animación de reposo. Medía más del triple que el protagonista.
- **Ajustar el tamaño.** Primero conseguimos que pasara de gigante a tamaño normal en un solo fotograma. En la novena prueba activamos la colocación y la escala a la vez. El vídeo original a 60 FPS muestra que ya aparece con el tamaño correcto.
- **Verlo caminar.** En la decimoquinta prueba alejamos al protagonista poco a poco, hasta la distancia a la que un compañero del juego empieza a seguir a su líder. El segundo personaje reaccionó y fue tras él.

<details>
<summary>Qué más comprobamos dentro del juego</summary>

El mod distingue el menú, los ajustes y la partida. Cuando el juego vuelve a crear al protagonista tras una carga, podemos identificar el nuevo objeto que lo representa.

En la casa del protagonista distinguimos el paso del dormitorio al pasillo y al salón. En la guarida también pudimos distinguir los desplazamientos de una escena de un cambio de zona.

La prueba se ejecuta desde el hilo principal del juego, unas 30 veces por segundo en la guarida. Tras retirar al segundo personaje, comprobamos que su identificador ya no correspondía a un objeto activo y que el protagonista, el grupo y la cámara conservaban su estado.

</details>
