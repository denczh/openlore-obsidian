# Epos — Aplicación de jugador

*Fuera del MVP (D-101). Lo que sigue describe el diseño para después del MVP, en el que Mythos con Epos y Mythos con Foundry VTT y Opsis son variantes excluyentes (D-114). En el MVP, sus funciones las cubren Foundry VTT con Opsis y Telegram (D-103, D-105, D-113).*

## Propósito

Aplicación con la que los **jugadores** interactúan con su **hoja de personaje**, durante la sesión y entre sesiones (D-037, D-044). No muestra el tablero. Es independiente de Mythos.

## Responsabilidades previstas

- Conectarse en remoto a Mythos por P2P (libp2p) con la invitación del DJ. Mythos es el nodo central de una topología en estrella y dirige la sesión; los Epos no se conectan entre sí (D-044, D-069). Epos solo funciona conectado a Mythos.
- Enviar mensajes a otros jugadores, cifrados de extremo a extremo; Mythos los reenvía sin poder leerlos. Son mensajes entre jugadores, no entre personajes, y el DJ no los ve (D-069).
- Mostrar la hoja de personaje y sus insignias (D-036), con el **cuaderno del personaje**: las `intel` que conoce su PJ, sin su exactitud, con un aviso cuando el DJ registra una nueva (D-075).
- Guardar la información de su personaje para consultarla sin conexión, solo de lectura; al reconectar, se sincroniza con Mythos (D-075).
- Capturar la voz del jugador cuando el DJ lo habilita o registra su narración, y enviar el audio a Mythos para transcribirlo (D-074).
- Proponer cambios de manos de objetos, que el DJ confirma con un clic en Mythos (D-076).
- Mostrar el resumen de la sesión con lo que sabe su personaje (D-076).
- Declarar acciones (D-066) y tirar con un botón cuando el DJ y el jugador aprueban la propuesta de resolución (D-068).
- Mostrar a cada jugador su **lista de retos opcionales**, que mantiene Mythos según el lugar donde está el personaje y los eventos (D-045).
- Aceptar retos y mostrar qué retos han aceptado los demás jugadores (D-045).
- Jugar retos de forma desatendida, conectado a Mythos y con su IA como DJ, en solitario o con otros jugadores (D-037, D-045). Los retos dan insignias (D-036).
- Enviar a Mythos los cambios de estado del juego desatendido como propuestas: el jugador resuelve el reto en su propia rama y el DJ hace *merge* (D-037, D-044, D-045).

## Límites

- No establece hechos canónicos: todo cambio es una propuesta hasta que el DJ la acepta en Mythos (D-037).
- Solo guarda la información de su personaje; lo que su PJ no conoce, y la exactitud de lo que conoce, no sale de Mythos (D-044, D-075).
- No tiene IA: la IA vive en Mythos (D-066).
- No muestra el tablero: la vista de jugadores se ve en la pantalla que el DJ comparte con software de terceros (D-044).
- Por ahora, solo partidas remotas (D-044).

## Preguntas abiertas

- Otros medios para las propuestas además de P2P.
- Criterios, además de la ubicación, que hacen distinta la lista de retos de cada jugador (D-045).
- Integración en Mythos para que el DJ juegue su propia aventura y la depure (no prioritario, D-037).
