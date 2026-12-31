# Notas del curso: Context engineering

## Resultados

| Entrega | Nota |
|---|---|
| 1. Arquitectura del Context Pack Base | 99 |
| 2. Consolidación del Context Pack Profesional | 95 |
| 3. Context Pack final consolidado | 89 |

## Qué aprendí

- Un prompt aislado falla porque la IA solo conoce lo que está escrito: el trabajo es diseñar el contexto, no escribir frases más largas.
- Un Context Pack separa las instrucciones fijas de los datos que cambian (variables) y declara cuál es la fuente de verdad y qué manda si hay conflicto.
- Las reglas buenas son órdenes directas y medibles ("máximo 180 palabras"), no sugerencias ("sé breve").
- Los guardrails salen de probar: dos de las reglas del pack nacieron de errores que aparecieron en las corridas (pasos armados desde el nombre de la pantalla y severidad deducida por silencio).
- Hace falta una salida alternativa: qué responde el sistema cuando la información no alcanza.

## Uso de IA

Las entregas se redactaron con ayuda de Claude (Anthropic) y las revisé y presenté yo. Las corridas de validación se ejecutaron con Claude y no con ChatGPT, y las notas de testing que usaron son ilustrativas. Un límite que quedó sin cubrir: la IA deduce el campo "Resultado esperado" cuando las notas no lo traen.

## Cómo lo aplico en QA

Uso el pack para pasar mis notas de prueba a reportes de bug claros. Siempre reviso el reporte contra mis notas antes de enviarlo.
