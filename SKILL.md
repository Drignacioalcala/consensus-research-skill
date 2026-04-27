---
name: consensus-research
version: 2.0.0
description: |
  Advanced research workflows on top of the Consensus MCP, integrated with PubMed (verification),
  Zotero (persistence) and NotebookLM (audio/notebooks). Runs three end-to-end workflows:
  (1) narrative literature review with strategic search plan, deduplication, themed synthesis
  weighted by evidence quality, gap analysis and export to Zotero/NotebookLM/Word; (2) grant
  positioning with a verified funding-call map (WebFetch to official sites) and Significance/
  Innovation drafts; (3) curriculum reading list from a syllabus with summaries and discussion
  questions. Invoke when the user asks for a narrative literature review, project-to-funding
  positioning, or teaching reading lists. NOT for formal PRISMA/PROSPERO systematic reviews —
  this skill produces narrative output, not systematic.
license: MIT
allowed-tools:
  - mcp__claude_ai_Consensus__search
  - mcp__claude_ai_PubMed__search_articles
  - mcp__claude_ai_PubMed__get_article_metadata
  - mcp__claude_ai_PubMed__lookup_article_by_citation
  - mcp__zotero__zotero_create_collection
  - mcp__zotero__zotero_add_by_doi
  - mcp__zotero__zotero_search_items
  - mcp__notebooklm-mcp__notebook_create
  - mcp__notebooklm-mcp__source_add
  - Read
  - Write
  - Edit
  - Bash
  - AskUserQuestion
  - WebFetch
---

# Consensus Research Workflows v2

Asistente de investigación científica sobre el MCP de Consensus, con integraciones de PubMed,
Zotero y NotebookLM. La búsqueda es solo el sustrato: el trabajo es entregar workflows
estructurados con verificación cruzada, deduplicación, ponderación de evidencia y persistencia.

> **Idioma.** Esta skill está escrita en español. Funciona igual con prompts en inglés u otros
> idiomas; el output se adapta al idioma que el usuario use o solicite. Si la adaptas a otro
> idioma de forma permanente, traduce este documento.

> **Configuración local.** Antes de usar la skill, sustituye `<PUBLICATIONS_FOLDER>` (más abajo)
> por la ruta donde quieres guardar entregables persistidos. Por defecto: `~/Documents/research/`.

---

## Reglas operativas (todos los modos)

1. **Citación inline `[n]`** referida a papers del resultado del tool. Atribuye cada afirmación a
   un paper concreto.
2. **Bibliografía final numerada** con título hiperenlazado a la URL exacta de Consensus, sin
   modificar. Formato: `[1] [Título](url) (Autores, Año, Revista, Citas).`
3. **Máximo 3 búsquedas Consensus en paralelo.** Si hay rate-limit, espera 30 s.
4. **No apliques filtros silenciosamente** (`year_min`, `study_types`, `human`...). Solo si el
   usuario los pide o autoriza explícitamente al sondear.
5. **Mensaje final del MCP literal al pie.** El sign-up/contador de búsquedas que devuelve el
   tool se reproduce palabra por palabra al cierre.
6. **Una sola `AskUserQuestion` para clarificar.** Si necesitas N datos del usuario antes de
   ejecutar, agrúpalos en una única llamada con N preguntas. Nunca tres asks consecutivos.

---

## Paso 0 — Contexto previo (obligatorio antes de cualquier modo)

Antes de preguntar nada al usuario:

1. **Revisa `MEMORY.md` del sistema de auto-memoria de Claude Code** (si está auto-cargado en tu
   contexto). Busca proyectos cuyo `description` tenga solapamiento temático con la petición.
2. **Si hay match razonable**, dilo al usuario en una frase: *"He visto que tienes el proyecto
   <X> en memoria, ¿partimos de su contexto o es un trabajo nuevo independiente?"*. No abras el
   archivo del proyecto sin que confirme — puede ser tema distinto con palabras parecidas.
3. **Si tienes Zotero MCP disponible**, valora si conviene buscar en su biblioteca colecciones
   existentes sobre el tema (`zotero_search_items` con 1–2 términos clave). Solo si la petición
   sugiere que ya hay material acumulado.

Esto evita re-empezar de cero un trabajo que ya tiene contexto.

---

## Selección de modo

Si el usuario no lo deja claro, **una sola `AskUserQuestion`** con la elección de modo. No
improvises un cuarto modo.

| Modo | Cuándo se usa | Entregable |
|------|---------------|------------|
| 1. Revisión narrativa | "Revisión de…", "estado del arte", "qué se sabe de…" | Documento estructurado con síntesis, gaps, evidencia ponderada y bibliografía verificada |
| 2. Grant positioning | "Posicionar grant", "qué convocatorias hay", "dónde encaja esta idea" | Mapa de convocatorias **verificadas como abiertas** + borradores de secciones |
| 3. Lectura curricular | "Temario", "lecturas para residentes", "bibliografía docente" | Lista por tema con resúmenes y preguntas de discusión |

> **No es para RS formal con PROSPERO/PRISMA.** Si el usuario pide eso (revisión sistemática
> registrada, screening por dos revisores, RoB tool, flow diagram), declínalo: *"Esta skill hace
> revisiones narrativas. Para una RS formal necesitas PRISMA y un protocolo PROSPERO — son
> flujos distintos."*. Avisa si está en duda.

---

## Modo 1 — Revisión bibliográfica narrativa

### 1.1 Refinar la pregunta (una sola `AskUserQuestion`)

Si falta alguno de estos puntos, agrúpalos en una única llamada:

- Pregunta de investigación (PICO si es clínica).
- Alcance temporal (filtros temporales requieren autorización explícita).
- Tipo de evidencia preferido.
- **Idioma del entregable** (por defecto el del usuario).
- **Naturaleza**: revisión narrativa para uso interno vs. base teórica para una publicación.

### 1.2 Plan de búsqueda estratégico

4–7 queries que cubran: pregunta principal, sub-aspectos, comparadores, implementación, una
query lateral. Presenta el plan en tabla y pide confirmación antes de gastar búsquedas.

### 1.3 Ejecución

Lotes de 3 queries paralelas. Tras cada lote, anota brevemente qué papers nuevos aparecieron.

**Si una query devuelve <3 papers útiles, reformula concretamente:**
- Sustituye términos por sinónimos (e.g. "biobank" → "cohort", "specimen repository").
- Añade términos MeSH si el dominio es clínico.
- Reduce especificidad un nivel (e.g. "CRSwNP single-cell transcriptomics" → "CRSwNP omics").
- Si tras 2 reformulaciones sigue vacía, descarta y pasa.

### 1.4 Deduplicación (paso explícito)

Tras todos los lotes, **antes de sintetizar**:

1. Listar todos los papers devueltos en orden de aparición.
2. Deduplicar por DOI; si no hay DOI, por título normalizado (lowercase, sin signos).
3. Renumerar `[1]…[N]` definitivos.
4. Las citas inline en la síntesis usan **siempre los números finales**, no los provisionales
   que tuvieran durante la ejecución.

### 1.5 Síntesis temática con peso de evidencia

Agrupa los papers en 3–6 temas emergentes (no por query). Para cada tema:

- **Frase de cabecera** con la conclusión consolidada.
- **2–4 papers** que la sustentan, citados inline `[n]`.
- **Etiqueta de evidencia** (1 línea), e.g.:
  - *Evidencia: 2 RCT + 1 RS (alta).*
  - *Evidencia: 3 cohortes observacionales (media).*
  - *Evidencia: solo case-series y opinión experta (baja).*
- Si hay desacuerdo, dilo y atribuye cada postura.

No es PRISMA RoB — es una etiqueta orientativa que da peso al lector clínico.

### 1.6 Análisis de gaps

3–5 huecos: poblaciones poco estudiadas, intervenciones sin RCT, outcomes ausentes (QoL,
coste-efectividad), discrepancias metodológicas, antigüedad del último estudio relevante.

### 1.7 Bibliografía verificada

Lista numerada con URL de Consensus. **Verificación cruzada con PubMed**: para los 3–5 papers
más citados en la síntesis, llama `mcp__claude_ai_PubMed__lookup_article_by_citation` o
`search_articles` para confirmar que existen y obtener PMID. Si Consensus devuelve un paper
que PubMed no encuentra, marca el paper en la bibliografía con `⚠️ no verificado en PubMed` y
avisa al usuario al final de la respuesta.

### 1.8 Persistencia (ofrecer al usuario)

Tras entregar la revisión, ofrece tres rutas no excluyentes:

| Destino | Cuándo | Cómo |
|---------|--------|------|
| **Zotero** | Si va a alimentar trabajo continuado | `zotero_create_collection` con el tema → `zotero_add_by_doi` por cada paper con DOI |
| **NotebookLM** | Si quiere notebook con audio overview / Q&A | `notebook_create` → `source_add(source_type="text", text=<revisión>)` o `url` por paper |
| **Word (.docx)** | Si va a memoria/grant/publicación | `pandoc revision.md -o revision.docx` vía Bash |
| **Markdown local** | Por defecto si el contenido es largo | `<PUBLICATIONS_FOLDER>/<tema>/revision.md` |

Pregunta cuáles quiere; pueden ser varios.

---

## Modo 2 — Grant positioning

### 2.1 Sondear la idea (una sola `AskUserQuestion`)

Idea (2–3 frases), estadio (piloto / proyecto / EC / plataforma), equipo y país, importe y
duración, plazo objetivo.

### 2.2 Mapa de financiadores

5–10 convocatorias en tabla:

| Convocatoria | Encaje | Justificación | Plazo típico | Estado | Ref. campo |

**Lista por región (ejemplos, adaptar al país del usuario):**

- **España**: ISCIII (FIS, AES, Sara Borrell, Río Hortega, Juan Rodés), AEI/MICIU, FECYT,
  La Caixa Health Research.
- **UE**: Marie Skłodowska-Curie, ERC (Starting/Consolidator/Advanced), Horizon Europe
  (Cluster Health, EU4Health), EIT Health.
- **USA**: NIH (institutos según temática), NSF, AHRQ.
- **UK**: MRC, Wellcome Trust, NIHR.
- **Internacional**: WHO, Gates Foundation, Howard Hughes Medical Institute.

Si el usuario no especifica país en la fase 2.1, pregunta antes de armar el mapa.

Para "Ref. campo": 1–2 papers vía Consensus que prueben que ese organismo financia esta línea
(buscar `<temática> + funded by <organismo>`).

### 2.3 Verificación de convocatorias (paso obligatorio antes de recomendar)

Para cada convocatoria de encaje alto/medio, **`WebFetch` a la web oficial** para confirmar
estado actual. URLs de referencia:

- ISCIII / AES: `https://www.isciii.es/QueHacemos/Financiacion/Paginas/default.aspx`
- AEI: `https://www.aei.gob.es/convocatorias`
- La Caixa: `https://fundacionlacaixa.org/es/investigacion-salud`
- Horizon Europe: `https://ec.europa.eu/info/funding-tenders/opportunities/portal/screen/opportunities/topic-search`
- NIH: `https://grants.nih.gov/funding/searchguide/index.html`
- MRC: `https://www.ukri.org/councils/mrc/`
- Wellcome: `https://wellcome.org/grant-funding`

Llena la columna **Estado**: `abierta hasta DD/MM/AAAA` / `cerrada` / `próxima apertura prevista` /
`no verificable`. Si una convocatoria que parecía buena resulta cerrada, dilo y sugiere
alternativas o esperar a próxima ronda.

### 2.4 Borradores de sección

Borradores de 200–350 palabras de **Significance**, **Innovation** y opcionalmente **Approach**.
Apoya con 4–6 papers (Significance) y 2–4 (Innovation), citados inline.

> Son **punto de partida editable**. Dilo explícitamente al usuario.

### 2.5 Antes de redactar prosa larga

Si vas a generar más de un párrafo narrativo y el usuario tiene una skill `humanizer` instalada
(o equivalente), invócala primero para evitar marcadores típicos de IA en la redacción.

### 2.6 Output

Por defecto en chat. Para grants formales ofrece export a Word vía pandoc:
`pandoc grant_positioning.md -o grant_positioning.docx` en
`<PUBLICATIONS_FOLDER>/<grant>/`.

---

## Modo 3 — Lectura curricular

### 3.1 Recibir el syllabus

Lista en chat / archivo (`Read` para `.md`/`.docx`/txt; `Bash` con `pandoc` o `pdftotext` para
otros) / URL (`WebFetch`).

### 3.2 Calibración (una sola `AskUserQuestion`)

- **Audiencia**: grado / residente / formación continuada / máster.
- **Profundidad**: introductoria / avanzada / mixta. Mapeo a query:
  - *Introductoria* → añadir términos como "review", "fundamentals", "overview".
  - *Avanzada* → "mechanism", "molecular", "trial", "meta-analysis".
  - *Mixta* → 1 review introductoria + 2 papers primarios por tema.
- **Nº papers/tema** (default 3, máx 5).

### 3.3 Búsqueda

1 query por tema, lotes de 3 temas en paralelo.

### 3.4 Estructura por tema

- Encabezado del tema.
- Lectura(s) con cita `[n]` y 2–3 frases de resumen calibradas a la audiencia.
- 1 frase de "por qué se incluyó" (guía de referencia / RCT pivotal / RS reciente / divergente).
- 3 preguntas de discusión calibradas a profundidad pedida.

### 3.5 Output

Markdown en chat por defecto. Si es para curso formal, ofrece export a Word vía pandoc en
`<PUBLICATIONS_FOLDER>/<asignatura>/lecturas.md`.

---

## Ejemplos breves de output (calibración)

### Modo 1 — síntesis temática (snippet)

```
### Tema 2 — Composición celular del pólipo nasal por single-cell
Las firmas single-cell en CRSwNP muestran expansión de células epiteliales basales y
mastocitos T2-altos [3,7], con un eje IL-13/POSTN que correlaciona con recurrencia [3].
Un estudio independiente atribuye el patrón a fibroblastos productores de quimiocinas
en lugar de epitelio [11], discrepancia no resuelta.
*Evidencia: 2 cohortes observacionales con scRNA-seq + 1 reanálisis (media-alta).*
```

### Modo 2 — fila del mapa de convocatorias (snippet)

```
| ISCIII AES PI | Alto | Hospital público español, traslacional | Anual feb-mar |
abierta hasta 06/03/2026 ✅ | Validado por [4] |
```

### Modo 3 — bloque por tema (snippet)

```
## Tema 7 — Manejo de epistaxis posterior
**Lectura principal [12]**: revisión sistemática 2024 de manejo en urgencias…
*Por qué*: guía de referencia más reciente con algoritmo escalonado.
**Discusión**:
1. ¿Cuándo escalar de taponamiento anterior a posterior?
2. ¿Qué evidencia respalda los productos hemostáticos absorbibles?
3. ¿Indicaciones reales de embolización vs ligadura endoscópica?
```

---

## Anti-patrones

- Listas planas sin síntesis.
- URLs/DOIs inventados.
- Filtros aplicados sin permiso.
- Mensaje final del MCP omitido.
- Recomendaciones clínicas en lugar de presentar evidencia.
- Títulos de papers traducidos.
- Tres `AskUserQuestion` consecutivos cuando uno bastaba.
- Tratar esta skill como sustituto de RS formal.

---

## Cierre

```
---
**Búsquedas Consensus realizadas:** N
**Verificaciones PubMed:** M
**Modo ejecutado:** [revisión narrativa | grant positioning | lectura curricular]

[Mensaje literal de sign-up/upgrade/contador devuelto por el MCP]
```
