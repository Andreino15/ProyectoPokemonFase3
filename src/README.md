# Simulador Pokémon TCG Pocket: Mini Proyecto 3 (MVC)

Simulación del juego Pokémon TCG Pocket (expansión Genetic Apex) reorganizada bajo el patrón **Modelo Vista Controlador**. La misma partida puede jugarse por **consola** o por **interfaz gráfica (Swing)** cambiando únicamente la vista: la lógica del juego (modelo y controlador) es idéntica en ambos modos.

**Lenguaje:** Java 21, solo Java SE estándar (sin librerías externas).

**Universidad del Valle, sede Tuluá, Ingeniería de Sistemas.**

## Integrantes

| Nombre | GitHub |
| --- | --- |
| José David Palacios Vergara | [Dajop12](https://github.com/Dajop12) |
| Andrés Moreno | [Andreino15](https://github.com/Andreino15) |

## Requisitos

- JDK 21 (o superior)
- Sistema operativo con terminal (Windows, Linux, macOS). En modo GUI no se necesita nada adicional: Swing viene incluido en Java SE.

## Estructura del proyecto

```text
src/
├── Main.java                    Punto de entrada: pide el modo (consola o GUI)
├── controlador/
│   └── ControladorJuego.java    Único intermediario entre vista y modelo
├── modelo/                      Lógica pura del juego: sin entrada/salida ni GUI
│   ├── Juego.java               Turnos, combate y condiciones de victoria
│   ├── Jugador.java             Mano, banca, Pokémon activo y puntos de premio
│   ├── Mazo.java                Mazos preconstruidos y barajado
│   ├── Carta.java               Clase abstracta (nombre y tipo)
│   ├── Pokemon.java             PS, energía, ataques, retirada y evolución
│   ├── EvolucionPokemon.java    Carta de evolución (Fase 1 / Fase 2)
│   ├── Entrenador.java          Cartas de Entrenador (Objeto y Soporte)
│   └── Activable.java           Interfaz que activa las cartas de Entrenador
└── vista/
    ├── VistaJuego.java          Interfaz común de las vistas
    ├── VistaConsola.java        Vista por consola (implementa VistaJuego)
    ├── VistaVentana.java        Vista gráfica (implementa VistaJuego)
    ├── VentanaInicio.java       Ventana Swing de configuración de la partida
    └── VentanaJuego.java        Ventana Swing del tablero y las acciones
```

## Compilación y ejecución

Abre una terminal en la raíz del repositorio (donde está la carpeta `src`).

1. Compilar (Linux/macOS):

```bash
mkdir -p bin
javac -d bin src/Main.java src/modelo/*.java src/vista/*.java src/controlador/*.java
```

2. Ejecutar:

```bash
java -cp bin Main
```

3. El programa pregunta primero el modo de juego:

```text
Selecciona el modo de juego:
1 - Consola
2 - Interfaz Grafica
```

### Modo consola

- Pide el nombre y el mazo de cada jugador, luego cada uno elige su Pokémon activo inicial escribiendo el número de la carta.
- En cada turno se muestra un menú numerado: bajar a banca, adjuntar energía, evolucionar, usar carta de Entrenador, retirar, atacar o terminar turno.

### Modo gráfico (Swing)

- Aparece la ventana **Configuración**: nombre y mazo de cada jugador, botón **Iniciar Partida**.
- El juego continúa en la ventana **Arena de Batalla**: campo de ambos jugadores, mano de cartas (clic para seleccionar), botones de acción y registro de eventos.
- En los cambios de turno aparece un aviso para pasar el equipo al jugador siguiente.

## Cómo se relacionan modelo, vista y controlador

```mermaid
flowchart TD
    Main["Main: punto de entrada"]

    subgraph controlador["paquete controlador"]
        ControladorJuego["ControladorJuego"]
    end

    subgraph vista["paquete vista"]
        VistaJuegoI["Interfaz VistaJuego"]
        VistaConsola["VistaConsola"]
        VistaVentana["VistaVentana"]
        VentanaInicio["VentanaInicio"]
        VentanaJuego["VentanaJuego"]
    end

    subgraph modelo["paquete modelo"]
        Juego["Juego"]
        Jugador["Jugador"]
        Mazo["Mazo"]
        Carta["Carta"]
        Pokemon["Pokemon y EvolucionPokemon"]
        Entrenador["Entrenador"]
    end

    Main -->|"instancia la vista según el modo"| VistaConsola
    Main -->|"instancia la vista según el modo"| VistaVentana
    Main -->|"crea el controlador"| ControladorJuego

    VistaConsola -.->|"implementa"| VistaJuegoI
    VistaVentana -.->|"implementa"| VistaJuegoI
    VistaVentana -->|"compone"| VentanaInicio
    VistaVentana -->|"compone"| VentanaJuego

    VistaJuegoI -->|"acciones del usuario"| ControladorJuego
    ControladorJuego -->|"actualiza el estado"| VistaJuegoI
    ControladorJuego -->|"valida y es el único que modifica"| Juego

    Juego --- Jugador
    Jugador ---|"posee"| Mazo
    Mazo ---|"contiene"| Carta
    Carta ---|"heredan"| Pokemon
    Carta ---|"hereda"| Entrenador
```

**Modelo** (`modelo`): contiene toda la lógica (cartas, jugadores, mazo, turnos, combate y condiciones de victoria). No tiene ningún `System.out`, `Scanner` ni referencia a Swing o AWT: solo calcula y devuelve mensajes de texto.

**Vista** (`vista`): la interfaz `VistaJuego` define lo que el controlador necesita (mostrar estado, mensajes, errores, pedir reemplazo y anunciar ganador). Tiene dos implementaciones: `VistaConsola` y `VistaVentana`. Ninguna vista modifica el modelo directamente: toda acción se envía al controlador.

**Controlador** (`controlador`): recibe las acciones del usuario, las valida, se las pasa al modelo y después pide a la vista que se actualice. Depende únicamente de la interfaz `VistaJuego`, por lo que el mismo controlador funciona con ambas vistas sin cambios: cambiar de consola a GUI es solo instanciar otra vista en `Main`.

## Reglas del juego (resumen)

- Cada jugador inicia con 5 cartas y elige un Pokémon básico como activo. La banca admite hasta 2 Pokémon.
- Por turno se puede: adjuntar 1 energía (activo o banca), evolucionar (no en el primer turno de cada jugador), jugar cartas de Entrenador (máximo 1 Soporte por turno), retirar el activo pagando su costo de energía, atacar (quien empieza no puede atacar en su primer turno) o terminar el turno.
- Un Pokémon debilitado da 1 punto de premio al rival, o 2 si es un Pokémon ex.
- **Victoria:** llegar a 3 puntos de premio, o que el rival se quede sin Pokémon en banca al perder su activo.
