# Readme
# proyecto
1. Contexto del problema
Actualmente, algunos restaurantes y pequeños negocios presentan dificultades para organizar los pedidos de sus clientes y controlar las entregas realizadas por los repartidores. La falta de organización puede ocasionar confusiones en los pedidos, demoras y dificultades para conocer su estado.
Por esta razón, se propone desarrollar **proyecto**, una aplicación que permita gestionar de manera organizada los clientes, restaurantes, repartidores y pedidos, facilitando el control de la información y el seguimiento del estado de cada pedido.
2. Análisis de requerimientos
El sistema FoodieGo contará con las siguientes funcionalidades principales:
**Requerimientos funcionales:**
- Registrar y consultar clientes.
- Registrar y consultar restaurantes.
- Registrar y consultar repartidores.
- Registrar nuevos pedidos.
- Asociar cada pedido con un cliente y un restaurante.
- Registrar el valor total de cada pedido.
- Asignar un repartidor a cada pedido.
- Actualizar y consultar el estado de los pedidos.

**Requerimientos no funcionales:**

- La aplicación debe ser fácil de utilizar.
- La información debe almacenarse de manera organizada.
- El sistema debe permitir consultar los datos registrados.
- La información debe mantenerse disponible para su gestión.

## 3. Diagrama de flujo de la aplicación

El siguiente diagrama representa el proceso general que seguirá proyecto desde el inicio del sistema hasta la gestión de los pedidos.

```mermaid
flowchart TD
    A([Inicio]) --> B[Ingresar al sistema]
    B --> C[Menú principal]
    C --> D{Seleccionar opción}

    D --> E[Gestionar clientes]
    D --> F[Gestionar restaurantes]
    D --> G[Gestionar repartidores]
    D --> H[Gestionar pedidos]

    E --> I[Registrar o consultar información]
    F --> I
    G --> I

    H --> J[Registrar pedido]
    J --> K[Seleccionar cliente y restaurante]
    K --> L[Registrar valor total]
    L --> M[Asignar repartidor]
    M --> N[Actualizar estado del pedido]

    I --> C
    N --> O[Consultar pedido]
    O --> C

    C --> P([Salir del sistema])
```

