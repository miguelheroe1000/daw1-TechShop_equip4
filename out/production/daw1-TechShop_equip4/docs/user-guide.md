# 📖 Manual d'usuari · TechShop

> Document: `projecte/docs/user-guide.md`

Aquest manual explica com utilitzar els mòduls de **clients** i de **productes i estoc** de l'aplicació.

## 1. Abans de començar

Necessites **JDK 25 o superior** i una terminal amb **UTF-8** i colors ANSI (consulta la [guia d'instal·lació](installation.md)).

Des de l'arrel del projecte, executa:

```bash
java projecte/Main.java
```

Si tens `Main.java` directament a l'arrel del repositori, executa `java Main.java`.

> [!WARNING]
> En esta versió **les dades no es guarden**. En eixir del programa es perden les altes, modificacions, baixes i reposicions, i en tornar a entrar es carreguen les dades de demostració.

### Com moure's pel programa

- Escriu l'opció i prem **INTRO**.
- Prem **INTRO** sense escriure res per a tornar arrere.
- En les confirmacions `[s/N]`, només confirma una resposta que comence per `S` o `s`. Qualsevol altra resposta cancel·la.

### Menú principal

```text
✦ PANELL DE CONTROL PRINCIPAL ✦

╭──────┬─────────────────────────┬───────────────────────────────────────────────────╮
│ OPC. │ OPCIÓ                   │ DESCRIPCIÓ DE L'ACCIÓ                             │
├──────┼─────────────────────────┼───────────────────────────────────────────────────┤
│ [1]  │ 👥  GESTIÓ DE CLIENTS   │ Directori interactiu, consulta, historial i altes │
│ [2]  │ 📦  CATÀLEG I ESTOC     │ Catàleg interactiu, consulta, reposició i altes   │
│ [3]  │ 💳  VENDES I FACTURACIÓ │ Mètriques financeres, historial i comandes        │
│ [4]  │ 💾  GUARDAR DADES       │ Persistència al fitxer de dades (Java NIO)        │
│ [5]  │ 🚪  EIXIR DEL SISTEMA   │ Finalitzar sessió de treball                      │
╰──────┴─────────────────────────┴───────────────────────────────────────────────────╯

➤ Tria una opció [1-5]: 1
```

| Opció | Acció | Estat |
|:-----:|-------|-------|
| `[1]` | Gestió de clients | Disponible |
| `[2]` | Catàleg i estoc | Disponible |
| `[3]` | Vendes i facturació | Pendent (Etapa 3) |
| `[4]` | Guardar dades | Pendent (Etapa 4) |
| `[5]` | Eixir del sistema | Disponible |

## 2. Taula resum de casos d'ús (clients i productes)

| Codi | Cas d'ús | Com s'hi accedeix |
|:----:|----------|-------------------|
| **CU-01** | Consultar el directori de clients | `[1]` al menú principal |
| **CU-02** | Cercar un client i consultar la seua fitxa i historial | ID (`101` o `#101`), nom, correu o telèfon |
| **CU-03** | Donar d'alta un nou client | Cerca sense coincidència exacta i confirmació amb `S` |
| **CU-04** | Modificar les dades d'un client | `M` des de la fitxa del client |
| **CU-05** | Donar de baixa un client | `E` des de la fitxa del client |
| **CU-06** | Consultar el catàleg i el nivell d'estoc | `[2]` al menú principal |
| **CU-07** | Cercar un article i consultar la seua fitxa i vendes | ID (`1`, `01` o `#1`) o nom; per categoria es filtra la llista |
| **CU-08** | Donar d'alta un nou article | Cerca sense coincidència exacta i confirmació amb `S` |
| **CU-09** | Modificar les dades d'un article | `M` des de la fitxa de l'article |
| **CU-10** | Reposar estoc o eliminar un article | `R` o `E` des de la fitxa de l'article |

> **Nota:** els casos d'ús **CU-11 a CU-15**, corresponents a Vendes i Persistència, s'afegiran en les Etapes 3 i 4.

## 3. Clients pas a pas

### CU-01 · Consultar el directori de clients

1. Al menú principal, escriu `1` i prem INTRO.
2. Es mostra la taula de clients amb el seu estat (`ACTIU` o `BAIXA`).

```text
╭─────────────────────────────────────────────────────────────────────────────╮
│👥  MÒDUL DE GESTIÓ DE CLIENTS                                               │
╰─────────────────────────────────────────────────────────────────────────────╯

╭──────┬────────────────────────┬──────────────────────────┬────────────┬──────────╮
│ ID   │ NOM DEL CLIENT         │ CORREU ELECTRÒNIC        │ TELÈFON    │ ESTAT    │
├──────┼────────────────────────┼──────────────────────────┼────────────┼──────────┤
│ #101 │ Anna Garcia            │ anna@correu.cat          │ 611223344  │  ACTIU   │
│ #102 │ Bernat Lopez           │ bernat@correu.cat        │ 622334455  │  ACTIU   │
│ #103 │ Carla Vidal            │ carla@correu.cat         │ 633445566  │  ACTIU   │
│ #104 │ David Mas              │ david@correu.cat         │ 644556677  │  ACTIU   │
╰──────┴────────────────────────┴──────────────────────────┴────────────┴──────────╯
  Total de clients registrats: 4 / 50

➤ Cercar client per ID, nom, correu o telèfon (INTRO per a tornar): 101
```

### CU-02 · Cercar un client i consultar la fitxa

1. Dins del mòdul de clients, escriu l'ID (`101` o `#101`), el nom complet, el correu o el telèfon.
2. Si la coincidència és exacta (no importen les majúscules en el nom ni en el correu), s'obri la fitxa.

```text
✦ FITXA DEL CLIENT ✦
  ID        #101
  Nom       Anna Garcia
  Correu    anna@correu.cat
  Telèfon   611223344
  Estat      ACTIU

✦ HISTORIAL DE COMPRES DE ANNA GARCIA ✦
  (Llistat d'historial de vendes disponible a partir de l'Etapa 3)

➤ Tria una acció [M: Modificar dades, E: Donar de baixa, INTRO: Tornar]:
```

Des de la fitxa pots prémer `M` (modificar), `E` (donar de baixa) o INTRO (tornar).

Si escrius només una part (per exemple, `ann`), es mostren les **coincidències parcials** i el programa pregunta si vols donar d'alta un client. Respon `N` i torna a cercar amb la dada completa.

> L'historial de compres encara no es llista: estarà disponible a partir de l'Etapa 3.

### CU-03 · Donar d'alta un nou client

1. En el cercador de clients, escriu el nom del nou client (per exemple, `Elena Pons`).
2. Quan el programa avise que no hi ha cap coincidència exacta, respon `S`.
3. Introdueix les dades:

| Camp | Regla |
|------|-------|
| Nom complet | Mínim 3 caràcters. Amb INTRO s'accepta el text que has cercat. |
| Correu electrònic | Ha de contindre `@` i `.` |
| Telèfon | Text lliure |

4. El programa assigna l'ID automàticament (el primer client nou és el `#105`).

Si el nom o el correu no són vàlids, l'alta es cancel·la i cal començar de nou. La capacitat màxima és de **50 clients**.

### CU-04 · Modificar les dades d'un client

1. Obri la fitxa del client (CU-02) i escriu `M`.
2. Escriu el valor nou de cada camp (nom, correu i telèfon). Amb **INTRO** es manté el valor actual.

Si el nom té menys de 3 caràcters o el correu no és vàlid, es mostra un error i **es manté el valor anterior** d'eixe camp. La resta de canvis sí que s'apliquen.

### CU-05 · Donar de baixa un client

1. Obri la fitxa del client (CU-02) i escriu `E`.
2. Confirma amb `S`.

L'estat canvia a `BAIXA`, però el client **no s'esborra**: continua en el directori i es conserva el seu historial. El menú no permet tornar-lo a activar.

## 4. Productes i estoc pas a pas

### CU-06 · Consultar el catàleg i el nivell d'estoc

1. Al menú principal, escriu `2` i prem INTRO.
2. Es mostra el catàleg amb preu, barra d'estoc i disponibilitat.

```text
╭─────────────────────────────────────────────────────────────────────────────╮
│📦  MÒDUL DE PRODUCTES I CONTROL D'ESTOC                                     │
╰─────────────────────────────────────────────────────────────────────────────╯

╭────┬─────────────────────────┬──────────────┬────────────┬─────────────────────┬────────────────╮
│ ID │ NOM PRODUCTE            │ CATEGORIA    │ PREU UNIT. │ NIVELL D'ESTOC      │ DISPONIBILITAT │
├────┼─────────────────────────┼──────────────┼────────────┼─────────────────────┼────────────────┤
│ 01 │ Portatil 15 polzades    │ Ordinadors   │   749.99 € │ [███░░░░░░░] 10 un. │  BAIX          │
│ 02 │ Ratoli sense fils       │ Accessoris   │    19.95 € │ [████████░░] 25 un. │  EN ESTOC      │
│ 03 │ Teclat mecanic          │ Accessoris   │    49.50 € │ [█████░░░░░] 15 un. │  EN ESTOC      │
│ 04 │ Monitor 24 4K           │ Monitors     │   189.00 € │ [██░░░░░░░░]  8 un. │  BAIX          │
│ 05 │ Auriculars Bluetooth    │ Audio        │    39.90 € │ [██████████] 30 un. │  EN ESTOC      │
╰────┴─────────────────────────┴──────────────┴────────────┴─────────────────────┴────────────────╯
  Total d'articles al catàleg: 5 / 50

➤ Cercar article per ID, nom o categoria (INTRO per a tornar): 1
```

**Com llegir la barra:** té 10 caselles i cada casella plena representa 3 unitats (s'ompli amb 30 o més). El color és roig si no queda estoc, groc amb menys de 10 unitats i verd amb 10 o més.

| Disponibilitat | Unitats |
|----------------|---------|
| `EN ESTOC` | Més de 10 |
| `BAIX` | De 1 a 10 |
| `ESGOTAT` | 0 |

### CU-07 · Cercar un article i consultar la fitxa

1. Dins del catàleg, escriu l'ID (`1`, `01` o `#1`) o el nom complet de l'article.
2. Si la coincidència és exacta, s'obri la fitxa.

```text
✦ FITXA DE L'ARTICLE ✦
  ID        #1
  Nom       Portatil 15 polzades
  Categoria Ordinadors
  Preu      749.99 €
  Estoc     10 un.

✦ HISTORIAL DE VENDES DE 'PORTATIL 15 POLZADES' ✦
  (Llistat d'historial de vendes disponible a partir de l'Etapa 3)

➤ Tria una acció [M: Modificar dades, R: Reposar estoc, E: Eliminar del catàleg, INTRO: Tornar]:
```

També pots escriure una **categoria** (per exemple, `Accessoris`) o una part del nom: es mostra la llista filtrada. Després el programa pregunta si vols donar d'alta un article; respon `N` per a continuar consultant.

> L'historial de vendes de l'article encara no es llista: estarà disponible a partir de l'Etapa 3.

### CU-08 · Donar d'alta un nou article

1. En el cercador del catàleg, escriu el nom del nou article (per exemple, `Webcam HD`).
2. Quan el programa avise que no hi ha cap coincidència exacta, respon `S`.
3. Introdueix les dades:

| Camp | Regla |
|------|-------|
| Nom complet | Mínim 2 caràcters. Amb INTRO s'accepta el text que has cercat. |
| Categoria | Si la deixes buida, serà `General`. |
| Preu unitari | Superior a 0. Escriu els decimals amb **punt** (`29.99`). |
| Estoc inicial | Número enter, 0 o més. |

4. El programa assigna l'ID següent al més alt del catàleg.

Si alguna dada no és vàlida, l'alta es cancel·la. La capacitat màxima és de **50 articles**.

> Segons la configuració regional de l'ordinador, els preus es poden mostrar amb coma, però **sempre cal escriure'ls amb punt**.

### CU-09 · Modificar les dades d'un article

1. Obri la fitxa de l'article (CU-07) i escriu `M`.
2. Escriu el valor nou de cada camp (nom, categoria, preu i estoc). Amb **INTRO** es manté el valor actual.

Un valor no vàlid no s'aplica. Si el preu o l'estoc no és un número, es mostra l'error `Format numèric invàlid` (i, si falla el preu, ja no es pregunta l'estoc). Encara que després aparega el missatge d'èxit, revisa la fitxa.

### CU-10 · Reposar estoc o eliminar un article

**Reposar estoc**

1. Obri la fitxa de l'article i escriu `R`.
2. Indica quantes unitats vols **afegir** (número enter superior a 0).

**Eliminar del catàleg**

1. Obri la fitxa de l'article i escriu `E`.
2. Si l'article té vendes registrades, el programa t'avisa.
3. Confirma amb `S`.

> [!CAUTION]
> A diferència de la baixa d'un client, l'article **s'elimina del catàleg** i no es pot recuperar durant la sessió.

## 5. Eixir del programa

Torna al menú principal (INTRO en el cercador) i escriu `5`. Recorda que els canvis no es guarden.
