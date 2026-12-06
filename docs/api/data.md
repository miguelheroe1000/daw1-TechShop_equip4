
# Gestió de dades

Aquest document descriu els mètodes auxiliars encarregats de gestionar les dades de clients, productes i vendes dins de l'aplicació.

Les dades s'emmagatzemen en vectors paral·lels, on cada posició representa un registre. Els mètodes d'aquest mòdul permeten localitzar registres, afegir-ne de nous i inicialitzar les dades de demostració.

## 1. Cerca per identificador

Aquests mètodes permeten localitzar la posició d'un client o producte dins dels vectors mitjançant el seu identificador.

### 1.1. `cercarIndexClientPerId(int id)`

**Signatura:**
```java
int cercarIndexClientPerId(int id)
```

**Paràmetres:**

| Paràmetre | Tipus | Descripció |
|---|---|---|
| `id` | `int` | Identificador del client que es vol buscar. |

**Tipus de retorn:** `int`

**Funcionalitat:**

Busca un client mitjançant el seu identificador dins del vector `clientIds` i retorna la posició on es troba.

**Funcionament:**

1. Recorre el vector `clientIds` des de la posició `0` fins a `clientCount - 1`.
2. Compara l'identificador introduït amb cada element del vector.
3. Si troba una coincidència, retorna la posició corresponent.
4. Si acaba el recorregut sense trobar el client, retorna `-1`.

**Exemple d'ús:**

```java
int index = cercarIndexClientPerId(101);
```

Si el client amb ID `101` es troba en la primera posició, el resultat serà `0`.

**Valors de retorn:**

| Resultat | Significat |
|---|---|
| `0` o superior | Posició del client dins dels vectors. |
| `-1` | No existeix cap client amb aquest identificador. |

### 1.2. `cercarIndexProductePerId(int id)`

**Signatura:**
```java
int cercarIndexProductePerId(int id)
```

**Paràmetres:**

| Paràmetre | Tipus | Descripció |
|---|---|---|
| `id` | `int` | Identificador del producte que es vol buscar. |

**Tipus de retorn:** `int`

**Funcionalitat:**

Busca un producte mitjançant el seu identificador dins del vector `producteIds` i retorna la posició on es troba.

**Funcionament:**

1. Recorre el vector `producteIds` des de la posició `0` fins a `producteCount - 1`.
2. Compara l'identificador introduït amb cada element del vector.
3. Si troba una coincidència, retorna la posició corresponent.
4. Si no troba el producte, retorna `-1`.

**Exemple d'ús:**

```java
int index = cercarIndexProductePerId(3);
```

Si el producte amb ID `3` es troba en la tercera posició, el resultat serà `2`.

**Valors de retorn:**

| Resultat | Significat |
|---|---|
| `0` o superior | Posició del producte dins dels vectors. |
| `-1` | No existeix cap producte amb aquest identificador. |

## 2. Alta d'elements als vectors

Els mètodes d'alta permeten incorporar nous registres als vectors paral·lels.

Les dades sempre s'afegeixen al final dels registres existents, utilitzant el comptador corresponent com a índex.

### 2.1. `afegirClient(int id, String nom, String email, String telefon, boolean actiu)`

**Signatura:**
```java
void afegirClient(int id, String nom, String email,
                  String telefon, boolean actiu)
```

**Paràmetres:**

| Paràmetre | Tipus | Descripció |
|---|---|---|
| `id` | `int` | Identificador del client. |
| `nom` | `String` | Nom complet del client. |
| `email` | `String` | Correu electrònic del client. |
| `telefon` | `String` | Telèfon de contacte. |
| `actiu` | `boolean` | Estat del client (`true` o `false`). |

**Funcionalitat:**

Afig un nou client als vectors corresponents.

**Funcionament:**

1. Utilitza `clientCount` com a posició on guardar les dades.
2. Guarda l'identificador en `clientIds`.
3. Guarda el nom en `clientNoms`.
4. Guarda el correu en `clientEmails`.
5. Guarda el telèfon en `clientTelefons`.
6. Guarda l'estat en `clientActius`.
7. Incrementa `clientCount` en una unitat.

**Exemple d'ús:**

```java
afegirClient(105, "Elena Torres",
             "elena@correu.cat", "655112233", true);
```

El nou client s'emmagatzema en la següent posició disponible dels vectors.

### 2.2. `afegirProducte(int id, String nom, String categoria, double preu, int estoc)`

**Signatura:**
```java
void afegirProducte(int id, String nom, String categoria,
                    double preu, int estoc)
```

**Paràmetres:**

| Paràmetre | Tipus | Descripció |
|---|---|---|
| `id` | `int` | Identificador del producte. |
| `nom` | `String` | Nom del producte. |
| `categoria` | `String` | Categoria a la qual pertany. |
| `preu` | `double` | Preu del producte. |
| `estoc` | `int` | Quantitat d'unitats disponibles. |

**Funcionalitat:**

Afig un nou producte als vectors corresponents del catàleg.

**Funcionament:**

1. Utilitza `producteCount` com a posició disponible.
2. Guarda l'identificador en `producteIds`.
3. Guarda el nom en `producteNoms`.
4. Guarda la categoria en `producteCategories`.
5. Guarda el preu en `productePreus`.
6. Guarda les unitats disponibles en `producteEstoc`.
7. Incrementa `producteCount` en una unitat.

**Exemple d'ús:**

```java
afegirProducte(6, "Ratoli gaming",
               "Accessoris", 29.99, 20);
```

El producte s'incorpora al final dels vectors de productes.

### 2.3. `afegirVenda(int id, int clientId, int producteId, int quantitat, double total, String data)`

**Signatura:**
```java
void afegirVenda(int id, int clientId, int producteId,
                 int quantitat, double total, String data)
```

**Paràmetres:**

| Paràmetre | Tipus | Descripció |
|---|---|---|
| `id` | `int` | Identificador de la venda. |
| `clientId` | `int` | Identificador del client que realitza la compra. |
| `producteId` | `int` | Identificador del producte venut. |
| `quantitat` | `int` | Nombre d'unitats venudes. |
| `total` | `double` | Import total de la venda. |
| `data` | `String` | Data en què es realitza la venda. |

**Funcionalitat:**

Afig una nova venda als vectors corresponents del sistema.

**Funcionament:**

1. Utilitza `vendaCount` com a posició disponible.
2. Guarda l'identificador en `vendaIds`.
3. Guarda l'identificador del client en `vendaClientIds`.
4. Guarda l'identificador del producte en `vendaProducteIds`.
5. Guarda la quantitat venuda en `vendaQuantitats`.
6. Guarda l'import total en `vendaTotals`.
7. Guarda la data en `vendaDates`.
8. Incrementa `vendaCount` en una unitat.

**Exemple d'ús:**

```java
afegirVenda(1003, 102, 2, 2, 39.90, "2026-10-25");
```

Aquesta crida registra una venda amb ID `1003`, associada al client `102` i al producte `2`, amb dues unitats i un import total de `39.90 €`.

## 3. Dades de demostració

### 3.1. `inicialitzarDadesBase()`

**Signatura:**
```java
void inicialitzarDadesBase()
```

**Funcionalitat:**

Inicialitza l'aplicació amb dades de demostració de clients, productes i vendes.

Aquestes dades permeten provar el funcionament del programa sense haver de registrar manualment tots els elements des del principi.

**Funcionament:**

El mètode utilitza els mètodes `afegirClient()`, `afegirProducte()` i `afegirVenda()` per incorporar les dades inicials als vectors.

### Clients inicials

S'afegeixen quatre clients:

| ID | Nom | Correu electrònic | Telèfon | Estat |
|---|---|---|---|---|
| 101 | Anna Garcia | anna@correu.cat | 611223344 | Actiu |
| 102 | Bernat Lopez | bernat@correu.cat | 622334455 | Actiu |
| 103 | Carla Vidal | carla@correu.cat | 633445566 | Actiu |
| 104 | David Mas | david@correu.cat | 644556677 | Actiu |

### Productes inicials

S'afegeixen cinc productes:

| ID | Nom | Categoria | Preu | Estoc |
|---|---|---|---|---|
| 1 | Portatil 15 polzades | Ordinadors | 749.99 € | 10 |
| 2 | Ratoli sense fils | Accessoris | 19.95 € | 25 |
| 3 | Teclat mecanic | Accessoris | 49.50 € | 15 |
| 4 | Monitor 24 4K | Monitors | 189.00 € | 8 |
| 5 | Auriculars Bluetooth | Audio | 39.90 € | 30 |

### Vendes inicials

S'afegeixen dues vendes:

| ID venda | ID client | ID producte | Quantitat | Total | Data |
|---|---|---|---|---|---|
| 1001 | 101 | 1 | 1 | 749.99 € | 2026-10-15 |
| 1002 | 103 | 3 | 1 | 49.50 € | 2026-10-20 |

### Resum de les dades inicials

| Tipus de registre | Quantitat |
|---|---:|
| Clients | 4 |
| Productes | 5 |
| Vendes | 2 |
| Unitats totals en estoc | 88 |

**Moment d'execució:**

Aquest mètode s'executa des de `main()` quan s'inicia el programa, abans de mostrar la capçalera principal.

## 4. Persistència en fitxers

Els mètodes següents formen part de la gestió de dades, però la seua documentació detallada s'ampliarà durant l'Etapa 4 del projecte.

| Mètode | Funcionalitat prevista |
|---|---|
| `guardarDadesFitxer()` | Guardar les dades de clients, productes i vendes en un fitxer. |
| `carregarDadesFitxer()` | Llegir les dades emmagatzemades en un fitxer i carregar-les en els vectors. |

La implementació de la persistència es realitzarà mitjançant les operacions de lectura i escriptura de fitxers de Java NIO, com ara `Files.readString()`.

## 5. Resum dels mètodes del mòdul

| Mètode | Funcionalitat principal |
|---|---|
| `cercarIndexClientPerId(int id)` | Busca un client i retorna la seua posició. |
| `cercarIndexProductePerId(int id)` | Busca un producte i retorna la seua posició. |
| `afegirClient(...)` | Afig un client als vectors. |
| `afegirProducte(...)` | Afig un producte als vectors. |
| `afegirVenda(...)` | Afig una venda als vectors. |
| `inicialitzarDadesBase()` | Carrega les dades inicials de demostració. |
| `guardarDadesFitxer()` | Guarda les dades en un fitxer (Etapa 4). |
| `carregarDadesFitxer()` | Carrega les dades des d'un fitxer (Etapa 4). |

---

**Fitxer principal:** `Main.java`  
**Mòdul documentat:** Gestió de dades  
**Emmagatzematge:** Vectors paral·lels i matrius
