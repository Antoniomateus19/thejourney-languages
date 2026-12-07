# The Journey: language packs

Language packs for the mobile game **The Journey** (Google Play: `com.ulualiquioluali.thejourney`).

English, French and Portuguese are built into the game. Every other language is one small JSON file
in `v1/`, downloaded by the game only when a player picks that language, then kept on the phone.
The game also checks once per launch for a newer `version` of the pack it uses.

## File format (`v1/<code>.json`)

```json
{
  "code": "es",
  "version": 1,
  "strings":   [ { "en": "PLAY AGAIN", "t": "JUGAR DE NUEVO" } ],
  "countries": [ { "c": "ES", "n": "ESPAÑA" } ]
}
```

- `strings`: each English text of the game and its translation (`\n` = new line, same number of lines as the English).
- `countries`: country names by ISO code (`NONE` = not set, `XX` = other).

## Updating a pack

The packs are generated from the game project (`Languages/translations/<code>.txt` and `Languages/build_packs.py`).
Edit the translation there, raise `VERSION` in `build_packs.py`, run it, and push the new `v1/` files here.
Players get the new version the next time they open the game.

Country names come from the Unicode CLDR project (Unicode License v3).
