# Progetto Green Pass — Reti dei Calcolatori

Servizio distribuito client-server/peer-to-peer sviluppato in **C** per la simulazione della gestione, verifica, invalidazione e ripristino del Green Pass tramite **Socket TCP** e **multithreading (`pthread`)**.

Progetto realizzato per l'esame di **Reti dei Calcolatori** (A.A. 2021/2022) presso l'**Università degli Studi di Napoli "Parthenope"**.
* **Studente:** Alfredo Scognamiglio (Matr. `0124001647`)
* **Docenti:** Alessio Ferone, Aniello Castiglione

---

## 📖 Descrizione del progetto

Il sistema simula il ciclo di vita di un Green Pass attraverso diverse entità che comunicano in rete:
1. Un utente (**Client**), dopo la vaccinazione, si collega a un **Centro Vaccinale** comunicando il codice della propria tessera sanitaria.
2. Il **Centro Vaccinale** inoltra al **ServerV** il codice della tessera sanitaria e il periodo di validità del Green Pass.
3. Un **ClientS** può verificare la validità di un Green Pass inviando il codice della tessera sanitaria al **ServerG**, che a sua volta interroga il **ServerV**.
4. Un **ClientT** può invalidare o ripristinare un Green Pass comunicando al **ServerG** (e quindi al **ServerV**) il contagio o la guarigione del cittadino tramite il codice della tessera sanitaria.

---

## 🏗️ Architettura e Protocollo

Il progetto utilizza un modello ibrido **Client-Server / Peer-to-Peer** basato su **Socket TCP** e libreria **`pthread`** per la gestione concorrente delle connessioni.

```text
[ Client ] <---> [ CentroVaccinale ] <---> [ ServerV ] <---> [ ServerG ] <---> [ ClientS / ClientT ]
                     (Peer)                  (Server/DB)        (Peer)
```

### Entità e Porte utilizzate
| Entità | Ruolo | Porta | Descrizione |
| :--- | :--- | :---: | :--- |
| **`ServerV`** | Server / DB | `8081` | Gestisce le strutture dati degli utenti, elabora tutte le richieste provenienti da `CentroVaccinale` e `ServerG`, e coordina le risposte. |
| **`CentroVaccinale`** | Peer | `8080` / `8081` | Riceve il codice tessera dal `Client` (`8080`) e lo invia al `ServerV` (`8081`) insieme al periodo di validità. |
| **`ServerG`** | Peer | `8082` / `8081` | Fa da tramite tra `ClientS`/`ClientT` (`8082`) e il `ServerV` (`8081`). |
| **`Client`** | Client | `8080` | Permette all'utente di inserire il codice della propria tessera sanitaria presso un `CentroVaccinale`. |
| **`ClientS`** | Client | `8082` | Verifica se un Green Pass è valido o meno inviando la richiesta a `ServerG`. |
| **`ClientT`** | Client | `8082` | Invalida o ripristina la validità di un Green Pass già registrato sul `ServerV`. |

*Nota sul protocollo applicativo:* prima di ogni scambio dati, le entità inviano un buffer contenente la propria identità (es. `"CentroVaccinale"`, `"ServerG"`) tramite `strcpy`, consentendo al `ServerV` di riconoscerle con `strcmp` e gestire correttamente la comunicazione.

---

## ⚙️ Compilazione

Ogni modulo dispone di un proprio `Makefile`. Aprire il terminale nella rispettiva cartella ed eseguire `make`:

```bash
# 1. ServerV
cd ServerV && make

# 2. CentroVaccinale
cd CentroVaccinale && make

# 3. Client
cd Client && make

# 4. ServerG
cd ServerG && make

# 5. ClientS
cd ClientS && make

# 6. ClientT
cd ClientT && make
```

---

## 🚀 Esecuzione

Per un corretto funzionamento, avviare le entità seguendo questo ordine (ciascuna in un terminale separato):

1. **Avviare `ServerV`:**
   ```bash
   cd ServerV && ./serverV
   ```
2. **Avviare `CentroVaccinale`:**
   ```bash
   cd CentroVaccinale && ./centro_vaccinale
   ```
3. **Avviare `Client`** (per registrare una vaccinazione):
   ```bash
   cd Client && ./client
   ```
4. **Avviare `ServerG`:**
   ```bash
   cd ServerG && ./serverG
   ```
5. **Avviare `ClientS` e/o `ClientT`:**
   ```bash
   cd ClientS && ./clientS
   cd ClientT && ./clientT
   ```

---

## 🛠️ Tecnologie utilizzate
* **Linguaggio:** C
* **Networking:** POSIX Socket TCP
* **Concorrenza:** `pthread`
* **Build tool:** `gcc`, `make`