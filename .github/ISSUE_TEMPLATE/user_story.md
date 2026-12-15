---
name: Historia de Usuario
about: Plantilla estandarizada para definir requisitos funcionales (User Stories)
title: "[US-XX] Título breve de la historia"
labels: ["user-story"]
assignees: ""
---

## Descripción
**Como** [rol del usuario, ej. comprador, organizador, administrador],
**quiero** [acción o funcionalidad deseada],
**para** [beneficio o valor de negocio obtenido].

## Criterios de Aceptación
- **Escenario 1 (Caso exitoso):** Dado [contexto inicial], cuando [acción ejecutada], entonces [resultado esperado].
- **Escenario 2 (Caso de error / límite):** Dado [contexto inicial], cuando [condición inválida], entonces [respuesta controlada del sistema].

## Tareas Técnicas (Checklist)
- [ ] Diseñar el contrato de la API REST (endpoints y DTOs).
- [ ] Implementar la lógica de negocio en el microservicio correspondiente.
- [ ] Configurar la persistencia / caché (PostgreSQL / Redis) si aplica.
- [ ] Escribir pruebas unitarias y de integración con Maven.
- [ ] Actualizar la documentación técnica en `README.md`.