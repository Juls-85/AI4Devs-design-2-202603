# BACKLOG DE USER STORIES (MVP)

## 1. Ranking Inteligente de Candidatos ##
**Historia:** Como **Reclutador**, quiero que el sistema **califique y ordene automáticamente** a los candidatos basándose en el fit técnico y cultural, para **priorizar mi tiempo** en los perfiles con mayor potencial.

**Criterios de Aceptación (BDD):**

**Dado que** he subido una descripción de puesto (JD) y recibido múltiples aplicaciones, **cuando** acceda a la lista de candidatos, **entonces** debo ver un "AI Score" (0-100) en cada perfil.

**Dado que** los candidatos están puntuados, **cuando** seleccione la opción "Ordenar por relevancia", **entonces** los perfiles con mayor puntuación deben aparecer en la parte superior.

**Dado que** la IA ha asignado una puntuación, **cuando** haga clic en el score, **entonces** el sistema debe mostrar un resumen breve de las entidades/habilidades clave que justifican esa nota.

**Complejidad:** L (Requiere integración con el AI Matching Service y Vector DB).

**Evaluación INVEST:**

**I:** Independiente de la interfaz de colaboración.

**N:** Los detalles del algoritmo de peso son negociables.

**V:** Es el núcleo del valor de LTI.

**E:** Estimable por el equipo de Data Science/Backend.

**S:** Enfocado solo en el ranking inicial.

**T:** Testeable mediante comparación de resultados manuales vs. IA.

## 2. El "War Room" de Feedback Colaborativo ##
**Historia:** Como **Hiring Manager**, quiero **dejar comentarios y puntuaciones rápidas** en el perfil de un candidato en tiempo real, para que el reclutador pueda **agilizar el avance a la fase de oferta.**

**Criterios de Aceptación (BDD):**

**Dado que** estoy visualizando un perfil en el Hub Colaborativo, **cuando** escriba un comentario y presione "Enviar", **entonces** el reclutador asignado debe recibir una notificación instantánea (Websocket).

**Dado que** el equipo está revisando perfiles, **cuando** yo asigne una puntuación de "pulgar arriba/abajo", **entonces** el sistema debe actualizar el contador de votos global de la ficha de forma inmediata.

**Dado que** el reclutador ve mi feedback positivo, **cuando** él mueva al candidato a "Oferta", **entonces** el estado debe actualizarse en mi pantalla sin necesidad de refrescar la página.

**Complejidad:** M (Uso de Websockets y lógica de notificaciones).

**Evaluación INVEST:** Cumple todos los puntos. Es **Valioso** porque elimina los silos de información entre RRHH y Negocio.

## 3. Autoprogramación de Entrevistas (Smart Scheduling) ##
**Historia:** Como **Candidato**, quiero **elegir mi propio horario de entrevista** desde un enlace de disponibilidad, para **evitar el intercambio infinito de correos** con el reclutador.

**Criterios de Aceptación (BDD):**

**Dado que** he pasado el cribado inicial, **cuando** reciba el link de programación, **entonces** solo debo ver los huecos que coincidan con la disponibilidad real del equipo (Google/Outlook).

**Dado que** he seleccionado un horario, **cuando** confirme la cita, **entonces** el sistema debe crear automáticamente la reunión en Zoom/Meet y enviar las invitaciones a ambas partes.

**Dado que** la cita está creada, **cuando** el reclutador cancele en su calendario personal, **entonces** el sistema debe notificarme y pedirme que elija un nuevo hueco.

**Complejidad:** M (Integración con APIs de terceros como Google Calendar/Outlook).

**Evaluación INVEST: Pequeña (S)** si se limita a un solo proveedor de calendario inicialmente.

## 4. Co-Pilot de Comunicación Hiper-Personalizada ##
**Historia:** Como **Reclutador**, quiero que la **IA redacte borradores de contacto** basados en el CV del candidato y el tono de mi marca, para **mejorar la tasa de respuesta** de los perfiles "A-Player".

**Criterios de Aceptación (BDD):**

**Dado que** he seleccionado a un candidato top, **cuando** pulse el botón "Redactar con Co-Pilot", **entonces** el sistema debe generar un mensaje que mencione al menos un logro específico del CV del candidato.

**Dado que** tengo diferentes estilos de marca, **cuando** cambie el selector de tono a "Formal" o "Startup", **entonces** el texto generado debe adaptarse inmediatamente.

**Dado que** el borrador está generado, **cuando** yo realice cambios manuales, **entonces** el sistema debe permitirme enviarlo directamente a través de la plataforma.

**Complejidad:** S (Uso de prompts sobre modelos de lenguaje existentes/LLMs).

**Evaluación INVEST:** Muy **Negociable** en cuanto a la profundidad de la personalización.

## 5. Flujos Automatizados de Pipeline (Triggers) ##
**Historia:** Como **Reclutador**, quiero **configurar reglas de movimiento automático**, para que los candidatos que no cumplan requisitos críticos sean **descartados o movidos de fase sin intervención manual.**

**Criterios de Aceptación (BDD):**

**Dado que** configuro una regla de "AI Score < 40", **cuando** un candidato sea analizado por el sistema, **entonces** debe ser movido automáticamente a la fase de "Rechazado".

**Dado que** un candidato es movido a "Rechazado" por una regla automática, **cuando** esto ocurra, **entonces** se debe programar un correo de feedback (delayed) para no enviar la negativa al instante.

**Dado que** un candidato alcanza un score superior a 90, **cuando** entre al sistema, **entonces** debe ser marcado con un tag de "Top Talent" y notificado al Hiring Manager por Slack/Email.

**Complejidad:** M (Motor de reglas y acciones asíncronas).

**Evaluación INVEST: Independiente** y **Testeable.**


# PRIORIZACIÓN DEL MVP Y JUSTIFICACIÓN

He ordenado las historias siguiendo el framework MoSCoW (Must have, Should have, Could have, Won't have this time) y el impacto en el Time-to-Hire:

## Prioridad 1: Ranking Inteligente (Historia 1). ##

**Justificación:** Es nuestra Propuesta Única de Valor. Sin esto, somos un ATS más. Es lo que resuelve el "Problema 1" (procesos lentos) del Lean Canvas.

## Prioridad 2: El "War Room" Colaborativo (Historia 2). ##

**Justificación:** Ataca el "Problema 2" (falta de comunicación Recruiter-Manager). Es un diferenciador de UX que genera retención de usuarios.

## Prioridad 3: Autoprogramación de Entrevistas (Historia 3). ##

**Justificación:** Es una victoria rápida (Quick Win) que mejora drásticamente el Candidate Experience Score (Métrica Clave).

## Prioridad 4: Flujos Automatizados (Historia 5). ##

**Justificación:** Escalabilidad. Permite que el sistema realmente "piense por ti", pero requiere que el ranking (Historia 1) sea sólido primero.

## Prioridad 5: Co-Pilot de Comunicación (Historia 4). ##

**Justificación:** Es un "delighter". Muy útil, pero los usuarios pueden vivir sin él en la primera versión si el ranking y la programación ya funcionan.


# DESGLOSE TÉCNICO: USER STORY 1

## Ticket LTI-101: Implementación del Job Parser y Generación de Embeddings ##
**Tipo:** Backend / AI Service

**Contexto:** Necesitamos transformar las descripciones de puesto en vectores numéricos para que el motor de IA pueda compararlos.

**Tareas:**

- Implementar el componente **Job Parser** para extraer entidades (habilidades, años de experiencia, tecnologías) de la tabla Job_Opening.

- Integrar con el LLM (por ejemplo, GPT-4 o BERT) para generar embeddings vectoriales de la descripción del puesto.

- Almacenar el vector resultante en la **Vector Database** (Pinecone/Milvus) asociado al job_id.

**Criterio de Aceptación:** Al crear o actualizar una vacante, el sistema debe generar y almacenar un vector en menos de **2 segundos.**

## Ticket LTI-102: Worker de Extracción de CVs e Indexación Semántica ##
**Tipo:** Backend (Worker asíncrono)

**Contexto:** Los CVs llegan en diversos formatos (PDF, Docx) y deben ser procesables por el motor de matching.

**Tareas:**

- Configurar el **Resume Extractor** para procesar archivos desde el almacenamiento de objetos (AWS S3).

- Implementar un **Worker asíncrono** (RabbitMQ/Kafka) que se dispare cuando un Candidate sube una Application.

- Extraer texto, limpiar ruido y generar el embedding del perfil del candidato para guardarlo en la Vector Database.

**Criterio de Aceptación:** Cada CV procesado debe tener una representación vectorial en la base de datos de vectores vinculada al *candidate_id*.

## Ticket LTI-103: Desarrollo del Algoritmo del Matching Engine ##
**Tipo:** AI / Data Science

**Contexto:** Este es el núcleo del valor añadido de LTI: calcular la distancia semántica entre el candidato y el puesto.

**Tareas:**

- Desarrollar la lógica del **Matching Engine** para realizar búsquedas de similitud (p. ej., utilizando Distancia Coseno) entre el vector del puesto y los vectores de los candidatos.

- Normalizar el resultado a una escala de *0 a 100* para el atributo ai_score.

- Implementar el *Audit Logger* para registrar qué habilidades causaron una puntuación alta o baja (explicabilidad de la IA).

**Criterio de Aceptación:** El algoritmo debe ser capaz de procesar una comparación masiva (1 vs 500) y devolver resultados ordenados en milisegundos.

## Ticket LTI-104: Exposición del AI Score mediante API REST ##
**Tipo:** Backend (API)

**Contexto:** El Frontend necesita consumir estos datos para mostrárselos al reclutador.

**Tareas:**

- Actualizar el endpoint *GET /applications* para incluir el campo *ai_score* en la respuesta JSON.

- Implementar parámetros de filtrado y ordenación (query params): *?sort_by=ai_score&order=desc*.

- Asegurar que los permisos de acceso (RBAC) permitan solo a los roles *ADMIN* y *RECRUITER* ver este puntaje.

**Criterio de Aceptación:** La API debe devolver el listado de aplicaciones ordenado por score con una latencia inferior a **300ms**.

## Ticket LTI-105: UI de Listado de Candidatos y Ranking ##
**Tipo:** Frontend (React/Next.js)

**Contexto:** El reclutador debe visualizar el ranking de forma clara e intuitiva.

**Tareas:**

- Actualizar la tabla de candidatos para añadir la columna "AI Match" con un indicador visual (p. ej., colores: verde >80, amarillo 50-80, rojo <50).

- Añadir funcionalidad de *Sorting* en la cabecera de la columna de score.

- Implementar un Tooltip o Modal rápido que, al hacer clic en el score, muestre el feedback del Audit Logger sobre por qué tiene esa puntuación.

**Criterio de Aceptación:** El reclutador puede reordenar una lista de 500 candidatos por su afinidad con un solo clic.

# ESTIMACIÓN DE LA USER STORI 1 (FIBONACCI)

| Ticket ID | Título del Ticket | Estimación (SP) | Descripción Técnica |
| :--- | :--- | :---: | :--- |
| **LTI-101** | Job Parser & Embeddings | **5** | Implementar la extracción de entidades de la vacante y generar representaciones vectoriales para el Matching Engine. |
| **LTI-102** | Resume Extractor Worker | **5** | Desarrollar el worker asíncrono que procesa CVs (PDF/Docx) y los indexa en la base de datos de vectores. |
| **LTI-103** | Matching Engine Core | **8** | Implementar el algoritmo de cálculo de distancia semántica y el Audit Logger para la explicabilidad del score. |
| **LTI-104** | API Exposure & Auth | **3** | Exponer el `ai_score` mediante el API Gateway e implementar filtros de ordenación por relevancia. |
| **LTI-105** | UI de Ranking y Listado | **3** | Actualizar el Frontend en React para mostrar el ranking visual y tooltips con el feedback de la IA. |

# Resumen del sprint
**Total Sprint Points: 24 SP**

**Velocidad estimada:** Para un equipo de 3 desarrolladores senior en un sprint de 2 semanas, 24 puntos es una carga **óptima**. Deja margen para imprevistos técnicos o sesiones de refinamiento.