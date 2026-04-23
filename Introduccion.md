El **Club de Rol Sansano (CdRS)** es una iniciativa de la **UTFSM** la cual a lo largo del año, realiza distintas actividades y eventos. Para esta ocasión nos enfocaremos en los **Prestamos de Juegos de Mesa**, esta actividad se realiza continuamente en el semestre y presenta otra modalidad especial para el evento **Nerdonomicon** y las **Juntas Masivas**.

> [!NOTE]
> La **Nerdonomicon** y las **Juntas Masivas** son eventos en donde se reúne una gran cantidad de gente a jugar y por ende a pedir **Juegos de Mesa**, en estos eventos la iniciativa ubica puestos de atención donde proporcionan los **Prestamos de Juegos de Mesa**.

## Flujo Humano
A continuación se presentan diagramas que representan el proceso de **Prestamos de Juegos de Mesa** de forma simple sin conceptos de software.

### Préstamo del Juego de Mesa (General)
<img alt="image" src="https://github.com/user-attachments/assets/520e2e00-34e9-40e4-8244-1fdab7ed1847" />

### Préstamo del Juego de Mesa (Especial)
<img alt="image" src="https://github.com/user-attachments/assets/212216b3-17fa-461b-a5fd-b906fc5a1ebf" />

### Devolución del Juego de Mesa
<img alt="image" src="https://github.com/user-attachments/assets/328f1c54-248b-4f55-bde6-40f68078172a" />

> [!IMPORTANT]
> Los **Prestamos de Juegos de Mesa** también incluyen al proceso inverso de **Ingresar a Disponibilidad Juegos de Mesa Externos**, el cual consiste en prestar Juegos de Mesa que son a su vez prestados a la iniciativa. Los **Juegos de Mesa Externos** siguen los mismos flujos que los demás pero estos se necesitan devolver a sus dueños originales, por lo que es necesario diferenciarlos de los que son propiedad de la iniciativa.

## Problema
Actualmente la iniciativa **Club de Rol Sansano** (la cual abreviaremos **CdRS**) digitaliza estos procesos utilizando un conjunto de servicios y aplicaciones que les permitió automatizar los flujos pero que a la fecha no funcionan de la manera que deberían. Algunos de los problemas presentados con este *ecosistema* son: Lentitud al utilizar aplicaciones, Interfaces complejas/difíciles de utilizar y acciones no realizadas, duplicadas o erróneas. El *ecosistema* actualmente utilizado cuenta con:
- [Notion Sites](https://www.notion.com/product/sites): Utilizado como pagina web para mostrar su catalogo de juegos (posee un link a formulario para realizar la solicitud).
- [Google Forms](https://docs.google.com/forms/u/0/): Registra las solicitudes de préstamo incluyendo los datos del solicitante.
- [Excel](https://excel.cloud.microsoft/es-es/): En lugar de una base de datos. 😱
- [AppSheet](https://about.appsheet.com/home/): Aplicación que administra hojas del excel. (framework no-code 😑)

Los problemas principalmente están asociados de la siguiente manera:
- **Lentitud**: Utilizar *Excel* en lugar de una base de datos
- **Interfaces difíciles de utilizar**: Usar *AppSheet* para administrar filas de excel en vez de manejar entidades y relaciones.
- **Errores en acciones**: Efecto provocado por la lentitud de realizar "querys" al excel junto con código generado por el framework no-code que tendera a tener errores en el código.

Junto a esto se le agrega que utilizar un *ecosistema* dividido con diferentes "looks" también empeora la experiencia del usuario y no permite reflejar la imagen de **CdRS** en sus sistemas.

## Objetivo
El propósito de este proyecto es desarrollar una **plataforma centralizada** que reemplace el actual ecosistema dividido de herramientas. El sistema busca unificar la gestión del inventario y el flujo de prestamos en una solución única, eficiente y escalable.

Para consultar información de la solución propuesta junto a sus detalles técnicos, consultar [RFC](https://github.com/lyoss-usm/Plataforma-CdRS/blob/dev/RFC.md).

