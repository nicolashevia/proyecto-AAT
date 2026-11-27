# hang-out

[Ver aplicación desplegada](https://proyecto-aat-beta.vercel.app/) · [Repositorio](https://github.com/nicolashevia/proyecto-AAT)

## Descripción

**hang-out** es una aplicación para descubrir planes en Ciudad de México, coordinarlos con amigos y conservar recuerdos de cada salida. La versión actual presenta un mapa, círculos de amigos, agenda de eventos y un flujo para crear planes.

## Flujo principal

1. La persona entra al mapa y consulta planes cercanos.
2. Puede revisar eventos próximos desde la agenda.
3. Crea un evento con nombre, lugar, fecha, hora y visibilidad.
4. El evento se muestra inmediatamente en la agenda del prototipo.
5. Puede consultar sus círculos y los planes asociados.

## Estado actual y alcance

La aplicación está desplegada en Vercel como prototipo web interactivo. Las interacciones de navegación y creación de eventos se ejecutan en el navegador.

Actualmente, los eventos creados no persisten al recargar la página y los círculos, invitaciones y fotos muestran flujos de interfaz sin una base de datos real. Esta delimitación es intencional para identificar con transparencia qué falta antes de llamar al proyecto un producto multiusuario listo para producción.

## Arquitectura actual

- Frontend: HTML, CSS y JavaScript en un único archivo estático.
- Hosting: Vercel.
- Control de versiones: GitHub.
- Datos: información de demostración incluida en el cliente; no hay almacenamiento persistente ni servicios externos de autenticación.

## Escalabilidad y seguridad

Si el proyecto pasara de prototipo a producto, la primera prioridad sería separar los datos del cliente y usar autenticación. Se usaría una base de datos con reglas de acceso por usuario y por círculo; cada foto, evento e invitación tendría un propietario y una lista explícita de personas autorizadas.

Las invitaciones no deben depender de códigos visibles únicamente en la interfaz. En producción, los códigos deberían expirar, poder revocarse, limitar intentos de uso y validarse en el servidor. Las fotos se guardarían en almacenamiento privado con URLs firmadas, de modo que una persona fuera del círculo no pueda acceder a ellas con solo conocer un enlace.

Para escalar, las consultas al mapa y a los eventos necesitarían paginación, índices por ubicación/fecha y límites de carga de archivos. También se medirían solicitudes, almacenamiento y costo por usuario antes de abrir el acceso a más personas.

## Decisiones de diseño vs. sugerencias del IS

### 1. Priorizar un mapa y una agenda en lugar de una landing estática

- **Qué propuso el sistema inteligente:** El IS ayudó a generar un mockup inicial con recomendaciones, tarjetas de lugares, grupos y un mapa. Después propuso una interfaz móvil con mapa, agenda y creación de eventos.
- **Qué decidí:** Revisé la propuesta y acepté la dirección de mapa + agenda, pero la orienté a que el flujo principal fuera “ver planes → crear evento → verlo en agenda”.
- **Por qué:** Una landing con tarjetas comunica la idea, pero no permite demostrar una secuencia de uso. El mapa y la agenda hacen visible el propósito central de hang-out: coordinar planes, no solo descubrir lugares.

### 2. No presentar las fotos y grupos simulados como un sistema privado real

- **Qué propuso el sistema inteligente:** El IS propuso controles para grupos, códigos de invitación y carga de fotos mediante la interfaz del navegador.
- **Qué decidí:** Acepté esos elementos como prototipo visual, pero documenté que aún no son funciones privadas persistentes ni multiusuario.
- **Por qué:** Afirmar que las fotos son privadas sin autenticación, autorización de servidor ni almacenamiento protegido sería incorrecto. Para producción usaría cuentas, reglas por círculo, códigos de invitación con expiración y almacenamiento privado con enlaces firmados.

### 3. Mantener un frontend estático mientras se valida el flujo

- **Qué propuso el sistema inteligente:** El IS sugirió una implementación directa en un archivo HTML para publicar rápido en Vercel.
- **Qué decidí:** Acepté ese enfoque para el prototipo desplegado y lo mantuve separado de una futura capa de datos.
- **Por qué:** Para validar navegación, jerarquía visual y creación de eventos no era necesario introducir infraestructura compleja. Sin embargo, el mismo enfoque no escala: una siguiente versión debe mover eventos, usuarios, fotos e invitaciones a una API y una base de datos con controles de acceso.

## Historial de decisiones

Los commits recientes describen cambios de interfaz y funcionalidades del prototipo. El commit inicial `Add files via upload` tiene un mensaje genérico porque correspondió a la primera carga del proyecto; este README conserva el contexto que no aparece en ese mensaje. Desde esta etapa, los mensajes de commit deben incluir la decisión y su motivo cuando el cambio afecte producto, seguridad o escalabilidad.

## Autoevaluación

El LO en el que más crecí fue el relacionado con diseño, prototipado e iteración de un producto digital.  
Mi evidencia inicial es el primer mockup desplegado, que comunicaba la idea de recomendar planes.  
Después convertí esa pantalla en un flujo más completo con mapa, grupos y agenda.  
El cambio del commit `Actualizar mockup a hang-out con mapa y agenda` muestra esa transición verificable.  
Más adelante, agregué la vista de Ciudad de México para que las recomendaciones tuvieran contexto espacial.  
También incorporé un flujo de creación de eventos con fecha, hora, lugar y visibilidad.  
Esto me obligó a pensar en una secuencia de uso, no solo en cómo se ve la pantalla inicial.  
Al revisar el proyecto, identifiqué que los eventos creados viven solo en memoria del navegador.  
Ese límite me ayudó a distinguir entre una interacción demostrable y una función real de producto.  
También reconocí que fotos privadas y códigos de invitación requieren autenticación y reglas de acceso.  
La sección de decisiones documenta por qué no afirmo que esas partes ya sean seguras.  
Mi siguiente iteración sería añadir persistencia y autorización por círculo antes de ampliar el alcance.

## Próximos pasos

- Añadir autenticación de usuarios.
- Persistir eventos, grupos e invitaciones en una base de datos.
- Proteger fotos de cada círculo con almacenamiento privado.
- Validar códigos de invitación en servidor y añadir expiración/revocación.
- Medir uso, costos y límites de almacenamiento antes de escalar.
