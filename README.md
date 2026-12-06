# Crazy Party Toolkit

Herramienta de apoyo para el audiojuego [Crazy Party](http://pragmapragma.free.fr/crazy-party/), escrita en [BGT](https://en.wikipedia.org/wiki/BGT_(Blastbay_Game_Toolkit)) y pensada para usarse con lector de pantalla.

La desarrollé entre 2020 y 2021, y recibió algunas pequeñas actualizaciones hasta 2022. Decidí liberar el código para que cualquiera pueda mejorarlo, pero también para que el desarrollador de Crazy Party conozca las vulnerabilidades que la herramienta aprovecha y pueda evitar que se use para sacar ventaja sobre otros jugadores.

> Crazy Party Toolkit no fue hecho con el consentimiento de Pragma. Su uso queda bajo la responsabilidad de cada usuario.

## Funcionamiento general

La herramienta abre una ventana propia y anuncia todo a través del lector de pantalla activo. La mayoría de sus funciones leen el portapapeles: cuando el juego (o el usuario) copia un texto, la herramienta lo detecta, lo procesa y anuncia el resultado.

### Menú principal

| Tecla | Acción |
|-------|--------|
| C | Abrir la calculadora |
| T | Abrir el temporizador |
| B | Abrir la tabla de efectividad de tipos |
| R | Copiar la URL de este repositorio |
| G | Copiar la URL del juego |
| D | Copiar la URL de donaciones (PayPal) |
| W | Escuchar los créditos |
| H | Repetir las instrucciones |
| Escape | Cerrar la herramienta |

En cualquier sub-herramienta, **Escape** regresa al menú principal y **Alt+F4** cierra el programa.

### Calculadora

Vigila el portapapeles y resuelve operaciones escritas en palabras. El resultado se anuncia y se copia al portapapeles (por ejemplo, `7*8=56`).

| Texto copiado | Operación |
|---------------|-----------|
| `7 más 8` | Suma |
| `20 menos 5` | Resta |
| `7 por 8` | Multiplicación |
| `20 dividido 4` | División |
| `raíz cuadrada de 81` | Raíz cuadrada |

Solo trabaja con números enteros. La tecla **C** anuncia cuántas operaciones de cada tipo has hecho.

### Temporizador

| Tecla | Acción |
|-------|--------|
| T | Crear un temporizador (se pide el tiempo en segundos; no inicia solo) |
| Espacio | Iniciar el temporizador |
| P | Pausar o reanudar |
| C | Anunciar los segundos restantes |
| I | Anunciar cuántos temporizadores has creado e iniciado |
| Escape | Detener el temporizador en curso (o, si no hay ninguno corriendo, volver al menú) |

Suena una alerta de cuenta regresiva en los últimos tres segundos y una campana al terminar.

### Tabla de efectividad de tipos

Pensada para los minijuegos de batalla con cartas. Al copiar el texto de una carta del juego, la herramienta detecta su tipo principal, sus tipos secundarios y el tipo del usuario, y anuncia contra qué tipos es súper efectivo, poco efectivo, resistente, débil o inmune. Incluye los 18 tipos: Normal, Lucha, Volador, Veneno, Tierra, Roca, Bicho, Fantasma, Acero, Planta, Fuego, Agua, Eléctrico, Psíquico, Hielo, Dragón, Siniestro y Hada.

## Descarga

La última versión oficial compilada (1.6, solo para Windows) está en <http://ulisesm.com/toolkit.zip>. Esa descarga solo se actualizaba con cambios mayores; para tener los arreglos más recientes, compila el código de este repositorio.

## Compilar desde el código

1. Instala BGT con `bgt_english_installer.exe`, incluido en el repositorio. BGT solo funciona en Windows.
2. Clona el repositorio.
3. Compila o ejecuta `toolkit.bgt`, que es el punto de entrada e incluye a los demás scripts.
4. Deja junto al ejecutable `nvdaControllerClient32.dll` (para la compatibilidad con NVDA) y los sonidos `alert.ogg`, `start.ogg` y `sonidocontador.ogg`.

## Estructura

| Archivo | Contenido |
|---------|-----------|
| `toolkit.bgt` | Punto de entrada, menú principal, textos y créditos |
| `calc.bgt` | Calculadora |
| `contador.bgt` | Temporizador |
| `batalla.bgt` | Tabla de efectividad de tipos |
| `reader.bgt` | Detección del lector de pantalla |

## Créditos

Hecho por Ulises Monge. Parte del código de la calculadora es de Metalalchemist, y el script para detectar el lector de pantalla viene de una librería gratuita. Gracias a todas las personas que probaron la herramienta; sus nombres aparecen en los créditos del programa (tecla **W**).
