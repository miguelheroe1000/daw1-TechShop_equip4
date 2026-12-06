
# Interfície d'usuari (UI)

Aquest document descriu els mètodes i les constants responsables de la presentació visual de l'aplicació en la terminal.

La interfície utilitza codis de color ANSI, caràcters Unicode i estructures visuals com taules, targetes i missatges d'estat per facilitar la interacció amb l'usuari.

## 1. Paleta de colors ANSI

Les variables següents defineixen els codis ANSI utilitzats per donar color i format als textos de la terminal.

| Constant | Codi ANSI | Descripció |
|---|---|---|
| `RST` | `\u001B[0m` | Restableix el format i el color per defecte. |
| `BLD` | `\u001B[1m` | Mostra el text en negreta. |
| `DIM` | `\u001B[2m` | Mostra el text amb menys intensitat. |
| `BCK` | `\u001B[30m` | Color negre per al text. |
| `RED` | `\u001B[91m` | Color roig brillant. |
| `GRN` | `\u001B[92m` | Color verd brillant. |
| `YLW` | `\u001B[93m` | Color groc brillant. |
| `BLU` | `\u001B[94m` | Color blau brillant. |
| `PUR` | `\u001B[95m` | Color porpra brillant. |
| `CYN` | `\u001B[96m` | Color cian brillant. |
| `WHT` | `\u001B[97m` | Color blanc brillant. |
| `EMP` | `""` | Cadena buida, utilitzada per a mantindre l'alineació visual. |
| `BRED` | `\u001B[41m` | Color roig de fons. |
| `BGRN` | `\u001B[42m` | Color verd de fons. |
| `BYLW` | `\u001B[43m` | Color groc de fons. |

**Nota:** Els codis ANSI no representen caràcters visibles, sinó instruccions que la terminal interpreta per modificar l'aparença del text.

## 2. Etiquetes d'estat (Badges)

Les etiquetes d'estat són combinacions de colors de text, colors de fons i negreta que permeten identificar visualment l'estat dels registres.

| Constant | Aparença | Significat |
|---|---|---|
| `BADGE_ACTIU` | Verd amb text negre: ACTIU | El client està actiu. |
| `BADGE_BAIXA` | Roig amb text blanc: BAIXA | El client està donat de baixa. |
| `BADGE_EN_ESTOC` | Verd amb text negre: EN ESTOC | El producte està disponible. |
| `BADGE_BAIX` | Groc amb text negre: BAIX | El producte té poc estoc. |
| `BADGE_ESGOTAT` | Roig amb text blanc: ESGOTAT | El producte no té unitats disponibles. |

Aquestes etiquetes s'utilitzen dins de les taules per mostrar l'estat dels clients i dels productes d'una manera ràpida i visual.

## 3. Mètodes de text i missatges

Aquests mètodes s'encarreguen de mostrar títols, avisos, errors, preguntes i informació en la terminal.

| Mètode | Paràmetres | Funcionalitat |
|---|---|---|
| `titol(String text)` | Text que es vol mostrar. | Mostra un títol en groc, negreta i amb símbols decoratius. |
| `nota(String text)` | Text informatiu. | Mostra una nota amb intensitat reduïda. |
| `ok(String text)` | Missatge de confirmació. | Mostra un missatge d'èxit amb color verd. |
| `error(String text)` | Missatge d'error. | Mostra un missatge d'error amb fons roig. |
| `avis(String text)` | Missatge d'advertència. | Mostra una advertència amb fons groc. |
| `pregunta(String text)` | Pregunta per a l'usuari. | Mostra una pregunta amb color cian. |
| `opcio(String text)` | Text de l'opció. | Mostra un indicador per a sol·licitar una opció a l'usuari. |
| `dada(String etiqueta, String valor)` | Etiqueta i valor. | Mostra una dada amb l'etiqueta en cian i el valor en blanc i negreta. |
| `capcalera(String color, String text)` | Color i text. | Mostra un missatge dins d'un requadre amb vores Unicode i el color indicat. |

### Exemple de visualització

Les crides següents mostren com s'utilitzen els mètodes:

```java
titol("MENÚ PRINCIPAL");
nota("Selecciona una opció del menú.");
ok("Operació realitzada correctament.");
error("No s'ha pogut completar l'operació.");
avis("Revisa les dades introduïdes.");
pregunta("Introdueix el teu nom");
opcio("Tria una opció [1-5]");
dada("Nom", "Anna Garcia");
capcalera(GRN, "MÒDUL DE CLIENTS");
```

**Resultat aproximat en la terminal:**

```text
✦ MENÚ PRINCIPAL ✦

  Selecciona una opció del menú.

[✔ ÈXIT] Operació realitzada correctament.

[✘ ERROR] No s'ha pogut completar l'operació.

[⚠ ATENCIÓ] Revisa les dades introduïdes.

  ▪ Introdueix el teu nom:

➤ Tria una opció [1-5]:

  Nom       Anna Garcia

╭─────────────────────────────────────────────────────────────────────────────╮
│ MÒDUL DE CLIENTS                                                            │
╰─────────────────────────────────────────────────────────────────────────────╯
```

**Funcionament de la lectura de dades:**

Els mètodes `pregunta()` i `opcio()` únicament mostren el missatge en pantalla. No llegeixen cap dada.

La lectura de la resposta es realitza separadament mitjançant:

```java
String resposta = scanner.nextLine().trim();
```

- `scanner.nextLine()` llig el text introduït per l'usuari.
- `trim()` elimina els espais en blanc del principi i del final.

## 4. Mètodes d'estructures visuals

### 4.1. `mostrarTargetes(String[] titols, String[] valors)`

**Funcionalitat:**

Mostra un conjunt de targetes informatives alineades horitzontalment en la terminal.

**Paràmetres:**

| Paràmetre | Tipus | Descripció |
|---|---|---|
| `titols` | `String[]` | Vector amb els títols de les targetes. |
| `valors` | `String[]` | Vector amb els valors que es mostraran en cada targeta. |

**Funcionament:**

1. Defineix quatre colors: cian, blau, porpra i verd.
2. Recorre els vectors de títols i valors mitjançant un bucle `for`.
3. Construeix quatre línies de text:
    - `dalt`: part superior de les targetes.
    - `mig`: títols de les targetes.
    - `valor`: informació principal de cada targeta.
    - `baix`: part inferior de les targetes.
4. Utilitza `formatted()` per alinear els valors dins de cada targeta.
5. Mostra les quatre línies amb `println()`.

**Exemple d'ús:**

```java
mostrarTargetes(
    new String[]{"CLIENTS", "ARTICLES", "VENDES", "FACTURAT"},
    new String[]{"4 / 50", "5 (88 un.)", "2 comandes", "799.49 €"}
);
```

**Resultat aproximat:**

```text
╭────────────────────╮  ╭────────────────────╮
│ CLIENTS            │  │ ARTICLES           │
│               4/50 │  │          5 (88 un.)│
╰────────────────────╯  ╰────────────────────╯

╭────────────────────╮  ╭────────────────────╮
│ VENDES             │  │ FACTURAT           │
│         2 comandes │  │            799.49 €│
╰────────────────────╯  ╰────────────────────╯
```

*Nota: La representació és orientativa. El mètode original col·loca totes les targetes en una mateixa fila.*

### 4.2. `mostrarTaula(String[] capcaleres, int[] amplades, String[][] files, int numFiles)`

**Funcionalitat:**

Mostra informació organitzada en forma de taula amb vores, columnes i files.

**Paràmetres:**

| Paràmetre | Tipus | Descripció |
|---|---|---|
| `capcaleres` | `String[]` | Vector amb els noms de les columnes. |
| `amplades` | `int[]` | Vector amb l'amplada reservada per a cada columna. |
| `files` | `String[][]` | Matriu que conté les dades que es mostraran. |
| `numFiles` | `int` | Nombre de files que s'han de mostrar. |

**Funcionament:**

1. Comprova si `numFiles` és igual a zero. Si no hi ha registres, mostra un missatge informatiu i finalitza el mètode.
2. Dibuixa la vora superior amb caràcters Unicode.
3. Mostra les capçaleres de les columnes.
4. Dibuixa una línia separadora entre les capçaleres i les dades.
5. Recorre la matriu `files` i mostra cada registre.
6. Assigna colors diferents segons la columna i la fila:
    - La primera columna es mostra en groc i negreta.
    - La resta alterna entre blanc i cian.
7. Dibuixa la vora inferior de la taula.

#### Càlcul de l'amplada visible

Per a mostrar correctament les dades, el mètode necessita calcular la llargària real del text sense comptar els codis de color ANSI.

Utilitza aquesta expressió:

```java
int visible = files[f][c]
    .replaceAll("\u001B\\[[;\\d]*m", "")
    .length();
```

**Explicació:**

- `files[f][c]`: accedeix a la dada situada en la fila `f` i la columna `c`.
- `replaceAll(...)`: substitueix els codis ANSI per una cadena buida.
- `\u001B`: identifica el caràcter especial ESC dels codis ANSI.
- `\\[` i `\\]`: permeten identificar els claudàtors dins de l'expressió regular.
- `[;\\d]*`: identifica els paràmetres numèrics i els punts i comes dels codis de color.
- `.length()`: calcula la llargària del text visible després d'eliminar els codis ANSI.

A continuació, utilitza el resultat per calcular els espais necessaris:

```java
" ".repeat(Math.max(0, amplades[c] - visible - 1))
```

Això permet completar l'espai de cada columna i mantindre les vores de la taula alineades, encara que les dades continguen colors ANSI.

#### Exemple d'ús

```java
String[] capcaleres = {"ID", "NOM", "ESTAT"};

int[] amplades = {6, 20, 12};

String[][] files = {
    {"#101", "Anna Garcia", BADGE_ACTIU},
    {"#102", "Bernat Lopez", BADGE_BAIXA}
};

mostrarTaula(capcaleres, amplades, files, 2);
```

**Resultat aproximat:**

```text
╭──────┬────────────────────┬────────────╮
│ ID   │ NOM                │ ESTAT      │
├──────┼────────────────────┼────────────┤
│ #101 │ Anna Garcia        │ ACTIU      │
│ #102 │ Bernat Lopez       │ BAIXA      │
╰──────┴────────────────────┴────────────╯
```

## 5. Resum dels mètodes d'interfície

| Mètode | Tipus de funcionalitat |
|---|---|
| `titol()` | Títols de seccions. |
| `nota()` | Informació complementària. |
| `ok()` | Missatges d'èxit. |
| `error()` | Missatges d'error. |
| `avis()` | Advertències. |
| `pregunta()` | Preguntes a l'usuari. |
| `opcio()` | Sol·licitud d'opcions. |
| `dada()` | Presentació de dades. |
| `capcalera()` | Requadres informatius. |
| `mostrarTargetes()` | Targetes de resum. |
| `mostrarTaula()` | Taules de dades. |

**Fitxer principal:** `Main.java`  
**Secció documentada:** MÈTODES D'INTERFÍCIE  
**Projecte:** Gestió d'una Botiga en Línia (E-Commerce)
