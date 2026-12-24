# 🔎 Agente AI per Audit e Gestione del Rischio

Prototipo in Python di un **agente AI conversazionale** che fa da primo livello di lettura della documentazione finanziaria: **estrae i KPI, rileva anomalie e incoerenze, simula scenari di rischio e risponde alle domande dell'analista citando le fonti**. È costruito con LlamaIndex per l'indicizzazione, LangChain per l'agente, `gpt-4.1-mini` come modello e una dashboard Gradio.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/FilloFerro05/agente-ai-audit-rischio/blob/main/src/Progetto_Agente_AI_Gestione_Rischio_e_Audit_Interattivo.ipynb)

---

## Il problema

Gli analisti di una società di consulenza leggono ogni settimana centinaia di pagine tra bilanci, relazioni di revisione, memo di credito e verbali dei comitati rischi. È un lavoro prezioso ma lento, e nelle revisioni a campione emergono con regolarità **omissioni, incoerenze tra documenti e passaggi ambigui** che nessuno aveva notato.

Questo prototipo verifica se un agente AI può fare la prima lettura di questi documenti, e soprattutto **quanto ci si può fidare delle sue segnalazioni** e dove serve sempre l'occhio dell'analista.

> Per motivi di riservatezza non si usano documenti reali: il notebook genera un **corpus fittizio ma realistico** di una società industriale italiana, con 10 criticità inserite apposta e una ground truth separata, così i test sono replicabili da chiunque.

## Come funziona

1. **Corpus**: 5 documenti in Markdown (bilancio 2024, memo di credito, relazione di revisione, verbale del Comitato Rischi, note integrative) e una ground truth con le 10 criticità attese, salvata a parte e mai indicizzata.
2. **Chunking**: `MarkdownNodeParser` + `SentenceSplitter` (700 token, overlap 80), confrontato con un `SentenceSplitter` a lunghezza fissa (200 token). Ogni chunk ha un ID leggibile (`BIL-04`, `REV-03`, …).
3. **Indice e retrieval**: `VectorStoreIndex` di LlamaIndex con embedding multilingue locali (`paraphrase-multilingual-MiniLM-L12-v2`), top-5.
4. **Estrazione strutturata**: l'LLM estrae da ogni documento i valori finanziari (ricavi, EBITDA, cassa, debito, Debt/EBITDA dichiarato, covenant) in uno schema **Pydantic**. L'accuratezza dell'estrazione viene verificata con valori di riferimento.
5. **KPI e anomalie**: **Python** calcola i KPI, confronta i valori tra documenti, ricalcola i rapporti dichiarati e applica soglie; l'**LLM** segnala omissioni e ambiguità citando il chunk e una frase del testo, che viene verificata.
6. **Simulatore di scenari**: formule deterministiche su ricavi, margine, debito, cassa e tassi, con verifica dei covenant e livello di rischio.
7. **Agente**: agente LangChain con tre strumenti (ricerca nei documenti, finding di audit, simulatore). Cita le fonti con il formato `[file | chunk_id]` e ogni citazione viene **controllata automaticamente**.
8. **Valutazione**: retrieval (Hit@5, Recall@5, MRR) per entrambe le strategie di chunking, anomalie contro la ground truth (precision, recall, F1), agente su 6 domande di prova.
9. **Dashboard Gradio**: KPI, punti di attenzione, simulatore, chat con l'agente e metriche.

### Perché LlamaIndex e LangChain insieme

LlamaIndex gestisce bene la parte documentale (parsing della struttura Markdown, chunking, indice vettoriale), mentre LangChain gestisce l'agente, gli strumenti e lo structured output. Il modello LangChain viene passato a LlamaIndex tramite un adapter, quindi si sostituisce in un solo punto.

### Calcoli in Python, non nell'LLM

KPI, rapporti, covenant e scenari sono calcolati in Python: risultati precisi, ripetibili e verificabili. L'LLM estrae i valori, interpreta i documenti e risponde alle domande, ma non fa i conti.

## Risultati

Il notebook mostra i risultati di ogni esecuzione in tabelle dedicate; le metriche principali sono anche nella scheda **Valutazione** della dashboard.

- **Scenari**: con i valori del bilancio il Debt/EBITDA è 3,0x, esattamente sul limite del covenant (rispettato, ma senza margine). Nello scenario avverso predefinito (ricavi -10%, margine -2 punti, cassa -2 milioni, tassi +1 punto) sale a 4,0x e il covenant non è più rispettato.
- **Anomalie**: ogni criticità della ground truth risulta rilevata solo se il sistema la trova davvero. Le segnalazioni che non corrispondono a nessuna criticità attesa vengono mostrate a parte, perché non sono per forza errori.
- **Affidabilità**: le incoerenze numeriche e gli errori di calcolo sono le segnalazioni più affidabili (confronto in Python); le criticità qualitative dipendono dall'LLM e vanno sempre lette dall'analista.

## Stack

- **Python**
- **LlamaIndex** (`llama-index`, `llama-index-embeddings-huggingface`, `llama-index-llms-langchain`)
- **LangChain** (`langchain`, `langchain-openai`)
- **OpenAI**: `gpt-4.1-mini`
- **Sentence Transformers**: `paraphrase-multilingual-MiniLM-L12-v2`
- **Pydantic** per lo structured output e la validazione
- **Gradio** e **Plotly** per la dashboard
- **pandas**, **NumPy**

## Struttura

```text
agente-ai-audit-rischio/
├── src/
│   └── Progetto_Agente_AI_Gestione_Rischio_e_Audit_Interattivo.ipynb   # notebook del progetto
├── docs/
│   ├── DOCUMENTAZIONE_TECNICA.md   # architettura, scelte, valutazione e limiti
│   └── GUIDA_CONFIGURAZIONE.md     # come eseguire il progetto su Colab o in locale
├── .gitignore
├── README.md
└── requirements.txt
```

## Come avviarlo

### Su Google Colab (consigliato)

1. Clicca sul pulsante **Open in Colab** in alto.
2. Nella barra laterale di Colab apri **Secrets** (icona a forma di chiave), aggiungi `OPENAI_API_KEY` e attiva l'accesso per il notebook. In alternativa il notebook chiede la chiave con un campo nascosto.
3. Esegui tutte le celle con **Runtime → Esegui tutto**.
4. L'ultima cella avvia la dashboard Gradio e mostra un link per aprirla.

### In locale

```bash
git clone https://github.com/FilloFerro05/agente-ai-audit-rischio.git
cd agente-ai-audit-rischio
pip install -r requirements.txt
jupyter notebook src/Progetto_Agente_AI_Gestione_Rischio_e_Audit_Interattivo.ipynb
```

In locale va modificata la cartella `PROJECT_DIR` nella sezione 1 del notebook (vedi la guida di configurazione).

## Documentazione

- [Documentazione tecnica](docs/DOCUMENTAZIONE_TECNICA.md): architettura, motivazioni delle scelte, valutazione e limiti.
- [Guida alla configurazione](docs/GUIDA_CONFIGURAZIONE.md): requisiti, API key, esecuzione su Colab e in locale, come cambiare modello.

## Limiti noti

- Il corpus è **sintetico e piccolo** (5 documenti brevi): i risultati verificano il funzionamento, non stimano le prestazioni su documentazione reale.
- I **criteri di valutazione** (parole chiave della ground truth, domande di test) sono stati scritti conoscendo le criticità inserite.
- Le **criticità qualitative** dipendono dall'LLM, che può ometterne alcune o segnalarne altre poco rilevanti.
- Il controllo delle citazioni verifica che il chunk citato esista e sia stato recuperato, **non che ogni frase sia supportata** dal testo.
- Il **simulatore** è statico: non considera imposte, effetti di secondo ordine né azioni del management.
- I documenti sono in Markdown: PDF scansionati e tabelle complesse richiederebbero OCR e parsing dedicati.

---

Progetto realizzato da **Filippo** · GitHub: [@FilloFerro05](https://github.com/FilloFerro05)
