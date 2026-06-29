# THEMIS

> *La IA propone; el núcleo determinista dispone.*

**THEMIS** es una plataforma de **IA agéntica end-to-end** que automatiza la
**resolución de disputas de tarjeta** y la **detección proactiva de fraude** en un
entorno bancario simulado. No es una demo: está diseñada como un mini-sistema
**listo para producción** en una multinacional, con las decisiones de arquitectura
que eso implica.

El nombre es deliberado. **Themis**, titánide griega del orden y la justicia,
sostiene la balanza que pesa la evidencia antes de dictar sentencia, y reserva el
juicio final a una autoridad cuando el caso es delicado. El sistema hace
exactamente eso: pondera evidencia y normativa, y deja la última palabra a una
persona cuando hay dinero o riesgo de por medio.

## La idea central

El diferenciador no es "meter ia y agentes y que hagan magia", sino **saber dónde la IA aporta
valor real y dónde la respuesta correcta es una automatización determinista**, ya que realmente
el valor verdadero es tener solo ia donde de verdad es necesario:

- La **IA** clasifica texto libre, investiga, encaja casos en normativa (RAG) y redacta.
- La **automatización determinista** valida, deduplica, ejecuta con idempotencia y audita.
- **El dinero nunca lo mueve o toca un LLM:** toda acción financiera pasa por un *gate*
  determinista, idempotente, auditado y, por encima de un umbral, aprobado por una
  persona (*human-in-the-loop*).
- Si se apaga el plano de IA, el sistema se **degrada a reglas + cola humana y sigue
  operando**, pero sigue siendo funcional.

## Objetivos para reforzar aprendizaje

- **Plano de agentes híbrido:** agentes propios (LangChain v1 + protocolo A2A) +
  agentes gestionados (Azure AI Foundry), con el criterio de cuándo usar cada uno.

- **Arquitecturas de IA modernas:** MCP (tool calling), RAG y memoria sobre pgvector,
  orquestación multi-agente con *fork/join* y *scatter-gather* concurrentes.

- **LLMOps:** LiteLLM como gateway (coste, routing, *virtual keys*), guardrails y *evals*.

- **Ingeniería de producción:** Kafka, idempotencia *end-to-end*, *transactional outbox*,
  saga + compensación, PostgreSQL + pgvector como único motor de datos.

- **Observabilidad open source:** OpenTelemetry + OpenLit → Grafana / Tempo / Prometheus.

- **Plataforma e IaC:** Kubernetes + HPA, Terraform (Azure +
  clúster + workloads) y CI/CD con GitHub Actions + Jenkins.
  Ansible para backup/restore de Postgres, rotación de secretos, runbooks de incidencias,
  Bootstrap de nodos/VMs (escenario on-prem/híbrido, RT-02), e instalacion de **Jenkins**.
