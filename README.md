# Simulador Pokémon TCG Pocket: Mini Proyecto 3 (MVC)

Simulación del juego Pokémon TCG Pocket (expansión Genetic Apex) reorganizada bajo el patrón Modelo - Vista - Controlador. La misma partida puede jugarse por consola o por interfaz gráfica (Swing) cambiando únicamente la vista: la lógica del juego (modelo y controlador) es idéntica en ambos modos.

* **Lenguaje:** Java 21, solo Java SE estándar (sin librerías externas).
* **Institución:** Universidad del Valle, sede Tuluá — Ingeniería de Sistemas.

## Integrantes

| Nombre | GitHub |
| :--- | :--- |
| José David Palacios Vergara | Dajop12 |
| Andrés Moreno | Andreino15 |

## Estructura del Proyecto (MVC)

El código fuente está organizado en tres paquetes principales dentro de `src/` y una clase de arranque en la raíz:

```text
src/
├── Main.java                       # Punto de entrada: permite elegir modo Consola (1) o Interfaz Gráfica (2)
├── modelo/                         # Lógica del juego, cartas, mazos, reglas y estado de la partida
│   ├── Activable.java              # Interfaz para efectos de cartas de Entrenador
│   ├── Carta.java                  # Clase abstracta base para todas las cartas
│   ├── Pokemon.java                # Representación de Pokémon básicos, PS, energías y ataques
│   ├── EvolucionPokemon.java       # Subclase para cartas de evolución (Fase 1 y Fase 2)
│   ├── Entrenador.java             # Cartas de Objeto y Soporte que implementan Activable
│   ├── Mazo.java                   # Construcción y barajado de los mazos disponibles
│   ├── Jugador.java                # Gestión de mano, mazo, Pokémon activo, banca y puntos
│   └── Juego.java                  # Motor de reglas, turnos, combates, debilidades y condición de victoria
├── vista/                          # Interfaces de usuario desacopladas del modelo
│   ├── VistaJuego.java             # Interfaz común que define el contrato entre controlador y vistas
│   ├── VistaConsola.java           # Implementación en modo texto usando Scanner y consola estándar
│   ├── VistaVentana.java           # Implementación gráfica que coordina las ventanas Swing
│   ├── VentanaInicio.java          # Pantalla inicial de registro de entrenadores y selección de mazo
│   └── VentanaJuego.java           # Tablero gráfico de batalla, barras de PS, mano y registro de eventos
└── controlador/                    # Intermediario que valida acciones y actualiza modelo y vista
    └── ControladorJuego.java       # Coordina el flujo de preparación, turnos, ataques y fin de partida


INICIAR EL CODIGO: javac -d bin src/modelo/.java src/vista/.java src/controlador/*.java src/Main.java

java -cp bin Main

SELECCION DE MODO DE JUEGO: Ingresa 1 para jugar en Consola. Ingresa 2 para jugar en Interfaz Gráfica.
