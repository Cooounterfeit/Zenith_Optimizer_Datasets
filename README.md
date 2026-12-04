# Zenith · Datasets

Datos de juego para las plantillas de [Zenith Optimizer](https://github.com/Cooounterfeit/Optimizador_RPG).

Una **plantilla** (`.zenith.json`) describe *cómo se calcula* un juego. Este repositorio guarda
*el contenido*: catálogos de objetos, textos, curvas y tablas. La plantilla enlaza estos archivos
por URL; no los lleva dentro.

```
< juego >/
  profile.json          receta de extraccion: de donde salen los datos y como se llaman
  catalog.json          objetos del juego: armas, sets, piezas, curvas de nivel
  codex.<idioma>.json   textos: nombres, descripciones, pasivas
  talents.json          multiplicadores de talento, con nombre y 15 niveles
  constellations.json   constelaciones, por nivel
  artifacts.json        sets con bonos 2pc/4pc y nombres de pieza
  weapons.json          armas con ataque base, mainstat y refinamientos
```

**Regla:** si un archivo crece cuando el juego publica contenido nuevo, va aquí y no en la
plantilla.

---

## `profile.json`: cómo se regenera el dataset

No es configuración de la app. Es la **receta**: qué URLs se piden y qué campo de la fuente
corresponde a qué campo de Zenith. La usa `tools/extract-game-data.mjs`.

```bash
node tools/extract-game-data.mjs datasets/genshin/profile.json datasets/genshin
```

Vive aquí y no en el código de la app por una razón concreta: **quien mantiene un juego puede
corregir su extracción en el mismo PR que el dato**. Si el perfil estuviera en el repositorio del
código, arreglar un personaje mal extraído obligaría a tocar dos repositorios.

Si la fuente cambia de forma —otra API, otro idioma, un campo renombrado— se corrige `profile.json`
y se vuelve a correr. No hace falta tocar la app.

| Sección | Qué declara |
|---|---|
| `source` | de dónde salen los datos y con qué licencia |
| `fetch` | una URL por carpeta; debe devolver la lista completa |
| `map` | qué campo de la fuente es qué campo de Zenith |

**Un juego nuevo no necesita código**: escribe su `profile.json` y su carpeta.

---

## Juegos incluidos

| Carpeta | Juego | Archivos |
|---|---|---|
| `genshin/` | Genshin Impact | `catalog.json`, `codex.en.json` |

---

## Cómo se sirven

La plantilla apunta a un **commit concreto**, no a `main`:

```
https://cdn.jsdelivr.net/gh/Cooounterfeit/Zenith_Optimizer_Datasets@<commit>/genshin/catalog.json
```

Fijar el commit tiene una razón concreta: si apuntara a `main`, cada `push` cambiaría el archivo
bajo los pies de los usuarios y el `sha256` publicado dejaría de coincidir. Con un commit, el
dataset es inmutable y actualizarlo es una decisión explícita — cambiar la URL en la plantilla.

### Probar un archivo sin publicarlo

```
https://cdn.jsdelivr.net/gh/Cooounterfeit/Zenith_Optimizer_Datasets@main/genshin/catalog.json
```

`@main` sirve para verificar mientras se trabaja. **No lo uses en una plantilla publicada.**

---

## Cómo mantener un dataset

Tú no necesitas instalar nada. El flujo es el de cualquier repositorio:

1. **Edita** el archivo de tu juego. Si es grande, edítalo en tu máquina y súbelo.
2. **Abre un pull request** con una frase de qué cambió y de dónde salió el dato.
3. **Un mantenedor lo revisa.** Sin revisión no llega a producción.

### Qué se revisa

- **Que el dato tenga fuente.** "Lo saqué de la wiki" no basta si la wiki no cita al juego.
  Datamine, archivos del juego o exportaciones oficiales, sí.
- **Que no rompa el esquema.** El archivo tiene que seguir el contrato que espera el motor.
- **Que el `sha256` cuadre** con lo que la plantilla publica. Si cambiaste el archivo, hay que
  actualizar el hash — si no, la app lo rechaza y el juego aparece sin textos.

### Añadir un juego nuevo

```
<juego>/
  catalog.json
  codex.<idioma>.json
```

Y avisa en el PR para que alguien genere la plantilla que apunta a tu carpeta. **Este repositorio
no contiene plantillas**: solo datos.

---

## Estructura de `catalog.json`

```jsonc
{
  "kind": "inventory",
  "entries": [
    {
      "key": "AmosBow",          // clave estable; el nombre visible puede traducirse
      "name": "Amos' Bow",
      "type": "weapon",          // o null para piezas de set
      "rarity": 5,
      "requires": { "wt_bow": 1 },   // qué perfil puede equiparlo
      "stats": {
        "weaponAtk": { "base": 45.93, "curve": "GROW_CURVE_ATTACK_301",
                       "ascension": [0, 31.1, 62.2] },
        "atk_":      { "base": 0.108, "curve": "GROW_CURVE_CRITICAL_301",
                       "percent": true }
      },
      "passives": [ { "statId": "atk_", "values": [12, 15, 18, 21, 24] } ]
    }
  ],
  "curves": {
    "90": { "GROW_CURVE_ATTACK_301": 10.9 }    // nivel -> curva -> multiplicador
  }
}
```

**`base` + `curve` + `ascension`, nunca un `value` fijo.** Un `value` se devuelve siempre, sin
mirar el nivel: un arma a nivel 1 pesaría como una a 90 y el optimizador la elegiría por un bono
que no tiene.

Fíjate en la orientación de `curves`: **nivel primero, curva después**. Transpuesto, el
multiplicador cae a 1 y todas las armas valen lo mismo.

---

## Estructura de `codex.<idioma>.json`

```jsonc
{
  "version": "3a5abe456f37",     // identifica el contenido; la app invalida caché con esto
  "profiles": { "Furina": { "name": "...", "title": "...", "constellations": [...] } },
  "items":    { "AmosBow": { "name": "...", "description": "...", "passive": [...] } },
  "sets":     { "GladiatorsFinale": { "name": "...", "bonuses": [...] } }
}
```

Las claves son **ids estables**, no nombres visibles: el nombre se traduce, la clave no.

---

## Versionado

El campo `version` del codex lo calcula el generador a partir del contenido con la versión vacía.
No lo escribas a mano: si lo cambias sin cambiar el cuerpo, la app seguirá sirviendo la copia
vieja desde la caché del navegador.
