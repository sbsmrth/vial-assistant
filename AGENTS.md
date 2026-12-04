## Qué es este proyecto

Una PWA (app web instalable en el celular) para personas en Colombia que acaban de recibir un
comparendo o enfrentan una inmovilización. A partir de una descripción coloquial ("me pararon y no
tenía el seguro"), la app:

1. encuentra la infracción candidata y, si hay ambigüedad, pide el dato que falta;
2. muestra la ficha: código, descripción oficial, multa en SMLDV con su valor estimado en pesos,
   si procede la inmovilización, texto literal de la norma, fuente y fecha de verificación; también
   muestra artículos de referencia del Código (p. ej., equipo de carretera o retiro con grúa);
3. ofrece un **Modo agente** para mostrarle al agente, con respeto, el texto literal y su fuente
   (URL y QR);
4. con señal, explica en lenguaje claro usando solo la ficha.

- **Sin señal** funciona lo crítico: fichas, búsqueda local y Modo agente.
- **Con señal**, un backend con LLM interpreta descripciones libres (RAG). El LLM solo elige entre
  las candidatas (o declara ambigüedad o fuera de alcance) y redacta a partir de la ficha.
- **Alcance v1:** normas nacionales sobre infracciones e inmovilización.
- **Fuera de alcance:** procedimientos posteriores al comparendo, normas locales,
  jurisprudencia, consulta de comparendos reales (SIMIT/RUNT), asesoría legal y cualquier ayuda
  para evadir controles.
- Se construye en 2 días: se prioriza una app funcional, una evaluación medida y
  prácticas éticas y seguras por encima de funcionalidades extra.

El plan por iteraciones está en `PLAN.md`: alcance detallado, fuentes y metadatos, modelos,
evaluación y despliegue. Las decisiones tomadas se registran en `docs/DECISIONS.md`.

## Reglas de oro (no negociables)

1. **Nunca inventes datos legales.** Códigos, descripciones, valores, UVB, inmovilización, plazos,
   artículos y URLs salen únicamente de `data/raw/` (normas descargadas) o de los archivos de
   `data/config/` que llena y aprueba el humano. Si un dato falta o es dudoso, márcalo
   `por_verificar`, deja un `TODO(humano)` y avísame. No completes con conocimiento propio aunque
   estés seguro.
2. **El LLM no decide los datos críticos.** En ejecución, el LLM solo (a) elige entre las fichas
   candidatas (códigos o artículos) que entrega la búsqueda, o declara ambigüedad, y (b) redacta explicaciones usando
   únicamente la ficha. Valor, inmovilización, texto literal y fuente se muestran siempre desde
   `fichas.json`, nunca desde texto generado.
3. **Los datos crudos son inmutables.** Nunca edites `data/raw/`. Toda transformación produce
   archivos nuevos en `data/interim/` o `data/processed/`.
4. **Los secretos solo van en el backend.** Las keys de Gemini y Qdrant viven en variables de
   entorno (`.env` en local, ignorado por git; panel de Vercel en producción). Nunca en el
   frontend, en commits ni en logs. El backend y el CI usan solo
   `QDRANT_READ_ONLY_API_KEY`; `QDRANT_API_KEY` (escritura) solo la usa `make vectors` en local.
5. **Privacidad.** No persistas ni registres placas, cédulas, teléfonos, nombres ni ubicación.
   Redacta en el cliente antes de enviar y vuelve a redactar en el servidor antes de registrar.
6. **Si una fuente no se puede descargar**, no uses mirrors, cachés ni scrapers alternativos: pide al
   humano que guarde el archivo manualmente en `data/raw/` y continúa con lo demás.
7. **Trabaja por fases.** Sigue `PLAN.md` en orden. Al terminar cada fase: corre los tests, marca la
   checklist de `PLAN.md`, registra decisiones en `docs/DECISIONS.md` y muestra un resumen corto.
   En cada **CHECKPOINT HUMANO**, detente y espera confirmación antes de seguir.
8. **Tono de la app:** español de Colombia, respetuoso, informativo y no confrontacional. Nunca
   ayudar a evadir controles (alcoholimetría, cámaras, placas). Siempre visibles: "Información
   general, no es asesoría legal" y la fecha de verificación de los datos.
9. **Antes de escribir un parser, inspecciona el archivo real** y documenta su estructura en
   `docs/DECISIONS.md`. No asumas el formato del HTML.

## Stack

- **Pipeline de datos y evaluación:** Python 3.14, pydantic v2, beautifulsoup4 + lxml, pypdf
  (tabla de la circular de multas), pyyaml, pytest.
- **Backend:** FastAPI + uvicorn, Pydantic AI (`pydantic-ai-slim[google]`: salida estructurada,
  guardrails y reintentos; el proveedor se cambia con el nombre del modelo), `google-genai`
  (embeddings), `qdrant-client`, slowapi (rate limit).
- **Base vectorial:** Qdrant Cloud (cluster gratuito): búsqueda híbrida densa + BM25 con fusión
  RRF. No es fuente de verdad: se reconstruye con `make vectors`.
- **Despliegue:** Vercel (plan Hobby). La PWA y FastAPI van en el mismo proyecto y el mismo
  origen: `/api/*` llega a Python y el resto a la PWA.
- **Frontend:** Vite + JavaScript sin framework, vite-plugin-pwa (Workbox), MiniSearch, qrcode,
  vitest.
- **Búsqueda semántica en el navegador (opcional):** transformers.js (`@huggingface/transformers`).

## Comandos (Makefile)

```
make setup      # instala dependencias de Python y Node
make data       # pipeline: descarga → parseo → fichas → validación
make test       # pytest + vitest
make index      # exporta fichas e índice a web/public/data y la copia del backend
make vectors    # embeddings (con caché) + carga la colección versionada en Qdrant; solo local
make eval       # evaluación sin LLM (datos + recuperación), gratis, corre en CI → eval/report.md
make eval-llm   # evaluación end-to-end con LLM; cuesta créditos, solo manual → eval/report.md
make backend    # levanta FastAPI en local
make web        # levanta el frontend en local
make demo       # build de la PWA + backend local con el mismo origen (pruebas locales)
```

## Convenciones

- Código fuente en inglés, comentarios y documentación en español.
- Campos de datos en español sin tildes: `codigo`, `inmovilizacion`, `texto_literal`.
- Funciones pequeñas y probadas; cada script del pipeline es idempotente y re-ejecutable.
- Toda salida de un LLM que llegue a la app debe estar marcada `revisado: true` por el humano
  (modo sin señal) o haber pasado los guardrails del backend (modo con señal).
- Commits pequeños por fase con conventional commits y en inglés.