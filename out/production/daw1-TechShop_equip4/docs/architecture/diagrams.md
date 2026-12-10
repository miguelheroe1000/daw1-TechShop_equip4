# Diagrames de Arquitectura i Model de Dades

## 1. Arquitectura de Main.java

```mermaid
flowchart TB
    subgraph UI["1. INTERFICIE DE USUARI (UI)"]
        A["Colors, mmissatges, tables i tarjetes"]
    end

    subgraph APP["2. NAVEGACIÓ I NEGOCI (APP)"]
        B["Menú principal"]
        C["Módulo Clients"]
        D["Módulo Productes"]
        E["Módulo Vendes"]
        B --> C
        B --> D
        B --> E
    end

    subgraph DATA["3. DADES EN MEMORIA (DATA)"]
        F["Vectors de Clients"]
        G["Vectors de Productes"]
        H["Vectors de Vendes"]
    end

    subgraph IO["4. PERSISTENCIA (IO)"]
        I["Carregar i guardar dades"]
        J[("dades_botiga.txt")]
        I <--> J
    end

    APP --> UI
    APP --> DATA
    DATA --> IO
```

## 2. Model Entitat-Relació

```mermaid
erDiagram
    CLIENT {
        int clientIds PK
        String clientNoms
        String clientEmails
        String clientTelefons
        boolean clientActius
    }
    PRODUCTE {
        int producteIds PK
        String producteNoms
        String producteCategories
        double productePreus
        int producteEstoc
    }
    VENDA {
        int vendaIds PK
        int vendaClientIds FK
        int vendaProducteIds FK
        int vendaQuantitats
        double vendaTotals
        String vendaDates
    }
```

## 3. Descripció

- UI: interficie de terminal i presentació de informació.
- APP: navegació i móduls de clients, productes i vendes.
- DATA: alacenatge mitjansant vectors.
- IO: initzialitzacio i persistencia en archius.


