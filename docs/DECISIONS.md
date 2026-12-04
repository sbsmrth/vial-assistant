# DECISIONS

Registro de decisiones del proyecto. Formato: **ID · fecha · decisión** + motivo y consecuencias.
Las preguntas aún abiertas viven en `PLAN.md` §9 hasta que se confirman.

## D-001 · 2026-11-30 · Plazo de 2 días
El plan se organiza en iteraciones con tiempo fijo y una línea de corte explícita (`PLAN.md` §7.3).

## D-002 · 2026-11-30 · Alcance v1: infracciones + inmovilización, normas nacionales
Los procedimientos posteriores al comparendo (pago, descuentos, impugnación, patios) y las normas
locales pasan al backlog.

## D-003 · 2026-11-30 · Presupuesto: USD 5 de créditos del API de Gemini; nada más de pago
- Un solo proveedor de LLM (Gemini) para generación y embeddings. Sin LLM como juez: la calidad
  de las explicaciones la revisa el humano sobre una muestra (`PLAN.md` §4.3).
- Las suscripciones de ChatGPT y Gemini no incluyen API: se usan solo en tiempo de diseño
  (borradores revisados por el humano). Nunca como fuente de datos
  legales.
- La evaluación con LLM (`make eval-llm`) solo se corre a mano; el backend tiene tope diario e
  interruptor `LLM_ENABLED`.

## D-004 · 2026-11-30 · Un solo revisor humano
Se verifican a fondo las fichas del núcleo (códigos esperados en la evaluación + frecuentes) y una
muestra aleatoria del resto. No se puede medir el acuerdo entre anotadores: queda como limitación
declarada.

## D-005 · 2026-11-30 · Jornadas de ~9 h
Los time-box de `PLAN.md` §7 suponen unas 9 h por día durante los 2 días.

## D-006 · 2026-11-30 · Fichas `por_verificar`: visibles con aviso, fuera del Modo agente
Mostrarle a la autoridad una norma mal extraída es el error más dañino. En búsqueda y ficha se
muestran con una insignia visible; el Modo agente solo abre fichas verificadas.

## D-007 · 2026-11-30 · Métricas de recuperación y decisión; sin latencia
- La latencia no se evalúa.
- Ranking (R1, R2): Recall@k, Precision@k y MRR. Se reemplaza Hit@k, que con un solo código
  correcto equivale a Recall@k.
- Sistema completo: exactitud (= Precision@1) y precisión/recall del conjunto devuelto (E1);
  precisión, recall y F1 por clase de decisión con matriz de confusión (E2).
- Todas con intervalo de confianza del 95 % (bootstrap), por el tamaño pequeño del conjunto.

## D-008 · 2026-11-30 · Python 3.14
Vercel soporta 3.14; se comprueba el día 1 con el "hola mundo" de I0.

## D-009 · 2026-11-30 · Despliegue: un solo proyecto en Vercel (plan Hobby)
PWA estática y FastAPI en el mismo proyecto y el mismo origen: `/api/*` va al servicio de Python y
el resto a la PWA. No hace falta configurar una URL de backend ni habilitar CORS.
Descartados:
- Render: se duerme tras 15 min sin tráfico y tarda hasta 1 min en despertar.
- Cloudflare Workers: exige reescribir el backend en JavaScript.
- Hugging Face Spaces: hay reportes de errores de cuota en la capa gratuita.
- Cloud Run: exige cuenta de facturación.
- Backend en el PC con túnel: la URL cambia en cada arranque, y en iPhone habría que pegarla a
  mano dentro de la app instalada.

## D-010 · 2026-12-04 · Fuente primaria: Ley 769 compilada, en HTML (Función Pública)
- El texto literal sale solo de la compilación del Gestor Normativo (`norma.php?i=5557`).
  Consolidar a mano ley por ley sería hacer la consolidación jurídica nosotros (regla 1).
- Las leyes modificatorias (2435/2024, 1383/2010, 1696/2013, 2251/2022) son fuentes de
  verificación: se contrastan con cada ítem marcado como modificado o adicionado (métrica D4).
- HTML en vez de PDF: `norma_pdf.php` genera el PDF a pedido desde el mismo HTML, pierde estructura
  y cambia de sha256 en cada descarga. Los cambios de la norma se detectan con el hash del texto
  normalizado (`sha256_texto`), no con el de los bytes.

## D-011 · 2026-12-04 · Multa: SMLDV de la ley (citable) + valor estimado en pesos (circular)
- La fuente legal de la multa es la Ley 769, en SMLDV. Es lo que se cita y lo que muestra el Modo
  agente.
- Para el usuario, la ficha muestra además un valor **estimado** en pesos con su año, tomado de la
  tabla de la circular externa de Mintransporte 20264000000037 (02-01-2026). La circular no tiene
  URL pública: se guarda a mano en `data/raw/`, se identifica por número y sha256, no lleva QR y,
  si hace falta citarla, solo se nombra por su número. La UVB no se muestra.
- El pipeline busca el valor en la tabla; no lo calcula. Solo comprueba la aritmética de cada fila
  (D5). Si la cantidad no está en la tabla, no se muestra valor estimado.
- Cada año hay que cargar la circular nueva.

## D-012 · 2026-12-04 · Artículos de referencia: 30, 42, 50, 52, 94, 125 y 127 de la Ley 769
- Además de las infracciones del Art. 131, la app incluye estos artículos como fichas de tipo
  `articulo`, divididas en partes (incisos, numerales, parágrafos) que se indexan por separado.
- La búsqueda y el LLM trabajan con `id` de ficha (código o `ART-n`); la clase de decisión
  `codigo` pasa a llamarse `ficha`.
- La relación infracción ↔ artículo solo la aprueba el humano (`relaciones.yaml`).
- Para el Art. 127 se espera que los usuarios pregunten por el retiro del vehículo con el
  conductor presente: la app muestra el texto literal con tono respetuoso y nunca sugiere
  enfrentarse al agente (regla 8).

## D-013 · 2026-12-04 · Pydantic AI para el paso de generación
- Un agente sin herramientas con `output_type` (modelo pydantic de la respuesta),
  `output_validator` con los guardrails y un solo reintento (`retries={'output': 1}`) para cuidar
  el presupuesto. Si el reintento falla, se usa la explicación de plantilla.
- Los tests usan `TestModel` / `FunctionModel`: no gastan créditos.
- Reemplaza al SDK `openai` con `base_url`; Gemini se usa con su proveedor nativo. Los embeddings
  se piden con `google-genai`.
- No se usa `pydantic_evals`: las métricas ya están definidas en `PLAN.md` §4.
