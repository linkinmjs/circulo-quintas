# Círculo de Quintas — Taller de canciones (Loop Sesion)

Herramienta interactiva para componer canciones loopeables sobre el círculo de quintas, aplicando el método de **Armonía Ilustrada** (Brian Callipari). Pensada para el proyecto **Loop Sesion**: vueltas cortas de acordes (1 acorde = 1 compás) que se graban en un looper, con estrofa y estribillo sobre la misma base.

**Es un solo archivo:** abrí `index.html` en cualquier navegador. Sin dependencias, sin servidor, sin build.

## Qué hace

- **Círculo de quintas interactivo**: anillo externo = mayores, interno = menores. Tocás un gajo y el acorde suena (Web Audio) y se agrega a tu vuelta.
- **Armado de vueltas**: campo armónico clickeable de la tonalidad elegida, transformación de acordes (mayor/menor, 7, sus2, sus4, °, +), duplicar, quitar, reordenar la historia.
- **Reproducción del loop** al tempo que definas, con clic de pulso opcional y resaltado del compás sonando.
- **Análisis de glue** (el corazón del método): por cada transición de tu vuelta te dice qué notas comparten los acordes — esas son las notas para sostener cantando — y clasifica el cambio (vecinos íntimos / conectables / salto Bartók). Incluye la transición de reinicio del loop.
- **Curva de tensión**: etiqueta cada acorde como tónica / subdominante / dominante / vuelo respecto de la tonalidad.
- **Sugerencias del libro**: dominante de reinicio, respiración sus4/sus2, función intercambiable, salto de eje de Bartók.
- **Randomizador**: genera vueltas con 14 recetas del libro (I–vi, 4→4m→1, capicúa P/L, ejes de Bartók, etc.) y te dice qué receta usó.
- **Capas visuales** sobre el círculo: campo armónico, transformaciones P/R/L, sustituto tritonal, ejes de Bartók.
- **Guía del libro** integrada: cada regla explicada con cómo usarla dentro de la app.
- **Import/Export JSON**: guardá tu cancionero en un archivo y volvé a cargarlo cuando quieras (las canciones viven en memoria mientras la página está abierta).

## Formato JSON

```json
{
  "app": "loop-sesion-circulo",
  "version": 2,
  "canciones": [
    {
      "title": "Ruta 2",
      "key": "G",
      "tempo": 126,
      "notas": "Letra o ideas…",
      "loop": ["G", "G", "Em", "Em"]
    }
  ]
}
```

Los acordes se aceptan como texto (`"G"`, `"Em"`, `"Esus4"`, `"G7"`, `"B°"`, `"C+"`) o como objetos `{"pc": 7, "type": "maj"}` (pc = pitch class, 0 = C). También se acepta `keyIdx` (posición en el círculo) en lugar de `key`.

En `examples/canciones-loop-sesion.json` están las **10 canciones del cancionero Loop Sesion v2** listas para importar.

## El método, en dos líneas

> El **Glue Mágico**: la melodía es el pegamento entre acordes. Cantá solo notas del acorde que suena; si dos acordes comparten una nota, sostenerla hace el cambio invisible. El resto del libro son mapas (círculo de quintas, P/R/L, ejes) para encontrar esos caminos.

## Roadmap / ideas

- [ ] Voicings de guitarra sugeridos por acorde
- [ ] Patrones rítmicos de strum en la reproducción
- [ ] Melodía guía cantable (notas objetivo por compás) generada desde el análisis de glue
- [ ] Export a MIDI del loop
- [ ] Modo "columnas": fijar acordes intocables y variar el resto

## Créditos

Teoría basada en *Armonía Ilustrada* 1 y 2 de Brian Joel Callipari. Proyecto personal de Mauricio (Loop Sesion) — hecho con la ayuda de Claude.
