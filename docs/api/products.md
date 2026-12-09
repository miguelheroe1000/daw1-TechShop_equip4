
# API - Mòdul de Productes i Control d'Estoc

## Mètodes d'operació sobre el catàleg

Aquests mètodes permeten modificar, reposar, eliminar i donar
d'alta productes en el catàleg de TechShop. La informació dels
productes es gestiona mitjançant vectors paral·lels.

### 1. `modificarProducte(int idx)`

**Descripció:**

Permet modificar les dades d'un producte existent en el catàleg:
nom, categoria, preu i estoc.

**Paràmetres:**

| Paràmetre | Tipus | Descripció |
| --- | --- | --- |
| `idx` | `int` | Índex del producte dins dels vectors. |

**Valor de retorn:** `void`. No retorna cap valor.

**Funcionament i validacions:**

- Mostra les dades actuals del producte.
- Permet mantindre els valors originals prement INTRO.
- El nom ha de contindre almenys 2 caràcters.
- El preu ha de ser superior a zero.
- L'estoc ha de ser igual o superior a zero.
- Si es produeix un error de format numèric, mostra un missatge
  d'error.
- Les modificacions vàlides s'apliquen directament als vectors
  corresponents.

**Exemple d'ús:**

```java
modificarProducte(2);
```

Permet modificar el producte situat en la tercera posició
dels vectors.

---

### 2. `reposarEstoc(int idx)`

**Descripció:**

Permet incrementar la quantitat d'unitats disponibles d'un
producte existent en el magatzem.

**Paràmetres:**

| Paràmetre | Tipus | Descripció |
| --- | --- | --- |
| `idx` | `int` | Índex del producte que es vol reposar. |

**Valor de retorn:** `void`. No retorna cap valor.

**Funcionament i validacions:**

- Mostra el nom del producte i el seu estoc actual.
- Sol·licita la quantitat d'unitats que es vol afegir.
- La quantitat introduïda ha de ser un nombre enter superior
  a zero.
- Actualitza l'estoc mitjançant l'operació:

  `producteEstoc[idx] += quantitat;`

- Mostra un missatge de confirmació amb el nou estoc.
- Si la quantitat no és vàlida, mostra un missatge d'error
  i no modifica l'estoc.

**Exemple d'ús:**

```java
reposarEstoc(3);
```

Si el producte té 10 unitats i l'usuari introdueix 5,
el nou estoc serà de 15 unitats.

---

### 3. `eliminarProducte(int idx)`

**Descripció:**

Permet eliminar físicament un producte del catàleg,
mantenint la coherència dels vectors paral·lels.

**Paràmetres:**

| Paràmetre | Tipus | Descripció |
| --- | --- | --- |
| `idx` | `int` | Índex del producte que es vol eliminar. |

**Valor de retorn:** `void`. No retorna cap valor.

**Funcionament i validacions:**

- Comprova si el producte té vendes registrades en l'historial.
- Mostra un avís si existeixen vendes associades.
- Sol·licita la confirmació de l'usuari abans d'eliminar-lo.
- Si l'usuari no confirma l'operació, no es realitza cap canvi.
- Desplaça una posició cap a l'esquerra tots els elements
  posteriors al producte eliminat en els vectors següents:
    - `producteIds`
    - `producteNoms`
    - `producteCategories`
    - `productePreus`
    - `producteEstoc`
- Decrementa el comptador de productes amb `producteCount--`.

**Exemple d'ús:**

```java
eliminarProducte(1);
```

Elimina el segon producte del catàleg, si l'usuari confirma
l'operació, i reorganitza els vectors.

---

### 4. `donarAltaProducte(String nom)`

**Descripció:**

Permet registrar un nou producte en el catàleg, assignant-li
automàticament un identificador.

**Paràmetres:**

| Paràmetre | Tipus | Descripció |
| --- | --- | --- |
| `nom` | `String` | Nom inicial del producte que es vol registrar. |

**Valor de retorn:** `void`. No retorna cap valor.

**Funcionament i validacions:**

- Comprova que no s'ha assolit la capacitat màxima del catàleg
  (`maxProductes`).
- Sol·licita el nom complet del producte.
- El nom ha de contindre almenys 2 caràcters.
- Sol·licita la categoria comercial. Si es deixa buida,
  assigna la categoria `General`.
- El preu ha de ser superior a zero.
- L'estoc inicial ha de ser igual o superior a zero.
- Calcula l'identificador més alt dels productes existents
  mitjançant `Math.max()`.
- Assigna al nou producte l'identificador màxim més 1.
- Registra el producte mitjançant el mètode `afegirProducte()`.
- Mostra un missatge de confirmació o d'error segons el
  resultat de l'operació.

**Exemple d'ús:**

```java
donarAltaProducte("Webcam FullHD");
```

Permet registrar un nou producte introduint, per exemple,
les dades següents:

| Camp | Valor |
| --- | --- |
| Nom | Webcam FullHD |
| Categoria | Accessoris |
| Preu | 34.90 € |
| Estoc inicial | 12 unitats |

Si l'identificador més alt del catàleg és 10, el nou
producte rebrà l'identificador 11.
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
