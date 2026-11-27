# Searchable case law with local LLMs

**Ask a legal question in plain Spanish; get an answer built only from court rulings, with the exact passage, ruling and page behind every claim.**

Federal district courts in Mexico City publish their rulings, but as thousands of long documents with no structure. A lawyer preparing a case wants to know how these courts have decided arguments like theirs, with the exact paragraph to cite. This project turns the 2025 rulings of ten administrative district courts into **364,521 searchable passages**, and answers questions over them with a language model that **runs entirely on one desktop GPU**: no document leaves the machine.

---

## What it answers

Three questions, answered end to end by the system: hybrid retrieval over the full index, then the local model (Qwen3.5-9B) writing the answer from the retrieved passages, then an automatic check of every quote against the ruling it comes from. The answers are the model's own words, unedited; the quotes are the court's.

### «¿El banco es autoridad para efectos del amparo cuando congela mi cuenta?»
*Is a bank an authority, for the purposes of an amparo, when it freezes my account?*

> Sí, el banco es autoridad responsable cuando bloquea cuentas de manera unilateral y discrecional, impidiendo el acceso a recursos. Según el pasaje [3], esto se determina cuando las instituciones bancarias actúan sin base contractual, lo que las hace sujetas al juicio de amparo. Por el contrario, si el bloqueo se realiza con base en las cláusulas del contrato celebrado con el usuario, no es un acto de autoridad y el juicio es improcedente, como indica el pasaje [2].

| | Where it is | Literal passage | Check |
|---|---|---|---|
| [3] | 10th District Court, amparo 1355/2025, p. 7 | «…las instituciones bancarias tienen el carácter de autoridad responsable para efectos del juicio de amparo cuando de manera unilateral y discrecional bloquean las cuentas de los usuarios del servicio financiero, impidiéndoles acceder a los recursos en ellas contenidos.» | ✅ literal |
| [2] | 7th District Court, amparo 507/2025, p. 11 | «BLOQUEO O RESTRICCIÓN DE CUENTAS BANCARIAS. NO ES UN ACTO DE AUTORIDAD PARA EFECTOS DE LA PROCEDENCIA DEL JUICIO DE AMPARO, CUANDO LA INSTITUCIÓN FINANCIERA LO REALIZA CON BASE EN LAS CLÁUSULAS DEL CONTRATO QUE CELEBRÓ CON EL USUARIO.» | ✅ literal |

### «¿Qué pasa si la autoridad niega el acto en su informe justificado y yo no aporto pruebas de que existe?»
*What happens if the authority denies the act in its report and I bring no evidence that it exists?*

> Si el acto reclamado es de naturaleza positiva y la autoridad lo niega, la carga probatoria se traslada a la parte quejosa, quien deberá aportar elementos para desvirtuar esa negativa antes de la audiencia constitucional. Si no se aportan tales pruebas, el acto no podrá tenerse por cierto conforme a lo manifestado por la autoridad. En cambio, si el acto es de naturaleza omisiva y la autoridad niega su existencia, se verificará su aptitud legal para actuar, determinando si la omisión debe tenerse por cierta salvo prueba en contrario o si se debe sobreseer el juicio.

| | Where it is | Literal passage | Check |
|---|---|---|---|
| [1] | 1st District Court, amparo 1644/2025, p. 6 | «si el acto reclamado es de naturaleza positiva y la autoridad responsable niega su existencia, la carga probatoria se trasladará a la parte quejosa y, por consiguiente, ésta deberá aportar los elementos que estime necesarios para desvirtuar esa negativa antes de la celebración de la audiencia constitucional» | ✅ literal |
| [1] | 1st District Court, amparo 1644/2025, p. 6 | «de ser el caso, la omisión atribuida deberá tenerse por cierta salvo prueba en contrario; mientras que, de no ser así, deberá tenerse por inexistente y, en consecuencia, se deberá sobreseer en el juicio» | ✅ literal |

### «¿Cuál es el plazo para presentar la demanda de amparo y desde cuándo se cuenta?»
*What is the deadline to file an amparo, and from when does it run?*

> El plazo general para presentar la demanda de amparo es de quince días, conforme al artículo 17. Este término se computa a partir del día siguiente a la notificación, al conocimiento del acto o a cuando se ostente sabedor de él, según el artículo 18. Los criterios para iniciar el cómputo son excluyentes, por lo que no existe un orden de prelación entre ellos.

| | Where it is | Literal passage | Check |
|---|---|---|---|
| [4] | 7th District Court, amparo 184/2025, p. 9 | «Por su parte, el artículo 17 establece que, por regla general, el plazo para presentar la demanda de amparo será de quince días, salvo las excepciones que ahí enlista.» | ✅ literal |
| [4] | 7th District Court, amparo 184/2025, p. 9 | «A su vez, el artículo 18 precisa tres momentos a partir de los cuales debe computarse el plazo de quince días para la promoción del juicio de amparo, los cuales se cuentan, respectivamente, a partir del día siguiente:» | ✅ repaired to the exact text (99.5 % match) |
| [6] | 8th District Court, amparo 400/2025, p. 14 | «En relación con los tres criterios que deben tomarse en cuenta para comenzar a computar el plazo de quince días, la Suprema Corte de Justicia de la Nación determinó que son excluyentes, por lo que no debe seguirse un orden de prelación para tomar cualquiera de ellos como referencia para empezar a contar dicho término.» | ✅ literal |

Each answer takes about 20–45 seconds of retrieval on the CPU over the full index and about 5 seconds of generation on the GPU.

---

## Architecture

![Pipeline](media/pipeline.svg)

### 1 · Text that keeps its structure

Rulings arrive as PDF with native text. A plain text dump mixes the body with dozens of footnotes, which break sentences in half and pollute the search. The extractor reads each character's font size and keeps footnotes apart: in these rulings the body is set at 11–14 pt and the notes at 5.5–8.5 pt.

### 2 · Each ruling, cut into its legal sections

A Mexican amparo ruling follows a fixed legal structure: background, the acts being challenged, whether they exist, admissibility, the merits and the operative part. The segmenter recognises those sections, so a search can look only where a judge reasons (admissibility, merits) and skip the boilerplate. Checked against the official outcome recorded for each case, the segmentation agrees in **99 %** of rulings, including **786 of 791** in a court whose rulings it had never seen.

### 3 · Hybrid retrieval

Every section is split into passages and indexed twice: by keywords (**BM25**, with Spanish stemming) and by meaning (**bge-m3** dense embeddings). The two rankings are merged with reciprocal rank fusion, and passages repeated across many rulings (standard formulas, transcribed precedents) are left out of the results so they do not crowd out the reasoning of each case.

![Retrieval comparison](media/retrieval.png)

Three retrievers were compared before choosing. The hybrid with bge-m3 won on both measures (nDCG@10 0.89, precision@10 0.83) and became the default.

### 4 · Answers from a local model, with citations checked

The retrieved passages, each labelled with its court, case and page, go to **Qwen3.5-9B** running locally through llama.cpp. The model is instructed to answer only from those passages and to back every claim with a short literal quote. Then every quote is checked against the text of its ruling:

- found word for word → **literal**;
- a near miss (≥ 90 % match, usually punctuation) → **repaired** to the exact text of the ruling;
- anything else → treated as a paraphrase and not shown as a citation.

### 5 · Argument cards

For deeper reading, the same local model fills a fixed schema for each ruling: the subject, each admissibility ground and how it was resolved, each argument on the merits, the outcome, and the literal passage behind each entry. **1,161 rulings** have been summarised this way. The model was chosen by running three candidates on the same rulings:

| Model (local, quantised) | Admissibility grounds found | Outcome correct | Speed |
|---|---|---|---|
| **Qwen3.5-9B** (Q6_K) | 6/6 and 3/3 | 2/2 | ~57 tokens/s |
| Gemma 4 26B-A4B (q4_0) | 5/6 and 3/3 | 2/2 | ~41 tokens/s |
| gpt-oss-20b (MXFP4) | almost none | 0/2 | — |

### 6 · Consistency checks

Because every ruling is split into reasoning and operative part, the two can be compared automatically. Across 656 rulings of three courts with a detectable conclusion, the check flagged **2** in which the reasoning concludes one way and the decision goes the other.

---

## Design choices

- **Structure first.** Text extraction keeps footnotes apart by font size; each ruling is segmented into its legal sections (background, admissibility, merits, outcome).
- **Hybrid retrieval.** Keyword search (BM25) and dense embeddings, compared side by side on a hand-labelled question set before choosing.
- **Argument cards.** A local LLM fills a fixed schema per ruling (claims, arguments, outcome), checked against hand-written gold cards.
- **Answers cite, never paraphrase.** Every answer points to the literal passage and ruling it comes from.
- **Consistency checks for free.** Comparing each ruling's reasoning with its operative part flagged 2 of 656 rulings whose reasoning concludes one way and whose decision goes the other.

## Results

| | |
|---|---|
| Indexed passages | **364,521**, from ten district courts |
| Rulings summarised into argument cards | **1,161** |
| Segmentation vs official outcome | **99 %** |
| Retrieval, hybrid with bge-m3 | nDCG@10 **0.89** · precision@10 **0.83** |
| Inconsistent rulings flagged | **2 of 656** |
| Where it runs | **100 % local**: one desktop GPU (16 GB), no external API |

---

## Stack

Python · PyMuPDF · BM25 (bm25s, Snowball stemmer) · bge-m3 (sentence-transformers) · llama.cpp (Vulkan) · Qwen3.5-9B · rapidfuzz · pandas · AMD Radeon GPU.

## About this repository

This is a showcase: it documents what the system does and how well it does it. The source code, the corpus and the collection process are not published. The rulings quoted here are public versions issued by the courts, which already redact personal data. The dataset can be shared on request for research purposes.

© 2026 Miguel A. Castro · [mtorreslanda.com](https://mtorreslanda.com)
