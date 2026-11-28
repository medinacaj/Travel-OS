# Instrucciones de agentes

## Memoria y continuidad operativa (obligatorio en toda tarea)
El repositorio es la **fuente oficial de continuidad**. El trabajo debe poder retomarse desde un chat nuevo sin depender de conversaciones anteriores. Cada agente (Claude, ChatGPT/Codex u otro) y cada persona que trabaje en el proyecto debe:

1. **Recuperar el contexto antes de empezar:** leer este archivo, [`docs/MEMORIA_OPERATIVA.md`](docs/MEMORIA_OPERATIVA.md) y [`docs/DECISIONES.md`](docs/DECISIONES.md). Luego revisar en GitHub la rama predeterminada real, el SHA actual, los Issues y PR abiertos, las ramas sin fusionar y el último CI. Si la memoria y GitHub no coinciden, gana lo verificable en GitHub y en el código; corregir la memoria y avisar.
2. **Continuar el trabajo existente sin duplicarlo:** si un Issue, PR o rama ya cubre la tarea, retomarlo o construir sobre él en vez de abrir uno paralelo.
3. **Respetar las decisiones confirmadas** de `docs/DECISIONES.md`. Para cambiar una, pedir aprobación al propietario y registrar la nueva decisión indicando cuál reemplaza.
4. **Actualizar la memoria al terminar cada tarea**, en el mismo PR del cambio: sección *Estado actual* y una entrada nueva en la *Bitácora* de `docs/MEMORIA_OPERATIVA.md`.
5. **Registrar pruebas, bloqueos y la siguiente acción concreta:** comando, resultado real y entorno (o `NO EJECUTADAS` y el motivo). No marcar nada como verificado sin evidencia.
6. **Preservar y documentar los cambios pendientes:** no descartar trabajo sin confirmar ni fusionar. Lo que quede abierto (rama, PR, archivos locales, tarea a medias) se sube a una rama y se anota en *Cambios pendientes*.
7. **Mantener el repositorio como fuente oficial:** decisiones, estado y evidencias viven en el repositorio y en sus Issues/PR, no en memorias de chat. Nunca guardar secretos, credenciales ni datos personales en estos archivos.

## Criterios jurídico-tecnológicos transversales
Al diseñar, corregir, auditar o publicar, leer `docs/ASESOR_LEGAL_TECNOLOGICO.md`. Aplicar sus siete capas cuando sean relevantes (legal, técnica, seguridad, datos, evidencia, responsabilidad y negocio), documentar jurisdicción, licencias y datos, y separar hechos de hipótesis. No afirmar cumplimiento legal ni autorizaciones sin evidencia. Estas pautas complementan, sin sustituir, las pruebas técnicas y el criterio profesional habilitado.

## Colaboración Claude + ChatGPT/Codex mediante GitHub
Para cambios, auditorías, Pull Requests y transferencias entre agentes, aplicar `docs/agent-workflow.md`. Recuperar el Issue, diff, SHA y resultados de pruebas antes de pedir contexto adicional. No asumir que la rama predeterminada se llama `main`. Mantener estas reglas específicas del proyecto y las exigencias jurídico-tecnológicas aplicables; el protocolo compartido no las reemplaza.
