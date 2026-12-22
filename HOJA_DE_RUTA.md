# Hoja de ruta

Actualizada el 22 de diciembre de 2026. No incluye fechas: cada etapa termina cuando se cumple su condición dentro del juego. Volver al [README](README.md) · [Diario](DIARIO.md)

## Primero, cooperativo local

El plan original empezaba por conectar dos ordenadores. El 22 de diciembre decidimos cambiar el orden: **la prioridad es SOTT 1.0, cooperativo local para dos jugadores en la misma computadora y con una pantalla compartida.**

Nuestro avance más sólido es justo ese: dos personajes moviéndose en la misma escena. Con el modo local podemos construir la exploración, el combate y la historia sobre lo que ya funciona, sin añadir todavía las dificultades de una conexión.

### Cómo queremos que sea

- Dos personajes, cada uno controlado por su jugador.
- Una pantalla compartida y una misma zona activa para los dos.
- Una historia y una partida guardada en común.
- Más adelante, que cualquiera de los dos pueda cruzar una puerta permitida y el otro lo acompañe.
- Exploración, combate, diálogos y escenas entre dos.
- Compatibilidad con mandos.

Son objetivos de diseño. Hoy solo está demostrado lo que aparece como comprobado en el [README](README.md#en-qué-punto-está-cada-cosa).

## Camino a SOTT 1.0

| Etapa | Qué debe demostrar | Estado |
|---|---|---|
| **1. Un segundo personaje real** | Aparece, se mueve, se anima y se retira sin dejar rastro | 🔧 En curso |
| **2. Explorar juntos** | Los dos recorren zonas y pasan de una a otra en la misma pantalla | ⏳ Pendiente |
| **3. Controles para dos** | Cada jugador con su teclado o mando, sin interferirse | ⏳ Pendiente |
| **4. Combate** | Los dos participan en un combate completo | ⏳ Pendiente |
| **5. Historia y guardado** | Diálogos, escenas, misiones y una partida compartida que se guarda y se carga bien | ⏳ Pendiente |
| **6. Versión pública** | Estabilidad, instalación sencilla y desinstalación limpia | ⏳ Pendiente |

El orden de las etapas 2 a 6 puede cambiar según lo que descubramos.

### La etapa 1, en detalle

| Condición | Estado |
|---|---|
| Aparece en la zona | ✅ Comprobado en el juego |
| Se mueve con el sistema de movimiento del juego | ✅ Comprobado en el juego |
| Sus animaciones corresponden a lo que hace | ✅ Comprobado al caminar y al quedarse quieto |
| Se retira limpiamente en 20 cambios de zona seguidos, sin cierres inesperados ni restos suyos | ❌ **Siguiente objetivo** |

La etapa sigue abierta hasta cumplir la última.

## Después: jugar en línea

Jugar desde dos ordenadores sigue siendo un objetivo. Hay un diseño de la comunicación entre equipos que pensamos aprovechar, pero **esa función no está implementada**. También queda para entonces la idea inicial de que cada jugador pueda estar en una zona distinta.

<details>
<summary>Plan original del 2 de diciembre de 2026</summary>

Se conserva como referencia. Estaba pensado para dos ordenadores desde el principio.

| Etapa | Objetivo | En el plan actual |
|---|---|---|
| 0 | Investigación del juego y sus riesgos | Base del proyecto; quedan puntos por cerrar |
| 1 | Base del mod | Base del proyecto; quedan puntos por cerrar |
| 2 | Segundo personaje real | Etapa 1, con las mismas condiciones |
| 3 | Conexión entre dos ordenadores | Después de SOTT 1.0 |
| 4 | Exploración | Etapa 2, en una sola pantalla |
| 5 | Menú cooperativo | Etapas 3 y 6 |
| 6 | Combate | Etapa 4 |
| 7 | Misiones | Etapa 5 |
| 8 | Historias separadas para cada jugador | Después de SOTT 1.0 |
| 9 | Historia principal | Etapa 5 |
| 10 | Robustez e instalador | Etapa 6 |

</details>
