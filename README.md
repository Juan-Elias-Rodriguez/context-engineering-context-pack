# Context engineering: el prompt engineering que sí importa

Repositorio de cierre del curso **Context engineering: el prompt engineering que sí importa** (Coderhouse, 2026). Reúne el certificado y las tres entregas del curso, que culminan en un Context Pack reutilizable que convierte notas de testing desordenadas en reportes de bug de formato fijo.

## Contenido

| Carpeta | Qué hay |
|---|---|
| `certificado/` | Certificado del curso (31 de diciembre de 2026). |
| `entregas/` | Las 3 entregas en PDF, en orden. |
| `plantilla/` | El Context Pack final en texto, listo para copiar y pegar. |
| `NOTAS.md` | Notas de cada entrega, qué aprendí y cómo usé IA. |

### Entregas

1. `01_Context_Pack_Base.pdf`: arquitectura base (tarea, objetivo medible, audiencia, restricciones y fuente de verdad).
2. `02_Context_Pack_Profesional_v2.pdf`: variables dinámicas, datos autoritativos, reglas de control y registro de validación con dos corridas.
3. `03_Context_Pack_Final.pdf`: sistema consolidado con jerarquía de autoridad, guía de uso, evidencia de validación y bitácora de cambios.

## El sistema en una línea

Un prompt-plantilla con 4 variables y 7 reglas críticas que produce un reporte de bug de 7 campos (máximo 180 palabras), marca lo que falta como `DATO FALTANTE` en lugar de inventarlo y responde "No hay información suficiente" si las notas no alcanzan.

## Alcance y honestidad

- Las notas de testing usadas en las corridas de validación son **ilustrativas**, no bugs reales.
- Las corridas de validación se ejecutaron con **Claude**, no con ChatGPT como sugería el curso. Ver `NOTAS.md`.
- La escala de severidad S1 a S4 es una convención propia del ejercicio.

Autor: Juan Elías Rodríguez · [LinkedIn](https://www.linkedin.com/in/juan-elias-rodriguez-in)
