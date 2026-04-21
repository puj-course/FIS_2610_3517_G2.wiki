# Diagramas del Sistema
---
 # ****Diagrama de clase****

El diagrama de clases presentado corresponde al diseño estructural del backend de OddsEngine, sistema desarrollado para el análisis probabilístico de partidos de tenis y la gestión de combinadas de apuestas. Su elaboración responde a la necesidad de documentar de manera precisa las relaciones entre los componentes del sistema, facilitando la comprensión de la arquitectura implementada y sirviendo como referencia técnica para el equipo de desarrollo.

El diagrama refleja una arquitectura en capas claramente diferenciada: modelos de dominio (Pydantic), modelos de persistencia (SQLAlchemy), servicios de negocio, proveedores de datos, repositorios y un módulo de excepciones personalizado. Esta separación de responsabilidades garantiza bajo acoplamiento y alta cohesión entre los módulos, principios fundamentales del desarrollo de software de calidad.

Las relaciones representadas —herencia, composición, asociación y dependencia— permiten evidenciar cómo interactúan entidades como Match, Combination y ProbabilityService, así como el flujo de datos desde los proveedores hasta las respuestas expuestas por la API. El diagrama constituye, por tanto, un artefacto de diseño indispensable para la mantenibilidad, escalabilidad y comprensión del sistema en su conjunto.

<img width="1280" height="432" alt="WhatsApp Image 2026-04-20 at 9 05 32 PM" src="https://github.com/user-attachments/assets/66ddc1c1-8c06-4039-8e5b-0b8180b5c03a" />

---
 # ****Diagrama de Despliegue****

El diagrama de despliegue ilustra la infraestructura física de OddsEngine en su entorno de desarrollo local.
El sistema se compone de tres nodos: 
* * el Navegador Web que ejecuta el bundle React
* * el Servidor de desarrollo localhost que corre simultáneamente el frontend en Node.js 18+
* * backend en Python 3.12 
con todos sus artefactos organizados por capas (routes, services, providers, repositories, models, core/database), y el Servidor de Base de Datos que aloja PostgreSQL 16 con las tablas matches, combinations, selections, player_stats y h2h. La comunicación entre el servidor local y la base de datos se realiza mediante SQL asíncrono a través de SQLAlchemy.

<img width="1355" height="757" alt="image" src="https://github.com/user-attachments/assets/64a397c6-b9f2-4e10-9379-cd2feb7491aa" />

---
 # ****Modelado Boundary-Control-Entity****

El modelado BCE describe las responsabilidades de cada elemento del sistema para tres historias de usuario clave. En ****HU-S1-DV2****, las boundaries MatchList, FilterBar y Swagger UI interactúan con el controller MatchController, que delega en MatchService para acceder a las entities Match, Player y Tournament. En HU-S2-JP2, CombPanel y MatchCard se comunican con CombController y CombService, que gestiona las entities Combination, Selection e InMemStorage. 
En HU-S3-JP2, los boundaries PgAdmin y Seed_database interactúan con DataBase y MatchesRepo, que acceden a las entities MatchDB, CombinationDB y SelectionDB en PostgreSQL.

<img width="401" height="836" alt="image" src="https://github.com/user-attachments/assets/a779c45d-0a47-4a3f-bc2b-6fdcccc9f658" />

---
 # ****Modelado de Componentes****

El diagrama de componentes muestra la estructura interna de OddsEngine y cómo se comunican el frontend y el backend.
 El Frontend agrupa los módulos Notification, MatchList, Layout, Context (React state), Combination y apiClient, que se comunica con el backend mediante REST API HTTP. 
El Backend organiza los componentes en tres niveles: los controllers (MatchController, CombController, ErrorHandler) que reciben las peticiones, los servicios (MatchService, CombService) con MockProvider e InMemStorage para el modo desarrollo, y MatchesRepo con Database para el modo producción. Finalmente, Database se conecta a PostgreSQL mediante SQL para persistir los datos.


<img width="1018" height="452" alt="image" src="https://github.com/user-attachments/assets/080d9f33-9cfd-4155-ba68-ebe663bf6b26" />

---

# Base de datos Diagrama

El diagrama de base de datos ilustra la estructura relacional detrás de la base de datos PostgreSQL de OddsEngine. Refleja las cinco tablas que soportan el dominio de análisis de apuestas en tenis y cómo se relacionan entre sí.

La tabla matches almacena toda la información de cada partido: datos de ambos jugadores **(id, nombre, país, ranking)**, información del torneo **(nombre, superficie, categoría, ubicación)**, fecha, estado y marcador. La tabla combinations representa una apuesta combinada creada por el usuario, con sus timestamps de creación y actualización. 

La tabla selections actúa como tabla intermedia entre combinations y matches: cada selección referencia una combinada mediante combination_id (FK) y almacena una copia desnormalizada de los datos del partido para garantizar consistencia histórica aunque el partido cambie de estado. La tabla player_stats almacena las estadísticas de rendimiento de cada jugador: **win rates globales y por superficie (arcilla, dura, hierba), forma reciente, total de partidos y títulos**. 

Finalmente, la tabla head_to_head registra el historial de enfrentamientos directos entre dos jugadores con player1_wins y player2_wins, siendo la fuente de datos principal para la H2HStrategy del cálculo de probabilidad.

<img width="1096" height="704" alt="image" src="https://github.com/user-attachments/assets/19f92773-1d31-4d3a-aefd-17ba55e1c628" />









