## Qué es este proyecto

Una PWA (app web instalable en el celular) que, ante un comparendo o una inmovilización, permite:
encontrar la infracción a partir de una descripción coloquial, ver su valor, saber si procede la
inmovilización y **mostrarle al agente el texto literal de la norma con su fuente**.

- **Sin señal** funciona lo crítico: fichas verificadas, búsqueda local y "Modo agente".
- **Con señal**, un backend con LLM interpreta descripciones libres y explica en lenguaje claro (RAG).
- Es un proyecto académico: se prioriza una demo funcional, una evaluación medida y
  prácticas éticas y seguras por encima de funcionalidades extra.

El plan completo por fases está en `PLAN.md`. Las decisiones tomadas se registran en `DECISIONS.md`.

## Reglas de oro (no negociables)

1. **Nunca inventes datos legales.** Códigos, descripciones, valores, UVB, inmovilización, plazos,
   artículos y URLs salen únicamente de `data/raw/` (normas descargadas) o de los archivos de
   `data/config/` que llena y aprueba el humano. Si un dato falta o es dudoso, márcalo
   `por_verificar`, deja un `TODO(humano)` y avísame. No completes con conocimiento propio aunque
   estés seguro.
2. **El LLM no decide los datos críticos.** En ejecución, el LLM solo (a) elige entre los códigos
   candidatos que entrega la búsqueda, o declara ambigüedad, y (b) redacta explicaciones usando
   únicamente la ficha. Valor, inmovilización, texto literal y fuente se muestran siempre desde
   `fichas.json`, nunca desde texto generado.
3. **Los datos crudos son inmutables.** Nunca edites `data/raw/`. Toda transformación produce
   archivos nuevos en `data/interim/` o `data/processed/`.
4. **Los secretos solo van en el backend.** La API key del LLM vive en variables de entorno del
   backend (`.env`, ignorado por git). Nunca en el frontend, en commits ni en logs.
5. **Privacidad.** No persistas ni registres placas, cédulas, teléfonos, nombres ni ubicación.
   Redacta en el cliente antes de enviar y vuelve a redactar en el servidor antes de registrar.
6. **Si una fuente no se puede descargar**, no uses mirrors, cachés ni scrapers alternativos: pide al
   humano que guarde el archivo manualmente en `data/raw/` y continúa con lo demás.
7. **Trabaja por fases.** Sigue `PLAN.md` en orden. Al terminar cada fase: corre los tests, marca la
   checklist de `PLAN.md`, registra decisiones en `DECISIONS.md` y muestra un resumen corto.
   En cada **CHECKPOINT HUMANO**, detente y espera confirmación antes de seguir.
8. **Tono de la app:** español de Colombia, respetuoso, informativo y no confrontacional. Nunca
   ayudar a evadir controles (alcoholimetría, cámaras, placas). Siempre visibles: "Información
   general, no es asesoría legal" y la fecha de verificación de los datos.
9. **Antes de escribir un parser, inspecciona el archivo real** y documenta su estructura en
   `DECISIONS.md`. No asumas el formato del HTML.

## Stack

- **Pipeline de datos y evaluación:** Python 3.14, pydantic v2, beautifulsoup4 + lxml, pyyaml,
  pytest.
- **Backend:** FastAPI + uvicorn, SDK `openai` con `base_url` configurable (sirve para OpenAI,
  Ollama y otros proveedores compatibles), adaptador opcional para Anthropic, slowapi (rate limit).
- **Frontend:** Vite + JavaScript sin framework, vite-plugin-pwa (Workbox), MiniSearch, qrcode,
  vitest.
- **Búsqueda semántica en el navegador (opcional):** transformers.js (`@huggingface/transformers`).

## Comandos (Makefile)

```
make setup      # instala dependencias de Python y Node
make data       # pipeline: descarga → parseo → fichas → validación
make test       # pytest + vitest
make index      # exporta fichas, procedimientos e índice a web/public/data
make eval       # evaluación de recuperación + end-to-end → eval/report.md
make backend    # levanta FastAPI en local
make web        # levanta el frontend en local
```

## Convenciones

- Código fuente en inglés, comentarios y documentación en español.
- Campos de datos en español sin tildes: `codigo`, `inmovilizacion`, `texto_literal`.
- Funciones pequeñas y probadas; cada script del pipeline es idempotente y re-ejecutable.
- Toda salida de un LLM que llegue a la app debe estar marcada `revisado: true` por el humano
  (modo sin señal) o haber pasado los guardrails del backend (modo con señal).
- Commits pequeños por fase con conventional commits y en inglés.