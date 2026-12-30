---
kind: agent-attribution
schema_version: "1"
policy_state: project
subject_signature_required: "true"
model_trailer_required: "true"
coauthor_trailer_required: "true"
---

# Agent attribution

## Subject signature

Required: yes, en los cambios hechos con IA.

Meaning: el cambio se hizo con ayuda de un asistente de IA.

Subject grammar: `type(scope): IA intención en infinitivo`.

## Identity semantics

- Forge actor: la cuenta de GitHub que publica el cambio.
- Git author: el socio que pidió el cambio y responde por él.
- Git committer: quien crea el commit; GitHub, si se hace desde su página web.
- Logical agent: el asistente que preparó el cambio, según el registro de abajo.
- Model: el modelo realmente usado, sin adivinarlo.

## Machine-readable trailers

- `Agent-ID: claude-code`
- `Agent-Model:` modelo usado en ese cambio
- `Agent-Signature: IA`
- `Co-authored-by:` nombre del modelo y buzón del registro

## Registry

| Signature | Agent ID | Co-author mailbox | Meaning |
| --- | --- | --- | --- |
| IA | claude-code | noreply@anthropic.com | Claude Code |

Un asistente nuevo se registra aquí, con otra firma, antes de su primer cambio.

## Capability gaps

Si la herramienta no permite fijar el autor o quien crea el commit, se indica en la propuesta de cambio y se conservan la firma y los datos del modelo. Los controles de la plantilla piden firma en todos los commits; los hechos sin IA quedan pendientes de una regla propia.
