# Diagramas de Arquitectura y Modelo de Datos

## 1. Arquitectura de Main.java

```mermaid
flowchart TB
    subgraph UI["1. INTERFAZ DE USUARIO (UI)"]
        A["Colores, mensajes, tablas y tarjetas"]
    end

    subgraph APP["2. NAVEGACIÓN Y NEGOCIO (APP)"]
        B["Menú principal"]
        C["Módulo Clientes"]
        D["Módulo Productos"]
        E["Módulo Ventas"]
        B --> C
        B --> D
        B --> E
    end

    subgraph DATA["3. DATOS EN MEMORIA (DATA)"]
        F["Vectores de Clientes"]
        G["Vectores de Productos"]
        H["Vectores de Ventas"]
    end

    subgraph IO["4. PERSISTENCIA (IO)"]
        I["Cargar y guardar datos"]
        J[("dades_botiga.txt")]
        I <--> J
    end

    APP --> UI
    APP --> DATA
    DATA --> IO
```

## 2. Casos d'ús

```mermaid
flowchart LR
    U["👤 Usuari / Administrador"]

    subgraph SISTEMA["4. Sistema"]
        CU14(["CU-14 · Guardar dades"])
        CU15(["CU-15 · Eixir del sistema"])
    end

    subgraph VENDES["3. Vendes"]
        CU11(["CU-11 · Consultar mètriques i historial"])
        CU12(["CU-12 · Cercar vendes"])
        CU13(["CU-13 · Registrar venda i emetre tiquet"])
    end

    subgraph PRODUCTES["2. Productes i estoc"]
        CU06(["CU-06 · Consultar catàleg i estoc"])
        CU07(["CU-07 · Cercar article i veure fitxa"])
        CU08(["CU-08 · Donar d'alta un article"])
        CU09(["CU-09 · Modificar un article"])
        CU10(["CU-10 · Reposar estoc o eliminar article"])
    end

    subgraph CLIENTS["1. Clients"]
        CU01(["CU-01 · Consultar directori de clients"])
        CU02(["CU-02 · Cercar client i veure fitxa"])
        CU03(["CU-03 · Donar d'alta un client"])
        CU04(["CU-04 · Modificar un client"])
        CU05(["CU-05 · Donar de baixa un client"])
    end

    U --> CU14 & CU15
    U --> CU11 & CU12 & CU13
    U --> CU06 & CU07 & CU08 & CU09 & CU10
    U --> CU01 & CU02 & CU03 & CU04 & CU05

    classDef pendent stroke-dasharray: 5 5
    class CU11,CU12,CU13,CU14 pendent
```

Els casos d'ús amb la vora discontínua estan pendents d'implementar (Etapes 3 i 4). La descripció dels casos CU-01 a CU-10 es troba en el [manual d'usuari](../user-guide.md).

## 3. Modelo Entidad-Relación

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

## 4. Navegació entre pantalles

```mermaid
stateDiagram-v2
    Inici : Inici
    Inici : inicialitzarDadesBase()
    Inici : carregarDadesFitxer()
    Inici : mostrarCapcaleraPrincipal()

    [*] --> Inici
    Inici --> MenuPrincipal

    MenuPrincipal --> ModulClients : [1]
    MenuPrincipal --> ModulProductes : [2]
    MenuPrincipal --> ModulVendes : [3]
    MenuPrincipal --> GuardarDades : [4]
    MenuPrincipal --> Fi : [5]

    state ModulClients {
        [*] --> LlistaClients
        LlistaClients --> FitxaClient : coincidència exacta
        LlistaClients --> AltaClient : sense coincidència + S
        FitxaClient --> LlistaClients : M, E o INTRO
        AltaClient --> LlistaClients : alta o error
        LlistaClients --> [*] : INTRO
    }

    state ModulProductes {
        [*] --> LlistaProductes
        LlistaProductes --> FitxaProducte : coincidència exacta
        LlistaProductes --> AltaProducte : sense coincidència + S
        FitxaProducte --> LlistaProductes : M, R, E o INTRO
        AltaProducte --> LlistaProductes : alta o error
        LlistaProductes --> [*] : INTRO
    }

    state ModulVendes {
        [*] --> LlistaVendes
        LlistaVendes --> CercaVendes : cercar
        CercaVendes --> LlistaVendes : tornar
        LlistaVendes --> RegistrarVenda : nova venda
        RegistrarVenda --> LlistaVendes : tornar
        LlistaVendes --> [*] : tornar
    }

    ModulClients --> MenuPrincipal
    ModulProductes --> MenuPrincipal
    ModulVendes --> MenuPrincipal
    GuardarDades --> MenuPrincipal
    Fi --> [*]
```

El mòdul de vendes (Etapa 3) i el guardat de dades (Etapa 4) representen la navegació prevista. En la versió actual, les opcions `[3]` i `[4]` només mostren un avís i tornen al menú principal.

## Descripción

- UI: interfaz de terminal y presentación de información.
- APP: navegación y módulos de clientes, productos y ventas.
- DATA: almacenamiento mediante vectores paralelos.
- IO: inicialización y persistencia en archivos.

El módulo de ventas y la persistencia están pendientes de implementación en las etapas posteriores.
