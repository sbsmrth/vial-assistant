# Fuentes

Fuentes que usa el proyecto (v1). Decisiones: `DECISIONS.md` D-010 a D-012. Detalle del proceso:
`PLAN.md` §2. En I0 esta lista pasa a `data/config/sources.yaml`, que es la que lee el pipeline.

Todas las normas se descargan en **HTML** desde el Gestor Normativo de Función Pública.

## Fuente primaria

De aquí sale el texto literal que muestra la app.

| id | Norma | URL |
|---|---|---|
| `ley769` | Ley 769 de 2002, Código Nacional de Tránsito Terrestre (texto compilado y actualizado) | https://www.funcionpublica.gov.co/eva/gestornormativo/norma.php?i=5557 |

Artículos que se extraen:

| Artículo | Para qué |
|---|---|
| 131 | Infracciones: códigos, descripción y multa en SMLDV |
| 125 | Inmovilización |
| 30, 42, 50, 52, 94, 127 | Artículos de referencia (p. ej., 30: equipo de carretera; 127: retiro del vehículo con grúa, parágrafo 1) |

## Fuentes de verificación

Leyes que modificaron el Código. No aportan texto a la app: sirven para contrastar los ítems que
la compilada marca como modificados o adicionados (métrica D4).

| id | Norma | URL |
|---|---|---|
| `ley1383` | Ley 1383 de 2010 | https://www.funcionpublica.gov.co/eva/gestornormativo/norma.php?i=39180 |
| `ley1696` | Ley 1696 de 2013 | https://www.funcionpublica.gov.co/eva/gestornormativo/norma.php?i=55964 |
| `ley2251` | Ley 2251 de 2022 | https://www.funcionpublica.gov.co/eva/gestornormativo/norma.php?i=189806 |
| `ley2435` | Ley 2435 de 2024 | https://www.funcionpublica.gov.co/eva/gestornormativo/norma.php?i=255996 |

## Fuente auxiliar: valor estimado en pesos

| id | Documento | Ubicación |
|---|---|---|
| `circular_multas` | Circular externa Mintransporte 20264000000037 (02-01-2026) | Sin URL pública. Copia manual en `data/raw/circular_multas/` |

- Trae la tabla SMLDV → equivalencia en UVB → valor de la multa en pesos para 2026.
- Solo se usa para el "Valor estimado 2026" de la ficha. No se cita, no lleva QR y no aparece en
  el Modo agente. Si hace falta mencionarla, se nombra solo por su número.
- Cada año se reemplaza por la circular nueva.
