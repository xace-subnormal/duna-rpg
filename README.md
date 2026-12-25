# rpg

Los sistemas de un RPG procedural por turnos, en un solo módulo de Duna: `rpg.duna`. No
dibuja, no suena y no abre ventanas; usa solo la biblioteca estándar (`lists`), así que
sirve igual en una computadora y en un teléfono, con el dibujo que quieras.

## Instalar

En la carpeta de tu juego:

```sh
dunac pkg init mi_juego         # si todavía no tiene duna.toml
dunac pkg add github.com/xace-subnormal/duna-rpg
```

Y en el programa, `use "github.com/xace-subnormal/duna-rpg"`: todo queda con el prefijo
`rpg.`. También puedes copiar `rpg.duna` a tu proyecto y escribir `use "rpg.duna"`.

Para probarlo o cambiarlo, clona este repositorio y, en su carpeta:

```sh
dunac test                      # las pruebas
dunac run demo.duna -- 1234 1   # una partida en la consola (semilla y clase)
dunac run medir.duna -- 3 6000  # el jugador automático, para medir el equilibrio
```

## Qué trae

| Sistema | Qué hace |
|---|---|
| Mundo | biomas con ruido, pueblos con gente, caminos y puentes que siempre conectan todo |
| Mazmorras | salas con pasillos y puertas, o cuevas; cofres, fuentes, un jefe al fondo |
| Personaje | clases, cuatro atributos, niveles, habilidades (golpe, rayo, área, cura) |
| Combate | por turnos, en grilla de 4 direcciones; críticos, esquivar, veneno, ataques a distancia |
| Enemigos | nivel según el lugar, visión, persecución por el camino más corto |
| Objetos | rareza, adjetivos y apellidos que dan atributos, botín, bolsa, equipo, tienda |
| Encargos | cazar, explorar o vencer a un jefe; se aceptan y se cobran con el alcalde |
| Partida | niebla (visto / a la vista), lugares que se recuerdan, guardar y cargar |
| Controles | teclado, ratón, mandos y dedos (deslizar mueve, tocar señala) dan el mismo `Gesto` |

## Conectarlo con tu juego

El juego escribe `rpg.Pedidos` y lee `rpg.Partida` y `rpg.Sucesos`:

```
use "github.com/xace-subnormal/duna-rpg"

arena Entrada { data Mando: rpg.Control = rpg.control }

process controles
    on     changed(Frame)
    read   Frame, Keys, Pads, Touches, Mouse
    update Mando
    write  rpg.Pedidos
= {
    let (g, c) = rpg.leer(Mando, Frame.dt, Keys + rpg.teclas_de(Pads), Touches, Mouse, 12.0)
    Mando = c
    // Para un toque, la celda sale de tu cámara: aquí, celdas de 16 píxeles.
    let p = match g { rpg.Toque(x, y) => rpg.pedido(g, int(x) / 16, int(y) / 16), else => rpg.pedido(g, 0, 0) }
    if len(p) > 0 { rpg.Pedidos = p }
}

init {
    window("Mi juego", 427, 240)
    load rpg.Motor
    load Entrada
    rpg.Config = rpg.reglas_base() with { mazmorras: 6, dificultad: 120 }
    start rpg.jugar
    start controles
    rpg.Pedidos = [rpg.Nueva(1234, 0)]
}
```

- **Para dibujar:** `Partida.m` es el mapa (`celdas`, `gente`, `sitios`), `Partida.e` el
  estado (`x`, `y`, `criaturas`, `suelo`), `Partida.luz` lo que se ve ahora y
  `rpg.bit(e.visto, i)` lo ya visto. `Partida.charla` es con quién se habla, o -1.
- **Para animar y sonar:** `on each(rpg.Sucesos)`. Cada golpe trae el id y la celda.
- **Reglas propias:** un proceso que lee `Sucesos` y cambia `Partida` cierra un ciclo, así
  que va como `unsafe process` (ver `cangrejos` en `demo.duna`) y no debe escribir `Sucesos`.
- **Contenido:** todo está en `Reglas`. Las clases señalan habilidades y objetos por su
  posición, así que agrega al final de las listas. Mide los cambios con `medir.duna`.
- **Sin procesos:** `rpg.turno(reglas, juego, accion)` es una `fn` pura. En ese caso
  `dunac` avisa que `rpg.jugar` nunca se inicia; se puede ignorar.

## Guardar

El mapa no se guarda: sale otra vez de la semilla. Por eso, cambiar los generadores, o
cuántos pueblos y mazmorras hay en `Reglas`, invalida las partidas viejas. `demo.duna`
muestra cómo guardar y cargar.

En Android, el ejecutor de Duna vacía la carpeta del programa cada vez que abre un `.zip`.
`rpg.ruta_partida(program_path(""), "mi.guardado")` elige la carpeta de arriba, que se conserva.

## Licencia

Apache-2.0 (ver [LICENSE](LICENSE)).
