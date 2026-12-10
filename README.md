# Stick of Truth Together (SOTT)

Diario de desarrollo de un proyecto de fans que explora cómo jugar *South Park: The Stick of Truth* en cooperativo entre dos personas en PC.

## Qué queremos conseguir

Queremos que dos personas puedan compartir una partida desde sus propios equipos, cada una con su personaje. Un ejemplo de lo que buscamos es que un jugador pueda quedarse en la base de Cartman (Kupa Keep) mientras el otro sale a la cocina, y que después puedan volver a encontrarse.

## Dónde estamos

En la prueba más reciente, realizada en la base de Cartman (Kupa Keep), el motor creó un segundo actor con el registro interno _player_2 e inicializó sus estadísticas. Durante 20 segundos, el mod pudo localizarlo en la tabla de objetos del juego. Al terminar, comprobó que se retiró el actor con el mismo identificador que había recibido al crearse. Sin embargo, durante esos 20 segundos no vimos un segundo personaje en pantalla. Por eso la prueba visual sigue abierta.

Para llegar hasta ahí, comprobamos tres cosas dentro del juego:

Detección del jugador. El mod distingue el menú principal, los ajustes y una partida cargada. También detecta cuándo el personaje desaparece al cambiar de lugar y reconoce el nuevo objeto que lo representa tras la carga. Esto importa porque, incluso al volver a la misma guarida, el motor puede crear otro objeto para el mismo protagonista.

Cambios de lugar. En la casa del protagonista pudimos distinguir el paso del dormitorio al pasillo y al salón. En la guarida, el juego también desplaza al personaje durante algunas escenas y después lo devuelve al punto de partida. En los casos probados, el mod distinguió esos desplazamientos de un cambio de sección.

Actualización del juego. Identificamos un punto del ciclo del motor que se ejecuta en el hilo principal. En la guarida lo medimos unas 30 veces por segundo, una vez por ciclo, tanto al caminar como con la pausa abierta. Desde ese punto se hizo la prueba de creación del segundo actor.

El próximo hito es ver al segundo personaje junto al primero. La pista actual es su apariencia. El registro _player_2 tiene vacío el campo que en los compañeros habituales indica qué apariencia usar, y en el actor de prueba tampoco encontramos el componente que podría proporcionársela por otra vía. Aún queda por comprobar si eso explica que fuera invisible o si falta otro paso para que el motor lo dibuje.

Esta prueba se hizo en un solo equipo. La conexión entre dos jugadores y el control del segundo personaje siguen pendientes. Aún no hay una versión cooperativa disponible para descargar.

## Créditos y derechos

*South Park* fue creado por Trey Parker y Matt Stone. *South Park: The Stick of Truth* fue desarrollado por Obsidian Entertainment y publicado por Ubisoft.

El aviso legal del juego acredita a South Park Digital Studios LLC y a Comedy Partners, titular de las marcas de *South Park* y sus personajes. Ubisoft Entertainment figura como titular de los derechos del software del juego, y Obsidian Entertainment conserva derechos sobre parte de su tecnología. Todos los derechos sobre el juego original y sus elementos están reservados a sus respectivos titulares. [Créditos y aviso legal del juego original](https://store.steampowered.com/app/213670/South_Park_The_Stick_of_Truth/)

Stick of Truth Together es un proyecto independiente de fans, sin afiliación, patrocinio ni respaldo oficial de los creadores o titulares del juego.
