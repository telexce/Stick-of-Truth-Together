# Stick of Truth Together (SOTT)

Diario de desarrollo de un proyecto de fans que explora cómo jugar *South Park: The Stick of Truth* en cooperativo entre dos personas en PC.

## Ya se ve el segundo personaje

**17 de diciembre de 2026 · Novena prueba en la guarida de Cartman**

![Un niño de chaqueta roja aparece a la izquierda del protagonista con afro, parpadea y desaparece mientras el protagonista permanece en su sitio.](media/kupa-keep-y0i.gif)

En la grabación, el personaje de chaqueta roja aparece a la escala correcta desde el primer fotograma. Se queda junto al protagonista durante casi diez segundos, parpadea y mueve los ojos. Al terminar la prueba, el juego lo retira sin dejar rastro en pantalla.

**La prueba se hizo en un solo PC.** El segundo personaje usa una apariencia de prueba y todavía no recibe órdenes de otro jugador. Aún no hay una versión cooperativa disponible para descargar.

## Cómo llegamos hasta aquí

- **Crear el personaje.** Al principio podíamos localizar al segundo personaje en la memoria del juego durante 20 segundos, pero no se veía en pantalla.
- **Hacerlo visible.** Al activar la colocación en escena, apareció con animación de reposo. Medía más del triple que el protagonista.
- **Ajustar el tamaño.** Primero conseguimos que pasara de gigante a tamaño normal en un solo fotograma. En la novena prueba activamos la colocación y la escala a la vez. El vídeo original a 60 FPS muestra que ya aparece con el tamaño correcto.

<details>
<summary>Qué más comprobamos dentro del juego</summary>

El mod distingue el menú, los ajustes y la partida. Cuando el juego vuelve a crear al protagonista tras una carga, podemos identificar el nuevo objeto que lo representa.

En la casa del protagonista distinguimos el paso del dormitorio al pasillo y al salón. En la guarida también pudimos distinguir los desplazamientos de una escena de un cambio de zona.

La prueba se ejecuta desde el hilo principal del juego, unas 30 veces por segundo en la guarida. Tras retirar al segundo personaje, comprobamos que su identificador ya no correspondía a un objeto activo y que el protagonista, el grupo y la cámara conservaban su estado.

</details>

## Próximo paso

Queremos que el segundo personaje camine hacia un punto por su cuenta mientras el protagonista permanece quieto. Tendremos que comprobar por separado si se desplaza, si gira y si reproduce la animación de marcha.

## Qué queremos conseguir

Queremos que dos personas puedan compartir una partida desde sus propios equipos, cada una con su personaje. Un ejemplo de lo que buscamos es que un jugador pueda quedarse en la base de Cartman (Kupa Keep) mientras el otro sale a la cocina, y que después puedan volver a encontrarse.

## Créditos y derechos

*South Park* fue creado por Trey Parker y Matt Stone. *South Park: The Stick of Truth* fue desarrollado por Obsidian Entertainment y publicado por Ubisoft.

El aviso legal del juego acredita a South Park Digital Studios LLC y a Comedy Partners, titular de las marcas de *South Park* y sus personajes. Ubisoft Entertainment figura como titular de los derechos del software del juego, y Obsidian Entertainment conserva derechos sobre parte de su tecnología. Todos los derechos sobre el juego original y sus elementos están reservados a sus respectivos titulares. [Créditos y aviso legal del juego original](https://store.steampowered.com/app/213670/South_Park_The_Stick_of_Truth/)

Stick of Truth Together es un proyecto independiente de fans, sin afiliación, patrocinio ni respaldo oficial de los creadores o titulares del juego.
