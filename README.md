# 🖥️ TechShop · Gestió d'una botiga de tecnologia

![Java 25](https://img.shields.io/badge/Java-25-orange) ![Consola](https://img.shields.io/badge/Interfície-ANSI%20%2B%20Unicode-blue) ![Estat](https://img.shields.io/badge/Estat-En%20desenvolupament-yellow) ![Formació](https://img.shields.io/badge/FP-1r%20DAW-informational)

**TechShop** és una aplicació interactiva de consola per a gestionar una botiga d'informàtica i tecnologia. És un projecte didàctic per a alumnat de **1r de FP d'Informàtica (DAW)**, desenvolupat amb **Java 25** i basat en tipus primitius, `String`, vectors paral·lels i **classes declarades implícitament** (*implicitly declared classes and instance main methods*).

El projecte es desenvolupa per etapes. El codi inicial ja mostra un panell de control amb dades de demostració, menús i components visuals; les operacions completes de gestió i persistència s'incorporaran en etapes posteriors.

## ✨ Les 5 funcionalitats principals

| Mòdul | Funcionalitats previstes | Estat en el `Main.java` facilitat |
| --- | --- | --- |
| 👥 **Gestió de clients** | Directori interactiu; cerca per ID, nom, correu o telèfon; fitxa amb historial de compres; alta, modificació i baixa lògica (`ACTIU` / `BAIXA`). | **Pendent:** hi ha vectors, dades inicials i funcions auxiliars; el menú encara mostra un avís. |
| 📦 **Catàleg i estoc** | Llistat amb barra visual d'estoc i etiquetes `EN ESTOC`, `BAIX`, `ESGOTAT`; cerca per ID, nom o categoria; alta, modificació, reposició i eliminació física. | **Pendent:** hi ha vectors, dades inicials i funcions auxiliars; el menú encara mostra un avís. |
| 💳 **Vendes i facturació** | Targetes estadístiques amb `Math.max`, `Math.min`, mitjana i total; historial, cerca, registre de venda amb descompte d'estoc i tiquet amb codi aleatori (`Random`). | **Parcial:** el resum calcula la facturació total i mostra el nombre de vendes; la resta està pendent. |
| 💾 **Persistència de dades** | Càrrega automàtica en iniciar i guardat manual en `projecte/dades_botiga.txt` amb `Files.readString` i `Files.writeString`. | **Pendent:** la ruta i les crides als mètodes estan definides, però la lectura i l'escriptura no estan implementades. |
| 🎨 **Interfície ANSI** | Taules Unicode (`╭─┬─╮`), targetes KPI i missatges acolorits, amb els codis de color encapsulats en els mètodes d'interfície. | **Implementada** en el panell principal i les funcions de presentació. |

## 🖼️ Vistes de l'aplicació

La vista següent és una **transcripció representativa reconstruïda a partir del `Main.java` facilitat**, no una captura d'una execució real: l'entorn de preparació disposa de Java 21, mentre que el programa requereix Java 25+. S'han respectat les opcions del menú i els valors que es calculen amb les dades de demostració del codi. Els colors ANSI no es veuen en el bloc de text.

### Targetes de resum del panell principal

```text
╭────────────────────╮  ╭────────────────────╮  ╭────────────────────╮  ╭────────────────────╮
│ 👥 CLIENTS         │  │ 📦 ARTICLES        │  │ 💳 VENDES          │  │ 💰 FACTURAT        │
│             4 / 50 │  │         5 (88 un.) │  │         2 comandes │  │           799.49 € │
╰────────────────────╯  ╰────────────────────╯  ╰────────────────────╯  ╰────────────────────╯
```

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

➤ Tria una opció [1-5]:
```

> La capçalera original inclou un logotip gran **TECHSHOP** amb caràcters Unicode i el subtítol «PLATAFORMA DE COMERÇ ELECTRÒNIC». Per a obtindre la captura exacta (amb el logotip, els colors i l'espaiat real), executa el programa en una terminal amb JDK 25+ i substitueix estos blocs per l'eixida copiada.

## 🚀 Execució ràpida

### Requisits

- **JDK 25 o superior**, accessible des del terminal.
- Terminal configurada en **UTF-8**, amb suport per a **ANSI** i caràcters Unicode.
- Situar-se a l'**arrel del repositori** (no dins de `projecte/`).

```bash
java projecte/Main.java
```

El programa inicialitza quatre clients, cinc productes i dues vendes de demostració. El menú permet triar opcions de l'**1** al **5**; l'opció **5** tanca el programa. **En la versió actual, l'opció 4 encara no guarda les dades:** mostra un missatge que indica que la persistència està pendent d'implementar.

## 📚 Documentació per a quatre públics

| Públic | Objectiu | Documents |
| --- | --- | --- |
| **Usuaris** | Aprendre a navegar pels menús i utilitzar les operacions disponibles. | [Guia d'usuari](docs/user-guide.md) · [Resolució de problemes](docs/troubleshooting.md) |
| **Alumnat i desenvolupadors** | Entendre l'estructura del programa, els vectors paral·lels i els mètodes. | [Arquitectura](docs/architecture/overview.md) · [Model de dades](docs/architecture/data-model.md) · [Diagrames](docs/architecture/diagrams.md) · [API](docs/api/README.md) |
| **Col·laboradors** | Seguir les convencions i contribuir al desenvolupament. | [Contribució](CONTRIBUTING.md) · [API](docs/api/README.md) |
| **Responsables de desplegament i manteniment** | Preparar l'entorn, executar l'aplicació i resoldre incidències. | [Instal·lació](docs/installation.md) · [Desplegament](docs/deployment.md) · [Resolució de problemes](docs/troubleshooting.md) |

### Índex dels 6 elements documentals

| Element | Fitxers | Contingut |
| --- | --- | --- |
| **1. Guia d'usuari** | [`docs/user-guide.md`](docs/user-guide.md) | Navegació i operacions del programa. |
| **2. Arquitectura i model de dades** | [`docs/architecture/overview.md`](docs/architecture/overview.md) · [`docs/architecture/data-model.md`](docs/architecture/data-model.md) · [`docs/architecture/diagrams.md`](docs/architecture/diagrams.md) | Organització, vectors paral·lels i diagrames. |
| **3. Referència de l'API** | [`docs/api/README.md`](docs/api/README.md) | Mètodes, paràmetres i responsabilitats. |
| **4. Contribució** | [`CONTRIBUTING.md`](CONTRIBUTING.md) | Bones pràctiques i flux de treball col·laboratiu. |
| **5. Instal·lació i desplegament** | [`docs/installation.md`](docs/installation.md) · [`docs/deployment.md`](docs/deployment.md) | Requisits i posada en marxa. |
| **6. Resolució de problemes** | [`docs/troubleshooting.md`](docs/troubleshooting.md) | Incidències i solucions habituals. |

> **Nota sobre els enllaços:** estes són les rutes indicades per a la documentació. Els fitxers enllaçats han d'existir dins de `projecte/` perquè els enllaços relatius funcionen des de `projecte/README.md`. Si la carpeta `docs/` o `CONTRIBUTING.md` estan a l'arrel del repositori, caldrà adaptar els enllaços a `../docs/...` i `../CONTRIBUTING.md`.
