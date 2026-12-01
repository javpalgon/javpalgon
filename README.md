<!--
Identidad: Dark Editorial
Carbón #17191C · Negro #101114 · Blanco #F2F0EA · Terracota #D66B43 · Gris #9AA0A8
Gráficos en assets/brand/. El texto de perfil, proyectos y «Ahora» se edita aquí.
-->

<img src="assets/brand/hero.svg" width="100%" alt="Javier Pallarés, desarrollador de software junior. IA generativa y agentes aplicados a procesos de negocio. Sevilla, AGQ Labs, máster en IA en la UAX.">

[LinkedIn](https://www.linkedin.com/in/javier-pallares-gonzalez-543b77398/)

<img src="assets/brand/section-01.svg" width="100%" alt="01 Perfil">

En AGQ Labs, en Sevilla, desarrollo software. Entré en febrero de 2026 en prácticas y desde julio estoy en plantilla.

El trabajo es Python, automatización con n8n y Power Automate, e integración de agentes de IA en procesos que la empresa ya usa. Antes de automatizar un flujo lo recorro: qué entra, qué se hace a mano y dónde se pierde el tiempo.

Este curso estoy en el Máster Universitario en Inteligencia Artificial de la Universidad Alfonso X el Sabio. El grado en Ingeniería del Software lo hice en la Universidad de Sevilla. Inglés, C1.

<img src="assets/brand/section-02.svg" width="100%" alt="02 Áreas">

<img src="assets/brand/focus.svg" width="100%" alt="Áreas: software engineering, applied AI, agentic systems y process automation.">

<img src="assets/brand/section-03.svg" width="100%" alt="03 Stack">

<img src="assets/brand/stack.svg" width="100%" alt="Stack: Python, FastAPI, Django, LangChain, GraphRAG, Groq, Ollama, n8n, Power Automate, PostgreSQL, Neo4j, Redis, Docker y Git.">

<img src="assets/brand/section-04.svg" width="100%" alt="04 Proyectos">

<img src="assets/brand/project-noctua.svg" width="100%" alt="01 Noctua. TFG, plataforma B2B.">

**Problema.** Una empresa necesita un asistente que conozca su negocio sin entrenarlo a mano y sin montar un proyecto de conocimiento aparte.

**Enfoque.** Noctua rastrea la web del cliente, construye un grafo de entidades y relaciones, y responde consultando ese grafo. Cada cliente tiene el suyo.

**Decisiones.** El contexto vive en Neo4j y se consulta en Cypher, no en un índice vectorial, para poder seguir de dónde sale una respuesta. Las consultas filtran por `client_id`. El asistente no usa conocimiento externo al dominio rastreado. La sesión del widget se guarda en Redis. Si la web cambia, el grafo se vuelve a construir y sustituye al anterior.

**Stack.** Python, FastAPI, LangChain, crawl4ai, Ollama, Groq, Neo4j, PostgreSQL, Redis. Portal en HTML, CSS y React. Widget en JavaScript.

[Repositorio](https://github.com/javpalgon/Noctua)

<img src="assets/brand/project-streetask.svg" width="100%" alt="02 StreetAsk. Equipo ISPP.">

**Problema.** Quien está en un evento en vivo necesita información relevante de ese momento, no una página estática del cartel.

**Enfoque.** Aplicación móvil con API propia: la app consulta el evento y el backend concentra autenticación y datos.

**Decisiones.** El equipo separó la app (React Native y Expo) de la API (Spring Boot 3, Java 21), con JWT y MySQL. Hay despliegue con Docker. Mi papel fue de gestión: Scrum Master de un equipo de unos 20 desarrolladores y coordinación de un subgrupo de 6 personas.

**Stack.** React Native, Expo, Spring Boot, Java, JWT, MySQL, Docker.

[Repositorio](https://github.com/StreetAsk-ISPP/ISPP-G10)

<img src="assets/brand/project-simblia.svg" width="100%" alt="03 Viajes Simblia. Web pública.">

**Problema.** La agencia necesitaba una web para enseñar viajes, ofertas y sus dos oficinas, sin convertir la visita en una compra anónima.

**Enfoque.** Sitio informativo. Se elige el viaje o se cuenta lo que se busca, y la reserva sigue por teléfono, WhatsApp o en la oficina de Cabra o Aguilar de la Frontera.

**Decisiones.** No hay pago ni reserva en la web. El código está en un repositorio privado.

**Stack.** Django.

[simbliaviajes.com](https://simbliaviajes.com/)

<img src="assets/brand/project-lunar.svg" width="100%" alt="04 LunarLander. DQN, coautoría.">

**Problema.** Entrenar un agente que aterrice el módulo de `LunarLander-v3` gastando poco combustible y sin estrellarse.

**Enfoque.** Deep Q-Network: una red neuronal valora acciones, un replay buffer reutiliza la experiencia y una política ε-greedy explora antes de explotar.

**Decisiones.** El trabajo escrito con Darío Zafra Ruiz documenta tres ajustes que cambiaron el aprendizaje: cómo se guardaba el estado en el replay buffer, la función de recompensa y los hiperparámetros (tasa de aprendizaje, descuento y exploración).

**Stack.** Python, PyTorch, Gymnasium, NumPy.

[Repositorio](https://github.com/darzafrui/ModuloLunarIA)

<img src="assets/brand/project-cripto.svg" width="100%" alt="05 Criptografía unimodular. Trabajo de grupo.">

**Problema.** La criptografía basada en Fibonacci firma poco el espacio de claves. Había que ampliarlo sin perder la corrección de errores.

**Enfoque.** Demos del paso a matrices unimodulares arbitrarias, con determinante ±1, y de cómo el receptor localiza un error sin pedir reenvío.

**Decisiones.** La matriz generadora tiene que ser unimodular: si no, el determinante crece y se pierde precisión. La detección usa el determinante como checksum; la localización, la razón unimodular y, en errores de fila, el ratio de columna. Trabajo de grupo de la asignatura de Criptografía.

**Stack.** Python, NumPy.

[Repositorio](https://github.com/javpalgon/Demostracion-de-la-Criptografia-Unimodular)

<img src="assets/brand/section-05.svg" width="100%" alt="05 Ahora">

- Máster Universitario en Inteligencia Artificial, UAX. Curso 2026/2027.
- AGQ Labs. Desarrollo, automatización de procesos e integración de agentes en flujos de negocio.

<img src="assets/brand/footer.svg" width="100%" alt="Javier Pallarés. Desarrollador de software junior. Sevilla.">

[LinkedIn](https://www.linkedin.com/in/javier-pallares-gonzalez-543b77398/)
