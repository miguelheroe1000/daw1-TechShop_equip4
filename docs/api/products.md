# API del Mòdul de Productes i Control d'Estoc

Aquest document descriu les estructures de dades (vectors paral·lels) i els mètodes principals implementats al **Mòdul de Productes i Control d'Estoc**.

---

## 1. Vectors i variables d'estat del mòdul

El mòdul gestiona el catàleg mitjançant vectors paral·lels indexats fins a `producteCount` (amb un límit màxim definit per `maxProductes`):

| Identificador | Tipus inferit | Descripció |
| :--- | :--- | :--- |
| `producteIds` | `int[]` | Identificador numèric únic de cada article (p. ex. `1`, `2`...). Es mostra formatat amb dos dígits (`%02d`) o amb prefix `#` a la cerca. |
| `producteNoms` | `String[]` | Nom descriptiu de cada producte. |
| `producteCategories` | `String[]` | Categoria a la qual pertany cada article. |
| `productePreus` | `double[]` | Preu unitari de cada producte, formatat a dos decimals amb `€` (`%.2f €`). |
| `producteEstoc` | `int[]` | Quantitat d'unitats disponibles en estoc per a cada article. |
| `producteCount` | `int` | Nombre actual d'articles registrats al catàleg (`0` fins a `maxProductes`). |

---

## 2. Especificació de mètodes

### `void menuProductes()`

Bucle interactiu principal del mòdul de productes i estoc.

* **Funcionament:**
    1. Mostra la capçalera del mòdul, llista tots els productes (`llistarProductes("")`) i indica l'ocupació del catàleg (`producteCount / maxProductes`).
    2. Sol·licita una entrada per consola (`ID`, nom o categoria) i la retalla amb `.trim()`. Si l'entrada és buida (`INTRO`), retorna del mètode.
    3. Cerca una **coincidència exacta** entre `0` i `producteCount - 1` comparant `entrada` amb:
        * `producteNoms[i]` (ignorant majúscules/minúscules amb `.equalsIgnoreCase(...)`)
        * `"" + producteIds[i]`
        * `"#" + producteIds[i]`
        * `"%02d".formatted(producteIds[i])`
    4. Si troba coincidència (`idx != -1`), invoca `gestionarProducte(idx)`.
    5. Si no hi ha coincidència exacta, mostra les coincidències parcials (`llistarProductes(entrada)`), un avís i pregunta si es vol donar d'alta un nou article amb el text introduït (`donarAltaProducte(entrada)` si respon `S`).

---

### `void llistarProductes(String filtre)`

Filtra i mostra en format taula (`mostrarTaula`) els articles del catàleg que continguin `filtre` (sense distingir majúscules/minúscules) en el seu ID (`#id` o `%02d`), nom o categoria. Si `filtre` és `""`, mostra tots els articles.

* **Càlcul de la barra visual d'estoc:**
    * Consta de 10 caselles (`█` per als blocs plens i `░` per als buits), on 30 unitats o més omplen les 10 caselles (`Math.min(10, estoc / 3)`).
    * Color de la barra segons l'estoc:
        * `estoc == 0` -> `RED` (roig)
        * `estoc < 10` (i > 0) -> `YLW` (groc)
        * `estoc >= 10` -> `GRN` (verd)

* **Trams d'estoc i disponibilitat:**

| Rang d'estoc | Color de barra | Badge de disponibilitat | Significat |
| :--- | :--- | :--- | :--- |
| `> 10` (`11` o més) | Verd (`GRN`) | `BADGE_EN_ESTOC` | Estoc suficient / normal |
| `1..10` (`1` a `10` inclòs) | Groc (`YLW`) / Verd (`GRN`) si `10` | `BADGE_BAIX` | Estoc baix (cal vigilar/reposar) |
| `0` | Roig (`RED`) | `BADGE_ESGOTAT` | Sense unitats disponibles |

---

### `void gestionarProducte(int idx)`

Mostra la fitxa detallada i l'historial de vendes d'un article concret (posició `idx`) i permet executar una acció sobre ell.

* **Funcionament:**
    1. Mostra les dades de l'article (`ID`, `Nom`, `Categoria`, `Preu` i `Estoc`).
    2. Mostra l'historial de vendes associat a `producteIds[idx]` mitjançant `llistarVendes(-1, producteIds[idx], "")`.
    3. Llig l'acció de l'usuari (en majúscules i sense espais extrems) i l'avalua amb un `switch`:
        * `"M"` -> crida a `modificarProducte(idx)`.
        * `"R"` -> crida a `reposarEstoc(idx)`.
        * `"E"` -> crida a `eliminarProducte(idx)`.
        * `""` (`INTRO`) -> torna sense fer cap acció.
        * Qualsevol altre valor (`default`) -> mostra l'avís `"Acció no reconeguda. Tornant al catàleg de productes."`.