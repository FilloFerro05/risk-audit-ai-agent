# Documentazione tecnica

Questo documento descrive l'architettura del prototipo, le motivazioni delle scelte, come è stata impostata la valutazione e quali sono i limiti. Il codice completo è nel notebook [`src/Progetto_Agente_AI_Gestione_Rischio_e_Audit_Interattivo.ipynb`](../src/Progetto_Agente_AI_Gestione_Rischio_e_Audit_Interattivo.ipynb).

## 1. Obiettivo

Costruire un prototipo di agente AI conversazionale che faccia da primo livello di lettura della documentazione finanziaria e che sappia:

1. **leggere e strutturare i documenti**, estraendo i KPI e segnalando anomalie, dati mancanti e dichiarazioni incoerenti;
2. **simulare scenari di rischio**, mostrando come cambiano gli indicatori al variare delle ipotesi economiche;
3. **rispondere in modo interattivo** alle domande dell'analista, citando i passaggi su cui si basa e suggerendo verifiche.

Sopra c'è una dashboard di monitoraggio. L'obiettivo non è un sistema pronto per la produzione, ma capire **quanto ci si può fidare delle segnalazioni** e dove serve l'analista.

## 2. Architettura

```text
corpus Markdown ─► LlamaIndex (parsing + chunking) ─► VectorStoreIndex
       │                                                   │
       ▼                                                   ▼
estrazione strutturata (LLM) ─► KPI e anomalie (Python + LLM)   retrieval
       │                                │                       │
       ▼                                ▼                       ▼
simulatore di scenari ──────► agente LangChain (3 strumenti) ◄──┘
                                        │
                                        ▼
                              dashboard Gradio + valutazione
```

## 3. Corpus e ground truth

Il notebook genera 5 documenti fittizi di "Alpina Components S.p.A.", produttore italiano di componenti industriali:

| File | Tipo | Prefisso chunk |
|---|---|---|
| `01_bilancio_2024.md` | Bilancio consolidato sintetico | `BIL` |
| `02_memo_credito_2025.md` | Memo di credito per il rinnovo delle linee | `MEMO` |
| `03_relazione_revisione.md` | Relazione di revisione con rilievi | `REV` |
| `04_verbale_comitato_rischi.md` | Verbale del Comitato Rischi | `VERB` |
| `05_note_integrative.md` | Note integrative selezionate | `NOTE` |

Nel corpus sono inserite 10 criticità, elencate nel file `ground_truth.json`:

| ID | Categoria | Criticità |
|---|---|---|
| A01 | incoerenza | Ricavi 2024: 125,0 milioni nel bilancio, 128,0 nel memo |
| A02 | incoerenza | EBITDA 2024: 15,0 milioni nel bilancio, 17,0 nel memo |
| A03 | incoerenza | Cassa: 8,0 milioni nel bilancio, 6,5 nel verbale |
| A04 | errore di calcolo | Debt/EBITDA dichiarato 2,7x, ma 45/15 = 3,0x |
| A05 | omissione | Dettaglio insufficiente sulla recuperabilità dei crediti scaduti |
| A06 | concentrazione | Un cliente vale il 24% dei ricavi e manca un piano formalizzato |
| A07 | audit | Possibile errore di cut-off sui ricavi per 2,4 milioni |
| A08 | ambiguità | Contenzioso ambientale definito non materiale ma non quantificato |
| A09 | liquidità | Nello scenario avverso la cassa scende a 3,7 milioni, sotto il covenant |
| A10 | dato mancante | Emissioni Scope 3 non disponibili |

La ground truth è salvata fuori dalla cartella del corpus, quindi **non viene indicizzata** e non viene mai letta dal codice che rileva le anomalie: serve solo per la valutazione. Ogni criticità ha alcune `keywords` e, per quelle numeriche, le `match_categories` usate per abbinarla alle segnalazioni del sistema.

Il file `company_facts.json` contiene i valori di riferimento del bilancio, compilati a mano. **Non viene usato per i calcoli**: serve solo a verificare l'accuratezza dell'estrazione automatica.

## 4. Chunking e indice

### Strategie confrontate

| Strategia | Come divide il testo | Uso |
|---|---|---|
| **A - strutturale** | `MarkdownNodeParser` per sezione, poi `SentenceSplitter` (700 token, overlap 80) per le sezioni lunghe | Strategia del prototipo |
| **B - lunghezza fissa** | Solo `SentenceSplitter` (200 token, overlap 30), ignorando i titoli | Solo per il confronto |

La strategia A produce chunk che corrispondono alle sezioni dei documenti: un chunk contiene, per esempio, l'intera tabella del conto economico o tutta la sezione "Liquidità" del verbale. Le citazioni sono quindi facili da leggere per l'analista. Il suo limite è che produce anche chunk molto corti, che contengono solo il titolo del documento: il notebook li conta nella colonna `chunk_sotto_60_caratteri`. La strategia B evita questo problema, ma può spezzare una sezione a metà. Le due strategie sono confrontate sulla stessa valutazione del retrieval (sezione 8 del notebook).

### Identificativi leggibili

L'ID casuale di LlamaIndex viene sostituito con un ID composto dal prefisso del documento e da un numero (`BIL-04`, `REV-03`). Nella prima versione l'agente doveva citare un UUID e lo ometteva; ora l'ID è breve e verificabile.

### Embedding e retrieval

- Embedding locali multilingue: `sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2`. Non servono API key e funzionano bene sull'italiano.
- `VectorStoreIndex` di LlamaIndex, salvato su disco, con retrieval dei 5 passaggi più simili.
- La funzione `retrieve_with_sources` esegue solo retrieval, senza generare risposte, così il retriever si valuta separatamente dal modello.

## 5. Estrazione strutturata

Per ogni documento l'LLM compila lo schema Pydantic `FinancialFigures`: ricavi 2024 e 2023, EBITDA, cassa, debito, attività e passività correnti, patrimonio netto, oneri finanziari, crediti netti e scaduti, quote dei principali clienti, **Debt/EBITDA dichiarato** e limiti dei covenant. Tutti i campi sono opzionali: se un documento non riporta un valore, il modello restituisce `null`.

Il prompt vieta di calcolare, stimare o correggere: il modello deve solo riportare i valori scritti nel testo.

I dati per i calcoli (`facts`) si costruiscono dai valori estratti: il bilancio è la fonte principale e gli altri documenti completano quello che il bilancio non riporta (per esempio la concentrazione dei clienti, presente solo nel memo). Una tabella mostra la fonte di ogni valore e il confronto con `company_facts.json`.

## 6. KPI e rilevamento delle anomalie

### KPI

Calcolati in Python sui valori estratti: ricavi, EBITDA, margine EBITDA, crescita dei ricavi, Debt/EBITDA, Net debt/EBITDA, current ratio, interest coverage, quota dei crediti scaduti, concentrazione sul primo cliente.

### Anomalie rilevate in Python (`build_deterministic_findings`)

| Controllo | Come funziona |
|---|---|
| Incoerenze tra documenti | Per ricavi, EBITDA, cassa, debito e crediti: se due documenti riportano valori diversi oltre una tolleranza di 0,05 milioni |
| Errori di calcolo | Il Debt/EBITDA dichiarato viene confrontato con quello ricalcolato sui dati di bilancio |
| Covenant | Stessa funzione `debt_covenant_status` usata anche dal simulatore: "non superiore a 3,0x" significa che 3,0x è rispettato, ma senza margine |
| Concentrazione clienti | Soglia di attenzione: primo cliente oltre il 20% dei ricavi |
| Crediti scaduti | Soglia di attenzione: scaduti oltre 90 giorni sopra il 15% dei crediti netti |

### Anomalie rilevate dall'LLM (`detect_document_issues`)

L'LLM legge ogni documento, diviso nei suoi chunk, e restituisce fino a 5 criticità qualitative (omissioni, ambiguità, rischi indicati dal documento, azioni senza responsabile o data). Per ogni criticità deve indicare i `chunk_id` e copiare una frase esatta del testo. Il codice verifica che i chunk citati esistano in quel documento e che la frase sia davvero presente; in caso contrario la segnalazione viene marcata `verificato = False`.

Tutte le segnalazioni ricevono un ID progressivo (`F01`, `F02`, …) e il metodo con cui sono state trovate (`python` o `llm`).

## 7. Simulatore di scenari

`RiskScenario` (Pydantic) valida gli input: variazione dei ricavi, del margine EBITDA, del debito, della cassa e dei tassi. `simulate_risk` applica formule trasparenti e dichiara le sue assunzioni:

1. il nuovo EBITDA è il fatturato simulato per il margine di base modificato;
2. gli oneri finanziari aumentano della variazione di tasso applicata al debito simulato;
3. non vengono simulati imposte, ammortamenti, effetti di secondo ordine o azioni del management.

L'output riporta KPI simulati, esito dei covenant, margine sul covenant Debt/EBITDA e livello di rischio (BASSO, MEDIO, ALTO, CRITICO).

## 8. Agente

Agente LangChain (`create_agent`) con tre strumenti:

| Strumento | Funzione |
|---|---|
| `search_financial_documents` | Cerca nei documenti con LlamaIndex e restituisce i passaggi con il loro `chunk_id` |
| `get_audit_findings` | Restituisce i finding filtrati per categoria e severità |
| `simulate_risk_scenario` | Esegue il simulatore con le ipotesi indicate dall'utente |

Il system prompt impone di:
- basare le affermazioni solo sui passaggi recuperati;
- citare con `[nome_file | chunk_id]` o `[finding F03]`;
- distinguere fatto documentale, calcolo deterministico e interpretazione;
- usare il simulatore invece di fare calcoli;
- dichiarare quando le fonti non bastano per rispondere.

`run_agent` restituisce, oltre alla risposta, gli strumenti usati e il loro output. `check_citations` confronta le citazioni della risposta con i chunk e i finding effettivamente restituiti: qualsiasi citazione non restituita, o un'etichetta come `SOURCE_7`, risulta non valida.

## 9. Valutazione

### Retrieval

9 domande con i documenti attesi, valutate su entrambe le strategie di chunking:

- **Hit@5**: almeno un documento atteso tra i primi 5 risultati;
- **Recall@5**: quota dei documenti attesi recuperati;
- **MRR**: posizione media del primo documento corretto.

### Anomalie

Ogni criticità della ground truth risulta rilevata se almeno una segnalazione del sistema contiene una delle sue parole chiave (e, per le criticità numeriche, ha la categoria prevista).

- **Recall**: quota delle 10 criticità attese che il sistema ha rilevato.
- **Precision**: quota delle segnalazioni che corrisponde a una criticità attesa.

Le segnalazioni che non corrispondono a nessuna criticità sono mostrate a parte: possono essere osservazioni corrette non previste dalla ground truth, quindi una precision sotto il 100% non indica per forza degli errori.

Nella prima versione 7 finding su 10 erano scritti nel codice con gli stessi ID della ground truth, quindi il confronto restituiva sempre 100%. Ora gli ID sono indipendenti e il risultato dipende da quello che il sistema trova davvero.

### Agente

6 domande di prova. Per ognuna si controlla:

| Controllo | Significato |
|---|---|
| `strumento_corretto` | L'agente ha usato almeno uno degli strumenti attesi |
| `contenuto_atteso` | La risposta contiene le informazioni chiave (per esempio 2,7 e 3,0 per il Debt/EBITDA) |
| `citazioni_valide` | Tutte le citazioni corrispondono a chunk o finding restituiti |

Una domanda chiede un'informazione assente dai documenti (il rating Moody's): l'agente deve dichiarare che le fonti non bastano, senza inventare.

## 10. Quanto ci si può fidare

| Segnalazione | Affidabilità | Perché |
|---|---|---|
| Incoerenze numeriche ed errori di calcolo | Alta | Il confronto è deterministico; l'unico punto debole è l'estrazione, che viene verificata |
| Superamento delle soglie | Alta | Regole esplicite e configurabili |
| Criticità qualitative dell'LLM | Media | Utili come lista di controllo, ma il modello può ometterne o aggiungerne |
| Risposte dell'agente | Media | Le citazioni sono verificate, ma non il supporto di ogni singola frase |
| Scenari | Alta sul calcolo, limitata sul modello | Formule corrette ma statiche |

## 11. Limiti

1. Corpus sintetico di 5 documenti brevi: i risultati verificano il funzionamento, non stimano le prestazioni reali.
2. Parole chiave della ground truth e domande di test scritte conoscendo le criticità.
3. Valutazione dell'agente su sole 6 domande.
4. Il controllo delle citazioni non verifica che ogni frase sia supportata dal passaggio citato.
5. L'abbinamento con la ground truth per parole chiave può dare falsi abbinamenti o mancarne alcuni.
6. Simulatore statico, senza imposte, effetti di secondo ordine o azioni del management.
7. Solo documenti Markdown: PDF scansionati e tabelle complesse richiederebbero OCR e parsing dedicati.
8. L'indice locale non gestisce utenti e permessi per cliente.

## 12. Possibili sviluppi

- Corpus più ampio, con PDF reali anonimizzati e documenti più lunghi.
- Ground truth e domande annotate da analisti esperti.
- Un modello giudice per verificare che ogni frase della risposta sia supportata dalla fonte citata.
- Estrazione di più periodi e confronto tra esercizi.
- Simulatore multi-periodo con flussi di cassa mensili.
- Vector database con controllo degli accessi per cliente.
