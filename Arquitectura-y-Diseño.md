# Arquitectura y Diseño

### Estilo Arquitectónico

OddsEngine implementa una Arquitectura por Capas (Layered Architecture) con separación explícita de responsabilidades entre el frontend y el backend, comunicados exclusivamente mediante peticiones HTTP REST con respuestas en formato JSON.

###  Justificacion

La arquitectura por capas garantiza que cada capa solo se comunica con la inmediatamente inferior, lo que reduce el acoplamiento y facilita el mantenimiento. En el backend, los routers nunca acceden directamente a la base de datos, esa responsabilidad pertenece exclusivamente a los repositories. Los servicios tampoco conocen de dónde vienen los datos; eso lo resuelve la capa de providers.

---
## Patrones de Diseño Utilizados
Los siguientes patrones GOF fueron identificados e implementados en OddsEngine para resolver problemas concretos de diseño presentes en el Sprint 7. Cada uno fue seleccionado por la naturaleza específica del problema que resuelve, no por convención.

## Implementación de Patrones GOF

### Patrón 1 — Factory Method (Creacional)

* **¿Por qué este patrón?** El sistema necesita funcionar en dos modos distintos: con datos mock durante el desarrollo local y con PostgreSQL en producción. Sin un Factory, MatchService tendría que instanciar directamente el proveedor concreto, acoplándose a él y haciendo imposible el intercambio sin modificar el servicio.

* **¿Qué problema resuelve?** Elimina la dependencia directa entre la capa de servicios y las implementaciones concretas de proveedores. La decisión de qué proveedor usar queda centralizada en la factory, no dispersa por el código.

* **¿Qué ventaja ofrece?** Agregar un nuevo proveedor (por ejemplo, una API externa de datos ATP) solo requiere crear una clase que implemente BaseMatchProvider y registrarla en la factory, sin tocar ningún servicio ni ruta existente. Esto cumple directamente el principio Open/Closed.


Diseño

<img width="725" height="426" alt="image" src="https://github.com/user-attachments/assets/c316bb92-8cd5-4f39-8afe-4320f25b102b" />


Roles del patrón:

* **BaseMatchProvider (Producto abstracto):** Clase abstracta con el método get_matches(status, tournament). Define el contrato que toda fuente de datos debe cumplir.

* **MockMatchProvider (Producto concreto):** Implementa el proveedor con datos en memoria para desarrollo sin necesidad de base de datos.

* **DataBaseMatchProvider (Producto concreto):** Implementa el proveedor con conexión real a PostgreSQL mediante AsyncSession de SQLAlchemy.

* **ProviderFactory (Creador):** Decide qué proveedor instanciar según el modo configurado en settings.data_mode, desacoplando la creación del uso.

* **MatchService (Cliente):** Usa el producto a través de la interfaz abstracta. No sabe, ni le importa, cuál implementación concreta recibe.

---
### Patrón 2 — Strategy (Comportamental)
**Aplicado en:** HU-S7-JP1 — Implementar fórmula de probabilidad combinada

###  Justificacion

* **¿Por qué este patrón?** El algoritmo de cálculo de probabilidad estaba escrito directamente dentro de ProbabilityService, mezclado con el resto de la lógica. Cualquier cambio en la fórmula —por superficie de la cancha, por ranking ATP o por historial H2H— implicaba modificar la clase completa, violando el principio Open/Closed.

* **¿Qué problema resuelve?** Extrae cada algoritmo de cálculo hacia una clase especializada e intercambiable. Agregar una nueva estrategia no requiere tocar el código existente, solo crear una nueva clase que implemente la interfaz.

* **¿Qué ventaja ofrece?** El servicio puede cambiar de algoritmo en tiempo de ejecución mediante set_strategy(). Cada estrategia es completamente independiente y puede probarse de forma aislada sin necesidad de instanciar el servicio completo.

Diseño

<img width="694" height="322" alt="image" src="https://github.com/user-attachments/assets/fd21a03f-fa80-4d3c-8679-e78bd0bbe8fa" />

Roles de patron:

* **IProbabilityStrategy (Interfaz):** Define el único método del contrato: calculate(stats, h2h) -> float. Todos los algoritmos deben implementarlo.

* **RankingStrategy (Estrategia concreta):** Calcula la probabilidad a partir del ranking ATP de cada jugador (r2 / (r1 + r2)).

* **SurfaceStrategy (Estrategia concreta):** Calcula la probabilidad según el win rate histórico de cada jugador en la superficie del partido.

* **H2HStrategy (Estrategia concreta):** Calcula la probabilidad en función del historial de enfrentamientos directos entre los dos jugadores.

* **ProbabilityService (Contexto):** Mantiene una referencia a la estrategia activa y delega el cálculo mediante calculate(), sin importarle cuál algoritmo está usando en ese momento.
---
### Patrón 3 — Builder (Creacional)

**Aplicado en:** HU-S7-JP2 — Crear DTO de resultado de probabilidad

###  Justificacion

* **¿Por qué este patrón?** El objeto de respuesta ProbabilityResponseDTO agrupa múltiples campos que se construyen en fases distintas del proceso de cálculo. Construirlo con un único constructor genera código frágil: es fácil olvidar un campo o asignarlo en el orden incorrecto.

* **¿Qué problema resuelve?** Separa el proceso de construcción del objeto de su representación final. Cada campo se asigna de forma explícita y encadenada, con nombres que documentan la intención en cada paso.

* **¿Qué ventaja ofrece?** El código de construcción queda legible y ordenado. El builder es independiente del servicio que lo usa, cumpliendo el Principio de Responsabilidad Única (SRP). Permite además construir variantes del DTO reutilizando los mismos métodos encadenados.

Diseño

<img width="614" height="225" alt="image" src="https://github.com/user-attachments/assets/1067383a-9c98-4b29-8d50-692ac67152ea" />

Roles del patrón:

* **ProbabilityResponseBuilder (Builder):** Clase que construye el objeto paso a paso. Cada método asigna un campo y retorna self para permitir el encadenamiento fluido de llamadas (fluent interface).

* **ProbabilityResponseDTO (Producto):** El objeto final que se construye. No se instancia directamente por el cliente; se obtiene únicamente llamando a build() al final de la cadena.

---
### Patrón 4 — Facade (Estructural)

**Aplicado en:** HU-S7-DV1 — Crear endpoints de probabilidad combinada

###  Justificacion

* **¿Por qué este patrón?** Para responder una sola petición del frontend, el endpoint tenía que coordinar directamente tres servicios distintos. Esto genera alto acoplamiento entre la capa de rutas y la lógica de negocio: el router sabe demasiado sobre el funcionamiento interno y cualquier cambio en un servicio puede obligar a modificar el endpoint.

* **¿Qué problema resuelve?** El router ahora solo conoce la fachada y le delega toda la responsabilidad de coordinación. Los subsistemas pueden cambiar sin que los endpoints se vean afectados.

* **¿Qué ventaja ofrece?** Reduce el acoplamiento entre capas, simplifica los endpoints y hace que el código del router sea declarativo: pedir el resultado, no coordinar pasos. Es el patrón de mayor impacto arquitectónico del sprint porque protege directamente la separación entre la capa de rutas y la capa de servicios.

Diseño

<img width="788" height="639" alt="image" src="https://github.com/user-attachments/assets/27d95014-1ad1-43a0-a6b7-8a0a3311e6d1" />

Roles del patron:

* **router (Cliente):** Realiza la petición HTTP. Solo conoce la fachada y le solicita el resultado sin saber qué ocurre internamente.

* **ProbabilityService / OddsEngineFacade (Fachada):** Punto de entrada único. Recibe la petición del router, coordina los tres subsistemas y devuelve el resultado ya construido (usando el Builder internamente).

* **StatsService (Subsistema):** Obtiene las estadísticas de un partido por ID. Solo la fachada lo llama directamente.

* **MatchService (Subsistema):** Obtiene los datos del partido. Solo la fachada lo consulta.

* **ProbabilityFactor (Subsistema de datos):** Estructura que representa cada factor de cálculo (nombre, peso, valor). La fachada lo usa para construir el breakdown del resultado final.

---
### Patrón 5 Comportamental — Strategy

###  Justificacion

* **¿Por qué este patrón?** MatchService necesita obtener partidos de fuentes distintas según el entorno: datos en memoria durante desarrollo y datos reales en producción. Sin Strategy, el servicio tendría que contener condicionales internos para decidir qué fuente usar, mezclando lógica de negocio con lógica de configuración.

* **¿Qué problema resuelve?** Extrae la lógica de acceso a datos hacia clases independientes e intercambiables, todas cumpliendo el mismo contrato definido por BaseMatchProvider. El servicio delega la obtención de datos a la estrategia que tenga asignada, sin importarle cuál es.

* **¿Qué ventaja ofrece?** Agregar una nueva fuente de datos solo requiere crear una nueva clase que implemente BaseMatchProvider y conectarla al servicio, sin modificar MatchService ni ninguna capa superior. Cada implementación también puede probarse de forma completamente aislada

Diseño

<img width="695" height="418" alt="image" src="https://github.com/user-attachments/assets/4765aa83-4665-458a-9f05-51f2651ea6dc" />

Roles del patron

* **BaseMatchProvider (Interfaz — Estrategia abstracta):** Define el contrato que toda fuente de datos debe cumplir mediante los métodos. Ninguna capa superior depende de las implementaciones concretas, solo de esta interfaz.

* **MockMatchProvider (Estrategia concreta):** Implementa BaseMatchProvider con datos en memoria . Se usa en modo desarrollo local, sin necesidad de conexión a base de datos. Implementa get_matches() retornando los datos mock generados al inicializar.

* **DataBaseMatchProvider (Estrategia concreta):** Implementa BaseMatchProvider con conexión real a PostgreSQL mediante -session: AsyncSession de SQLAlchemy. Implementa +get_matches() ejecutando queries asíncronas contra la base de datos.

* **MatchService (Contexto):** Mantiene una referencia al proveedor activo (-Provider) y delega las operaciones de obtención de datos mediante get_matches() y get_match_by_id(id). No sabe, ni le importa, cuál implementación concreta está usando en ese momento.

---
### Patrón 6 Comportamental — Template Method

**Aplicado en:** HU-S7-JP1 / HU-S7-DV1 — Cálculo de probabilidad individual y combinada

Justificacion

* **¿Por qué este patrón?** El cálculo de probabilidad individual y el cálculo de probabilidad combinada comparten el mismo esqueleto de pasos. Sin embargo, cada flujo varía en cómo obtiene los datos y cómo clasifica el resultado. Template Method define ese esqueleto en una clase base y permite que cada subclase sobreescriba únicamente los pasos que difieren.

* **¿Qué problema resuelve?** Elimina la duplicación de código entre calculate_individual y calculate_combination, que antes repetían la misma secuencia de pasos en métodos separados dentro del mismo servicio. Centraliza la estructura del algoritmo en un único lugar.

* **¿Qué ventaja ofrece?** Permite agregar nuevos tipos de cálculo (por ejemplo, probabilidad por torneo o por ronda) creando una nueva subclase que sobreescriba solo los pasos necesarios, sin modificar la lógica compartida. El código base permanece intacto ante nuevas variaciones.

Diseño

<img width="1100" height="783" alt="image" src="https://github.com/user-attachments/assets/a3818356-e216-4c72-af03-369c2425c88b" />

---
### Patrón 7 Creacional — Singleton

Justificacion

* **¿Por qué este patrón?** El módulo storage necesita garantizar que toda la aplicación trabaje con una única instancia de almacenamiento en memoria (InMemoryStorage). Esto evita inconsistencias de datos y asegura que todos los servicios compartan el mismo estado.

* **¿Qué problema resuelve?** Evita la creación de múltiples instancias de almacenamiento que podrían generar estados duplicados o desincronizados. Centraliza el acceso al almacenamiento mediante un único punto controlado (get_storage()).

* **¿Qué ventaja ofrece?** Permite que cualquier parte del sistema acceda al mismo almacenamiento compartido sin necesidad de pasar instancias manualmente. Facilita el mantenimiento del estado global y simplifica la gestión de memoria en entornos de desarrollo o pruebas.

Diseño


<img width="820" height="1030" alt="WhatsApp Image 2026-04-21 at 10 19 24 AM" src="https://github.com/user-attachments/assets/dd10e71a-c35e-47db-a330-c1e3a02cadc5" />


Roles del patron

* **InMemoryStorage (Clase Singleton):** Representa la instancia única que almacena los datos en memoria mediante -data: dict. Provee operaciones CRUD como save, get, delete, list y clear. No se instancia directamente desde fuera del módulo.

* **storage (Módulo — Controlador del Singleton):** Implementa la lógica del patrón mediante la variable privada -_storage. Expone +get_storage() que crea la instancia solo si no existe y luego retorna siempre la misma. También permite reiniciar el estado con +reset_storage() y manejar atributos adicionales.

* **Servicios (bet_services) (Cliente):** Acceden al almacenamiento únicamente a través de get_storage(), sin conocer detalles de implementación ni preocuparse por la creación de la instancia. Todos los servicios comparten la misma referencia al almacenamiento.
---

# Conclusiones — Impacto en el diseño del sistema

La adopción de una arquitectura por capas y la implementación de los cuatro patrones GOF en el Sprint 7 tuvieron un impacto directo y positivo en la calidad del sistema.

La Arquitectura por Capas establece un contrato claro entre partes del sistema: los routers no acceden a la base de datos, los servicios no conocen detalles de red, y los componentes de React no contienen lógica de negocio. Esto hace que cada parte pueda evolucionar, probarse y reemplazarse de forma independiente.

El patrón Factory Method complementa directamente esta arquitectura al hacer que el sistema de proveedores sea transparente para las capas superiores. El cambio de mock a base de datos es una decisión de configuración, no de código.

El patrón Strategy separó los algoritmos de cálculo de probabilidad del servicio que los usa. Agregar una nueva fórmula ahora solo requiere crear una nueva clase que implemente la interfaz, sin modificar nada existente.
El patrón Builder mejoró la construcción de ProbabilityResponseDTO, haciendo el código más legible, explícito y resistente a errores por campos olvidados o mal asignados.

El patrón Facade fue el de mayor impacto arquitectónico general, porque desacoupló la capa de rutas de los servicios internos. El router dejó de coordinar subsistemas y ahora simplemente delega en la fachada, haciendo los endpoints más simples y estables ante cambios.

En conjunto, estos patrones demuestran que las herramientas de diseño GOF, aplicadas en el momento correcto y sobre problemas reales, mejoran la mantenibilidad, la escalabilidad y la claridad del código, preparando a OddsEngine para crecer en los siguientes sprints sin acumular deuda técnica innecesaria.




















