# Stick of Truth Together (SOTT)

Diario de desarrollo de un proyecto de fans que explora cómo jugar *South Park: The Stick of Truth* en cooperativo entre dos personas en PC.

## 🎉 El segundo personaje ha dado sus primeros pasos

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

## Próximo paso

Seguir al protagonista es un comportamiento automático del juego. El siguiente reto es poder decidir nosotros adónde va el segundo personaje, aunque el protagonista se quede quieto. Ese control independiente es imprescindible antes de que otra persona pueda manejarlo.

## Qué queremos conseguir

Queremos que dos personas puedan compartir una partida desde sus propios equipos, cada una con su personaje. Un ejemplo de lo que buscamos es que un jugador pueda quedarse en la base de Cartman (Kupa Keep) mientras el otro sale a la cocina, y que después puedan volver a encontrarse.

## Créditos y derechos

*South Park* fue creado por Trey Parker y Matt Stone. *South Park: The Stick of Truth* fue desarrollado por Obsidian Entertainment y publicado por Ubisoft.

El aviso legal del juego acredita a South Park Digital Studios LLC y a Comedy Partners, titular de las marcas de *South Park* y sus personajes. Ubisoft Entertainment figura como titular de los derechos del software del juego, y Obsidian Entertainment conserva derechos sobre parte de su tecnología. Todos los derechos sobre el juego original y sus elementos están reservados a sus respectivos titulares. [Créditos y aviso legal del juego original](https://store.steampowered.com/app/213670/South_Park_The_Stick_of_Truth/)

Stick of Truth Together es un proyecto independiente de fans, sin afiliación, patrocinio ni respaldo oficial de los creadores o titulares del juego.
