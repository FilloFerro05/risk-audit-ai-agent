# Guida alla configurazione

Questa guida spiega come eseguire il progetto su Google Colab o in locale e come cambiare i parametri principali.

## Requisiti

- Una **API key di OpenAI** con credito disponibile. Il notebook usa `gpt-4.1-mini` per l'estrazione, il rilevamento delle anomalie e l'agente.
- Gli embedding sono **locali** (`paraphrase-multilingual-MiniLM-L12-v2`): non richiedono API key, ma alla prima esecuzione il modello viene scaricato da Hugging Face.
- Per l'esecuzione locale: **Python 3.10 o superiore** e Jupyter.

## Opzione 1 - Google Colab (consigliata)

1. Apri il notebook con il pulsante **Open in Colab** nel [README](../README.md).
2. Configura la API key in uno dei due modi:
   - **Secrets di Colab** (consigliato): nella barra laterale clicca l'icona a forma di chiave, aggiungi un secret chiamato `OPENAI_API_KEY`, incolla la chiave e attiva l'accesso per il notebook;
   - **inserimento manuale**: se il secret non è configurato, la cella della sezione 1 chiede la chiave in un campo nascosto.
3. Esegui tutte le celle con **Runtime → Esegui tutto**.
4. L'ultima cella avvia la dashboard Gradio: compare un link pubblico temporaneo (`share=True`) per aprirla in una nuova scheda.

La chiave non viene mai salvata nel notebook.

## Opzione 2 - In locale

```bash
git clone https://github.com/FilloFerro05/agente-ai-audit-rischio.git
cd agente-ai-audit-rischio

# ambiente virtuale (consigliato)
python -m venv .venv
# Windows
.venv\Scripts\activate
# macOS / Linux
source .venv/bin/activate

pip install -r requirements.txt
```

Imposta la API key come variabile d'ambiente, così il notebook non la chiede:

```bash
# Windows (PowerShell)
$env:OPENAI_API_KEY="la-tua-chiave"
# macOS / Linux
export OPENAI_API_KEY="la-tua-chiave"
```

Prima di eseguire il notebook, nella sezione 1 cambia la cartella di lavoro, che di default punta alla cartella `/content` di Colab:

```python
PROJECT_DIR = Path("ai_audit_prototype")
```

Poi avvia Jupyter:

```bash
jupyter notebook src/Progetto_Agente_AI_Gestione_Rischio_e_Audit_Interattivo.ipynb
```

Puoi saltare la prima cella (`!pip install ...`), perché le librerie sono già installate da `requirements.txt`. In locale la dashboard si apre anche all'indirizzo `http://127.0.0.1:7860`; se non vuoi creare un link pubblico, nell'ultima cella usa `demo.launch(share=False)`.

## Parametri principali

| Parametro | Dove | Valore | Effetto |
|---|---|---|---|
| `OPENAI_MODEL` | Sezione 1 | `gpt-4.1-mini` | Modello usato per estrazione, anomalie e agente (si può impostare anche come variabile d'ambiente) |
| `temperature` | Sezione 4 | `0` | Risposte il più possibile stabili |
| Modello di embedding | Sezione 4 | `paraphrase-multilingual-MiniLM-L12-v2` | Trasforma testi e domande in vettori |
| `chunk_size` / `chunk_overlap` | Sezione 3 | `700` / `80` | Dimensione dei chunk della strategia A |
| `similarity_top_k` | Sezione 4 | `5` | Passaggi recuperati per ogni domanda |
| `tolerance` | Sezione 5 | `0,05` | Differenza minima, in milioni, per segnalare un'incoerenza |
| Soglie | Sezione 5 | 20% e 15% | Concentrazione sul primo cliente e quota dei crediti scaduti |

## Cambiare modello

Il modello è definito in un solo punto. Per usare un altro modello OpenAI basta impostare `OPENAI_MODEL` (deve supportare tool calling e structured output). Per un altro provider, installa il pacchetto e sostituisci `ChatOpenAI` nella sezione 4. Esempio con Anthropic:

```python
# pip install langchain-anthropic
from langchain_anthropic import ChatAnthropic

langchain_llm = ChatAnthropic(model="nome-del-modello", temperature=0)
```

L'adapter `LangChainLLM` passa automaticamente lo stesso modello a LlamaIndex, quindi il resto della pipeline non cambia.

## File prodotti

Il notebook crea la cartella `ai_audit_prototype/` con:

| Percorso | Contenuto |
|---|---|
| `data/corpus/` | I 5 documenti fittizi |
| `data/config/company_facts.json` | Valori di riferimento per verificare l'estrazione |
| `data/config/ground_truth.json` | Le 10 criticità attese (non indicizzate) |
| `storage/llama_index/` | Indice della strategia di chunking A |
| `storage/llama_index_fixed/` | Indice della strategia B, usato solo per il confronto |
| `outputs/chunk_inventory.csv` | Elenco dei chunk |
| `outputs/audit_findings.csv` | Tutte le segnalazioni, con metodo e verifica |
| `outputs/agent_evaluation.csv` | Risultati delle domande di test all'agente |

Questi file vengono rigenerati a ogni esecuzione, quindi sono esclusi da Git tramite `.gitignore`.

## Problemi comuni

| Problema | Soluzione |
|---|---|
| `AuthenticationError` | La API key è errata o scaduta: generane una nuova dalla dashboard di OpenAI |
| `RateLimitError` o `insufficient_quota` | Credito esaurito o troppe richieste: controlla il piano OpenAI e riprova |
| `Nessun documento riporta il valore richiesto` | L'estrazione non ha trovato un valore necessario: riesegui la cella dell'estrazione |
| Errori di versione dopo `pip install` | Su Colab riavvia la sessione (**Runtime → Riavvia sessione**) ed esegui di nuovo tutte le celle |
| Permesso negato su `/content` in locale | Cambia `PROJECT_DIR` come indicato sopra |
