
# Mòdul de gestió de clients

Aquest document descriu el funcionament del mòdul de clients de l'aplicació de gestió d'una botiga en línia.

Aquest mòdul permet consultar, cercar, registrar, modificar i donar de baixa clients. Les dades s'emmagatzemen en vectors paral·lels, on cada posició representa un mateix client.

## 1. Estructura de dades dels clients

Les dades dels clients s'emmagatzemen mitjançant els vectors següents:

| Variable | Tipus | Descripció |
|---|---|---|
| `clientIds` | `int[]` | Emmagatzema els identificadors únics dels clients. |
| `clientNoms` | `String[]` | Emmagatzema els noms complets dels clients. |
| `clientEmails` | `String[]` | Emmagatzema les adreces de correu electrònic. |
| `clientTelefons` | `String[]` | Emmagatzema els números de telèfon. |
| `clientActius` | `boolean[]` | Indica si el client està actiu (`true`) o donat de baixa (`false`). |
| `clientCount` | `int` | Indica el nombre actual de clients registrats. |
| `maxClients` | `int` | Defineix la capacitat màxima de clients, establida en 50. |

### Funcionament dels vectors paral·lels

Tots els vectors utilitzen la mateixa posició per representar les dades d'un mateix client.

Per exemple:

| Posició | `clientIds` | `clientNoms` | `clientEmails` | `clientActius` |
|---|---|---|---|---|
| 0 | 101 | Anna Garcia | anna@correu.cat | true |
| 1 | 102 | Bernat Lopez | bernat@correu.cat | true |
| 2 | 103 | Carla Vidal | carla@correu.cat | true |
| 3 | 104 | David Mas | david@correu.cat | true |

D'aquesta manera, per consultar totes les dades d'un client, només cal accedir a la mateixa posició de cada vector.

## 2. Mètodes del mòdul de clients

El mòdul està format per sis mètodes principals que permeten gestionar el cicle de vida dels clients.

### 2.1. `menuClients()`

**Signatura:**
```java
void menuClients()
```

**Funcionalitat:**

És el mètode principal del mòdul de clients. Permet consultar els clients registrats, cercar-los i accedir a les diferents operacions de gestió.

**Funcionament:**

1. Inicia un bucle `while (true)` per mantindre el menú actiu.
2. Mostra la capçalera del mòdul mitjançant `capcalera()`.
3. Mostra tots els clients utilitzant `llistarClients("")`.
4. Mostra el nombre de clients registrats i la capacitat màxima.
5. Sol·licita una cerca per ID, nom, correu electrònic o telèfon.
6. Si l'usuari prem INTRO sense introduir cap dada, torna al menú principal.
7. Recorre els clients i comprova si existeix una coincidència exacta.

**Cerca exacta:**

El sistema compara el text introduït amb els camps següents:

- Nom del client, sense distingir entre majúscules i minúscules.
- Correu electrònic, sense distingir entre majúscules i minúscules.
- Telèfon.
- Identificador numèric.
- Identificador precedit del símbol `#`.

Per exemple, per al client amb ID 101, les cerques següents són vàlides:

| Entrada | Resultat |
|---|---|
| `101` | Coincidència exacta. |
| `#101` | Coincidència exacta. |
| `Anna Garcia` | Coincidència exacta. |
| `anna@correu.cat` | Coincidència exacta. |
| `611223344` | Coincidència exacta. |

**Si existeix una coincidència exacta:**

Executa `gestionarClient(idx)` per mostrar la fitxa del client i les seues opcions de gestió.

**Si no existeix una coincidència exacta:**

1. Mostra les coincidències parcials mitjançant `llistarClients(entrada)`.
2. Mostra un avís indicant que no s'ha trobat cap coincidència exacta.
3. Pregunta si l'usuari vol registrar un client nou amb el text introduït.
4. Si la resposta comença per `S`, executa `donarAltaClient(entrada)`.

### 2.2. `llistarClients(String filtre)`

**Signatura:**
```java
void llistarClients(String filtre)
```

**Paràmetres:**

| Paràmetre | Tipus | Descripció |
|---|---|---|
| `filtre` | `String` | Text que s'utilitza per filtrar els clients. Una cadena buida permet mostrar-los tots. |

**Funcionalitat:**

Mostra els clients registrats en una taula, amb les seues dades principals i l'estat actual.

**Funcionament:**

1. Crea una matriu `String[][]` per emmagatzemar els registres que es mostraran.
2. Recorre tots els clients registrats mitjançant un bucle `for`.
3. Construeix un text amb l'ID, el nom, el correu i el telèfon de cada client.
4. Comprova si el text conté el filtre introduït mitjançant `contains()`.
5. Utilitza `toLowerCase()` per fer que la cerca parcial no distingisca entre majúscules i minúscules.
6. Obté l'estat del client:
    - `BADGE_ACTIU` si està actiu.
    - `BADGE_BAIXA` si està donat de baixa.
7. Afig les dades coincidents a la matriu.
8. Utilitza `mostrarTaula()` per presentar els resultats.

**Columnes de la taula:**

| Columna | Informació |
|---|---|
| ID | Identificador del client. |
| NOM DEL CLIENT | Nom complet. |
| CORREU ELECTRÒNIC | Adreça de correu. |
| TELÈFON | Número de contacte. |
| ESTAT | Situació actual del client. |

**Exemples d'ús:**

```java
llistarClients("");
```

Mostra tots els clients registrats.

```java
llistarClients("Anna");
```

Mostra els clients que contenen el text `Anna` en algun dels camps de cerca.

### 2.3. `gestionarClient(int idx)`

**Signatura:**
```java
void gestionarClient(int idx)
```

**Paràmetres:**

| Paràmetre | Tipus | Descripció |
|---|---|---|
| `idx` | `int` | Posició del client dins dels vectors. |

**Funcionalitat:**

Mostra la fitxa completa d'un client i permet accedir a les operacions de modificació o baixa.

**Funcionament:**

1. Mostra el títol de la fitxa del client.
2. Mostra les seues dades:
    - Identificador.
    - Nom.
    - Correu electrònic.
    - Telèfon.
    - Estat.
3. Mostra l'historial de compres mitjançant `llistarVendes(clientIds[idx], -1, "")`.
4. Sol·licita a l'usuari una acció.

**Accions disponibles:**

| Opció | Acció | Mètode executat |
|---|---|---|
| `M` | Modificar les dades del client. | `modificarClient(idx)` |
| `E` | Donar de baixa el client. | `eliminarClient(idx)` |
| INTRO | Tornar a la llista de clients. | Cap acció addicional. |

Si s'introdueix una opció no reconeguda, es mostra un avís i es torna a la llista de clients.

### 2.4. `modificarClient(int idx)`

**Signatura:**
```java
void modificarClient(int idx)
```

**Paràmetres:**

| Paràmetre | Tipus | Descripció |
|---|---|---|
| `idx` | `int` | Posició del client que es vol modificar. |

**Funcionalitat:**

Permet actualitzar el nom, el correu electrònic i el telèfon d'un client existent.

**Funcionament:**

1. Mostra el títol de modificació amb l'ID del client.
2. Indica que l'usuari pot prémer INTRO per mantindre les dades actuals.
3. Sol·licita el nou nom.
4. Sol·licita el nou correu electrònic.
5. Sol·licita el nou telèfon.
6. Actualitza únicament els camps que compleixen les validacions.

**Validacions:**

| Camp | Condició | Comportament |
|---|---|---|
| Nom | Ha de tindre almenys 3 caràcters (`length() >= 3`). | Si és vàlid, s'actualitza. |
| Correu | Ha de contindre `@` i `.`. | Si és vàlid, s'actualitza en minúscules. |
| Telèfon | No pot estar buit. | Si s'introdueix un valor, s'actualitza. |

**Comportament especial:**

- Si l'usuari prem INTRO, es manté el valor anterior.
- Si el nom no compleix la longitud mínima, es mostra un error i es conserva el nom anterior.
- Si el correu no compleix les condicions, es mostra un error i es conserva el correu anterior.
- El telèfon només es modifica si s'introdueix un valor.

Finalment, mostra un missatge de confirmació mitjançant `ok()`.

### 2.5. `eliminarClient(int idx)`

**Signatura:**
```java
void eliminarClient(int idx)
```

**Paràmetres:**

| Paràmetre | Tipus | Descripció |
|---|---|---|
| `idx` | `int` | Posició del client que es vol donar de baixa. |

**Funcionalitat:**

Permet donar de baixa un client mitjançant una confirmació de l'usuari.

**Funcionament:**

1. Pregunta si l'usuari confirma la baixa del client.
2. Llig la resposta introduïda.
3. Comprova si la resposta comença per `S`.
4. Si la resposta és afirmativa, modifica l'estat del client.
5. Si la resposta és negativa, cancel·la l'operació.

**Baixa lògica:**

El sistema no elimina físicament el registre ni esborra les seues dades dels vectors.

Únicament modifica el valor del vector `clientActius`:

```java
clientActius[idx] = false;
```

Això significa que el client continua registrat, però apareix amb l'estat `BAIXA`.

**Resultats possibles:**

| Resposta | Resultat |
|---|---|
| `S` o `s` | El client queda donat de baixa. |
| `N` o `n` | L'operació es cancel·la. |
| INTRO | L'operació es cancel·la. |

### 2.6. `donarAltaClient(String nom)`

**Signatura:**
```java
void donarAltaClient(String nom)
```

**Paràmetres:**

| Paràmetre | Tipus | Descripció |
|---|---|---|
| `nom` | `String` | Nom introduït durant la cerca, que s'utilitza inicialment com a proposta de nom del nou client. |

**Funcionalitat:**

Registra un nou client en el sistema a partir d'una cerca sense coincidència exacta.

**Funcionament:**

1. Comprova que no s'haja assolit la capacitat màxima de clients (`maxClients`).
2. Sol·licita el nom complet del client.
3. Permet mantindre el nom proposat o introduir-ne un altre.
4. Comprova que el nom tinga almenys 3 caràcters.
5. Sol·licita el correu electrònic.
6. Comprova que el correu continga `@` i `.`.
7. Sol·licita el telèfon de contacte.
8. Executa `afegirClient()` per guardar les dades en els vectors.
9. Mostra un missatge de confirmació amb l'identificador assignat.

**Validacions:**

| Camp | Condició | Resultat si no és vàlid |
|---|---|---|
| Capacitat | `clientCount < maxClients` | No permet registrar més clients. |
| Nom | Almenys 3 caràcters. | Cancel·la el registre. |
| Correu | Ha de contindre `@` i `.`. | Cancel·la el registre. |
| Telèfon | Es demana a l'usuari. | No té una validació específica implementada. |

**Assignació de l'identificador:**

L'ID es calcula mitjançant la fórmula:

```java
101 + clientCount
```

Per exemple:

| Nombre de clients abans de l'alta | Nou identificador |
|---|---|
| 4 | 105 |
| 5 | 106 |
| 6 | 107 |

El registre es realitza mitjançant:

```java
afegirClient(101 + clientCount, nom, email, telefon, true);
```

El nou client s'incorpora amb l'estat actiu (`true`).

## 3. Resum dels mètodes del mòdul

| Mètode | Funcionalitat principal |
|---|---|
| `menuClients()` | Gestiona el menú i les cerques de clients. |
| `llistarClients(String filtre)` | Mostra tots els clients o filtra els resultats. |
| `gestionarClient(int idx)` | Mostra la fitxa i les accions disponibles. |
| `modificarClient(int idx)` | Actualitza les dades del client. |
| `eliminarClient(int idx)` | Dona de baixa un client sense eliminar-ne les dades. |
| `donarAltaClient(String nom)` | Registra un client nou. |

## 4. Relació amb altres mètodes

El mòdul de clients utilitza altres mètodes generals del programa per completar les seues operacions:

| Mètode relacionat | Utilització |
|---|---|
| `afegirClient()` | Guarda les dades d'un client en els vectors. |
| `cercarIndexClientPerId()` | Localitza la posició d'un client mitjançant el seu identificador. |
| `llistarVendes()` | Mostra l'historial de compres del client. |
| `mostrarTaula()` | Presenta els clients en format de taula. |
| `capcalera()` | Mostra la capçalera del mòdul. |
| `titol()` | Mostra els títols de les seccions. |
| `pregunta()` | Mostra preguntes a l'usuari. |
| `opcio()` | Sol·licita una opció de gestió. |
| `ok()` | Mostra confirmacions d'èxit. |
| `error()` | Mostra missatges d'error. |
| `avis()` | Mostra advertències. |
| `dada()` | Presenta les dades de la fitxa del client. |

---

**Fitxer principal:** `Main.java`  
**Mòdul documentat:** Gestió de clients  
**Capacitat màxima:** 50 clients
