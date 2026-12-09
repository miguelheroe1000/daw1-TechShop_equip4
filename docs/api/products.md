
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
