# ficha-b3e — instrucciones para agentes

**Repositorio de publicación, público.** Contiene la copia generada del formulario y de la pizarra que se sirve en GitHub Pages (https://dmartsar.github.io/ficha-b3e/). **No se edita a mano**: los cambios se hacen en `dmartsar/pizarra-b3e` y se publican con sus scripts (`tools/build-ficha.mjs`, `tools/prepare-ficha-site.mjs`, `tools/ocultar-codigo.mjs`), tal como explica su AGENTS.md.

- Aquí no se abren PR de código (ver `CONTRIBUTING.md`); las propuestas van como issues de mejora.
- Este repositorio **nunca** lleva planes, fichas, mapas de terceros, nombres, datos de salud ni ningún dato personal.

## Reglas comunes de agentes (v2 · iguales en todos los proyectos de David; original en `dmartsar/capital-os` → `docs/REGLAS-COMUNES.md`)

1. **Identificación.** Todo informe, PR o comentario empieza con: `[Agente: <producto y modelo> | App: <dónde te ejecutas> | Rama: <rama> | Hora: <hora de Madrid>]`.
2. **Informe válido.** Solo vale con la salida literal (comando y últimas líneas) de las pruebas del proyecto. Si no hay pruebas automáticas, dilo y describe la comprobación manual hecha. Si algo se corta o falla: **ROJO** o **NO VERIFICADO**, nunca «completado».
3. **Ramas y PR.** Trabaja en `agente/<agente>-<tarea>`. Nunca push directo a `main` ni push forzado. Entrega un PR con la plantilla. Nadie fusiona ni aprueba su propio PR.
4. **Flujo por GitHub.** Las tareas llegan como issues con la etiqueta `agente:<cursor|codex|abacus>`. El PR lleva `revision:pendiente`; la revisión deja `aprobado` o `cambios-pedidos`. Responde en la issue o el PR, no en el chat con David.
5. **Secretos.** Nunca leas, muestres ni subas `.env`, claves, tokens o contraseñas. Si un comando puede imprimir un secreto, no lo ejecutes.
6. **Datos personales.** Nunca en el repositorio (y menos si es público): nombres de terceros, teléfonos, correos, DNI, datos de salud, importes o cifras financieras de David. Los datos de prueba son inventados.
7. **Red expuesta.** Ningún túnel público (localtunnel, ngrok, cloudflared…), servidor de ficheros ni cambio de `tailscale serve`/`funnel` sin autorización expresa de David **en ese mismo prompt**.
8. **Acciones destructivas.** No borres, restaures ni sobrescribas datos de David sin su confirmación. Usa solo la herramienta o el endpoint propio de cada dato; ante la duda, para y pregunta.
9. **Temporales.** Borra al terminar los scripts y ficheros temporales. Nunca dejes copias de datos ni bases sin cifrar en disco.
10. **Versión e historial.** Los agentes no tocan la versión ni el registro de cambios salvo que la tarea lo pida; los sube quien integra.
11. **Rigor.** Distingue hechos verificados, hipótesis y limitaciones. No inventes valores por defecto que sustituyan datos reales.
12. **Mistral Vibe** solo hace análisis y documentación en su rama: no integra, no toca seguridad ni datos.
13. **Plan y tiempo primero.** Todo encargo (issue o prompt) empieza con un bloque «Plan y tiempo estimado»: pasos numerados y duración estimada (horquilla, p. ej. 20–40 min), para que David decida si espera. Al coger la tarea, el agente comenta en la issue su propio plan y estimación antes de empezar; si va a pasarse de la horquilla, avisa en la issue con el motivo y la nueva estimación. Es una estimación, no un compromiso: dilo así.
