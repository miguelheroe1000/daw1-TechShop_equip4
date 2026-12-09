
# API - Gestió d'una Botiga en Línia

Aquest document conté l'índex general dels mètodes implementats en `Main.java`, organitzats per mòduls funcionals.

## 1. Convencions del codi

- Tots els mètodes són de tipus `void`, excepte:
    - `cercarIndexClientPerId(int id)`: retorna un `int` amb la posició del client o `-1` si no existeix.
    - `cercarIndexProductePerId(int id)`: retorna un `int` amb la posició del producte o `-1` si no existeix.
- Els mètodes d'interfície són els únics que utilitzen codis de color ANSI per mostrar la informació en terminal.
- Els mètodes `pregunta(String text)` i `opcio(String text)` únicament mostren missatges per pantalla. La lectura de les respostes es realitza mitjançant `scanner.nextLine().trim()`.
- Les dades s'emmagatzemen en vectors paral·lels i matrius.
- Els identificadors permeten localitzar els registres de clients, productes i vendes.

## 2. Índex general de mètodes

Els mètodes estan agrupats segons el mòdul funcional al qual pertanyen.

| Mòdul | Descripció | Documentació |
|---|---|---|
| Interfície d'usuari | Presentació, menús, taules i missatges del sistema. | [ui.md](ui.md) |
| Clients | Cerca, consulta, registre, modificació i baixa de clients. | [customers.md](customers.md) |
| Productes i estoc | Gestió del catàleg i control d'estoc. | [products.md](products.md) |
| Vendes | Gestió de vendes, facturació i historial de compres. | [sales.md](sales.md) |
| Dades i persistència | Inicialització, cerca, registre i emmagatzematge de dades. | [data.md](data.md) |

## 3. Especificació del bucle principal

El mètode `main()` coordina el funcionament general de l'aplicació. És el punt d'entrada del programa i controla el menú principal mitjançant un bucle infinit (`while (true)`).

### 3.1. `main()`

**Signatura:**
```java
void main() throws Exception
```

**Funcionalitat:**

1. Executa `inicialitzarDadesBase()` per carregar les dades de demostració.
2. Executa `carregarDadesFitxer()` per preparar la càrrega de dades des del fitxer.
3. Mostra la capçalera principal mitjançant `mostrarCapcaleraPrincipal()`.
4. Inicia un bucle que mostra el resum general i el menú principal.
5. Llig l'opció introduïda per l'usuari amb `scanner.nextLine().trim()`.
6. Executa l'acció corresponent mitjançant una estructura `switch`.

**Opcions disponibles:**

| Opció | Acció |
|---|---|
| 1 | Accedir al mòdul de gestió de clients (`menuClients()`). |
| 2 | Accedir al mòdul de productes i estoc (`menuProductes()`). |
| 3 | Accedir al mòdul de vendes i facturació (`menuVendes()`). |
| 4 | Guardar les dades (`guardarDadesFitxer()`). |
| 5 | Finalitzar el programa. |

Si l'usuari introdueix una opció incorrecta, es mostra un missatge d'error.

### 3.2. `mostrarCapcaleraPrincipal()`

**Signatura:**
```java
void mostrarCapcaleraPrincipal()
```

**Funcionalitat:**

Mostra la capçalera gràfica de l'aplicació en la terminal.

Inclou:
- El logotip del sistema.
- El nom de la plataforma de comerç electrònic.
- Una descripció de les funcionalitats principals.
- Elements decoratius amb caràcters Unicode i colors ANSI.

Aquest mètode s'executa una vegada quan s'inicia el programa.

### 3.3. `mostrarResumGeneral()`

**Signatura:**
```java
void mostrarResumGeneral()
```

**Funcionalitat:**

Calcula i mostra un resum de l'estat actual de la botiga mitjançant quatre targetes informatives.

Les dades mostrades són:

- **Clients:** nombre de clients registrats i capacitat màxima.
- **Articles:** nombre de productes i unitats totals en estoc.
- **Vendes:** nombre total de comandes registrades.
- **Facturat:** suma dels imports totals de les vendes.

Per calcular la informació, recorre els vectors corresponents i utilitza el mètode `mostrarTargetes()` per presentar els resultats.

### 3.4. `mostrarMenuPrincipal()`

**Signatura:**
```java
void mostrarMenuPrincipal()
```

**Funcionalitat:**

Mostra el panell de control principal amb les cinc opcions disponibles del sistema.

Utilitza una matriu de tipus `String[][]` per emmagatzemar:

- El número de cada opció.
- El nom de l'acció.
- Una breu descripció de la funcionalitat.

Finalment, utilitza el mètode `mostrarTaula()` per presentar les opcions en format de taula.

## 4. Organització de la documentació

La documentació detallada dels mètodes es distribueix en els documents següents:

- [Interfície d'usuari (ui.md)](ui.md): mètodes de presentació, missatges, menús, targetes i taules.
- [Gestió de clients (customers.md)](customers.md): mètodes de consulta, cerca, registre, modificació i baixa de clients.
- [Gestió de productes (products.md)](products.md): mètodes relacionats amb el catàleg i l'estoc.
- [Gestió de vendes (sales.md)](sales.md): mètodes de vendes, facturació i historial de compres.
- [Gestió de dades (data.md)](data.md): mètodes d'inicialització, cerca per identificador, registre i persistència en fitxers.

---

**Fitxer principal:** `Main.java`  
**Projecte:** Gestió d'una Botiga en Línia (E-Commerce)  
**Curs:** 1r FP Informàtica
