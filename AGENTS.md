# Trabajo en Vento Shell

## Al retomar

1. Lee [STATUS](STATUS.md) y abre el issue activo. Contrasta el estado con [Projects](https://github.com/orgs/vento-group-sas/projects/1).
2. Verifica rama, código, entorno y evidencia pertinente. Consulta [arquitectura](ARCHITECTURE.md) si cambia algún contrato.
3. Trabaja en una sola tarea. Shell atiende lo indispensable para Pass. Respeta la [pausa de otros módulos](ROADMAP.md).
4. Para trabajo canónico consulta el protocolo, el orden de implementación, la tarea propietaria y sus controles aplicables en [plan-canonico](docs/plan-canonico/). Conserva las autorizaciones y validaciones técnicas. Consulta el archivo solo para investigar antecedentes.

## Seguimiento

- Pendiente recoge candidatos. Próximo admite cinco tareas definidas. En desarrollo admite una. Validación admite tres. Terminado exige evidencia y criterios satisfechos.
- En cada issue identifica módulo, prioridad P0–P3, tipo y criterios comprobables. Actualiza el cuerpo con resultados y bloqueos. Enlaza pruebas y cambios. Evita diarios de sesión.
- Al cerrar, comprueba el tablero y sustituye lo obsoleto en STATUS. Actualiza la ruta o la arquitectura solo si cambia una decisión. Evita crear planes fechados o duplicar el historial de Git.
- Mantén fuera de alcance refactorizaciones generales, integraciones futuras y cambios remotos sin autorización. Nunca copies credenciales o datos personales a los issues.

## Controles técnicos

- Todo trabajo de Supabase para VENTO se crea, versiona y ejecuta desde este repositorio.
- Antes de preparar un commit, inspeccionar `git status --short` y separar cambios ajenos al alcance activo.
- No usar `git add -A`, `git add .` ni staging global cuando existan cambios concurrentes.
- Para una tarea canónica, añadir únicamente su fragmento propietario y los derivados sincronizados que le correspondan.
- Los cambios transversales de `scripts/docs`, políticas, plantillas, CI o configuración deben quedar en un commit distinto del desarrollo de una tarea canónica.
- No aprobar tareas, cambiar marcadores ni avanzar continuidad sin `APROBADO` explícito del usuario.
- El formato automático, el build, una prueba local o un commit no constituyen aprobación.
- Ejecutar `npm run docs:commit-scope:check -- --staged` antes de confirmar cambios del plan.
