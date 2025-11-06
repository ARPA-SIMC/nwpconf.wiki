# nwpconf e nwprun

## nwpconf

Nwpconf è nato come sistema per la gestione di configurazioni di procedure operative per modelli meteo e poi si è espanso per gestire buona parte delle macro-funzioni richieste in queste catene operative (tempi e tempificazione, archiviazione, calcolo parallelo, etc.).

Le principali funzionalità di nwpconf, racchiuse in funzioni di shell raggruppate in moduli omogenei, sono le seguenti:

 * Gestione gerarchica di file di configurazione e altri file/template specifici [per ciascuna procedura](https://github.com/ARPA-SIMC/nwprun/tree/master/conf/prod/cosmo_2I/fcens) ed eventualmente anche specifici [per membro](https://github.com/ARPA-SIMC/nwprun/tree/master/conf/prod/cosmo_2I/fcens):

 * Gestione di date e ore UTC, **gestione di reference time e forecast time per accesso a boundary condition asincrone con sfasamento arbitrario**.

 * Gestione di cicli di attesa relativi e assoluti

 * Gestione di archiviazione ed estrazione dati in input/output a simulazioni (arkimet, mars)

 * Postprocessing specifici

 * Implementazione specifica per determinati modelli (es. cosmo, moloch, icon) di funzioni generiche, in modo da rendere universali alcune delle funzioni di altri moduli

 * Funzioni per siti specifici (HPC Cineca o Arpae, cloud Cineca)

## nwprun

Nwprun contiene l'implementazione concreta di varie catene o procedure operative basate su nwpconf, (e ecflow e slurm (inizialmente pbs)) compresa la relativa configurazione.

### nwprun/conf

Contiene la configurazione di tutte le catene operative gestite, ad es.:
```
.
|-- conf.sh
|-- cross.dbf
|-- cross.prj
|-- cross.shp
|-- cross.shx
`-- prod
    |-- gts_bufr_get
    |   |-- conf.sh
    |   `-- gts_bufr_get.state
    `-- icon_2I
        |-- ana_inc_0.det
        |-- ana_inc_0.ens
        |-- conf.sh
        |-- icon_master.namelist.in
        |-- iconremap_BC.nml.in
        |-- iconremap_hzero.nml.in
        |-- iconremap_LHN.nml.in
        |-- iconremap_main_BC.nml.in
        |-- iconremap_SST.nml.in
        |-- iconsub_BC.nml.in
        |-- macroaree_abru.grib
        |-- macroaree_basi.grib
...
        |-- macroaree_vdao.grib
        |-- macroaree_vene.grib
        |-- map_file.ana
        |-- map_file.ana_IAU
        |-- map_file.latbc
        |-- map_file.latbc_IAU
        |-- output_nml_chimere
        |-- output_nml_fcens
        |-- output_nml_hzero
        |-- output_nml_iama5
        |-- output_nml_main
        |-- output_nml_mec
        |-- output_nml_mlev
        |-- output_nml_rsd
        |-- output_nml_simc
        |-- template_all2km.grb
        |-- enda
        |   |-- conf.sh
        |   |-- iconremap_IC.nml.in
        |   |-- merge_fields.nl
        |   |-- NAMELIST_EMVORADO.in
        |   |-- namelist_icon.in
        |   |-- namelist_icon_init_mode_3.in
        |   |-- namelist_icon_init_mode_5.in
        |   |-- namelist.interpolate_soil_flake.in
        |   |-- namelist_kenda_cvred.in
        |   |-- namelist_kenda_emvorado.in
        |   |-- namelist_kenda.in
        |   |-- namelist_mec.in
        |   |-- output_nml_iama5.ens
        |   |-- output_nml_rsd.ens
        |   `-- output_nml_sea.ens
        |-- enda_dia
        |   |-- conf.sh
        |   |-- dictionary_checks.csv
        |   |-- dictionary_variables.csv
        |   `-- mail.txt
        |-- fcast
        |   |-- conf.sh
        |   |-- conf.sh.test
        |   |-- iconremap_IC.nml.in
        |   |-- namelist_icon.in
        |   `-- namelist_mec.in
        `-- fcast_cineca_get
            `-- conf.sh
```

### nwprun/ecflow

La cartella `nwprun/ecflow` contiene un modulo python [`nwprun`](https://github.com/ARPA-SIMC/nwprun/blob/master/ecflow/nwprun.py) con le funzioni generiche necessarie a generare gli elementi costituivi delle suite modellistiche nelle loro possibili varianti, oltre a suite di diagnostica e verifica.

I job sono in [`nwprun/ecflow/job`](https://github.com/ARPA-SIMC/nwprun/tree/master/ecflow/job), mentre
[`nwprun/ecflow/include_slurm`](https://github.com/ARPA-SIMC/nwprun/tree/master/ecflow/include_slurm) contiene i file da includere dipendenti
dallo scheduler e più in profondità dipendenti dal sistema HPC.

Punti salienti o originali della definizione delle suite:

#### 3 modalità di avvio delle corse, configurabili in fase di generazione delle suite

 1. continua, esegue in successione tutte le corse nell'intervallo di tempo specificato senza attesa (applicazioni di rianalisi/reforecast)

 2. intermittente, si ferma dopo ogni corse e l'utente può decidere se proseguire settando manualmente a "complete" un task oppure passare ad una data/ora diversa (modalità "case study")

 3. in tempo reale, ogni corsa parte autonomamente trascorso un determinato tempo (fissato nella configurazione della suite) dopo il tempo nominale della suite stessa

```
    family hour_00
      edit TIME '00'
      family check_run
        complete check_run/can_run == complete
        edit ECF_JOB_CMD '%ECF_JOB% 1> %ECF_JOBOUT% 2>&1'
        edit ECF_KILL_CMD 'kill -15 %ECF_RID%'
        edit ECF_STATUS_CMD 'ps --sid %ECF_RID% -f'
        task can_run
          trigger check_run:checked
          event ready
        task check_run
          complete can_run:ready
          event checked
          cron 00:00 23:50 00:10
      endfamily
      family run
        trigger check_run == complete
	...
```

`check_run`, quando decide che la famiglia può partire, esegue semplicemente `ecflow_client --event=checked`, mentre `can_run` esegue `ecflow_client --event=ready`.

#### Gestione dinamica del numero dei membri

Ogni suite è nativamente di ensemble
```
            if eps_memb == -1:
                fname = "control" # control
            elif eps_memb == 0:
                fname = "deterministic" # deterministic
            else:
                fname = "eps_member_"+str(eps_memb)
```
Per evitare di ricaricare la suite al variare del numero di membri
dell'ensemble, in fase di definizione della suite viene definito un
numero massimo di membri, poi il numero effettivo è determinato da una
variabile di configurazione modificabile in maniera dinamica (v. task
`check_memb`). Ovviamente la comparsa di nuovi membri si deve
accompagnare ad un'opportuna inizializzazione dei nuovi membri, specie
nella suite di assimilazione.

#### Gestione degli errori "PST" (Polvere Sotto il Tappeto)

Ogni singolo membro ha un task `wipe_member` che ripulisce i "cocci"
del run fallito per un singolo membro e lo fa apparire completo

```
           family wipe
              edit ECF_JOB_CMD '%ECF_JOB% 1> %ECF_JOBOUT% 2>&1'
              edit ECF_KILL_CMD 'kill -15 %ECF_RID%'
              edit ECF_STATUS_CMD 'ps --sid %ECF_RID% -f'
              task wipe_member
                complete ../model == complete
                trigger ../model == aborted || ../preproc == aborted || ../check_memb == aborted
            endfamily
```
A livello di corsa c'è un secondo task `wipe_run` che si attiva nel
caso di errori nei rimanenti task non specifici per i membri
dell'ensemble, e completa artificialmente la corsa permettendo
l'attivazione della corsa seguente quando sarà il momento.

Tutto ciò maschera errori, ma evita lo stallo della suite nel caso di non
monitoraggio, nei run di ensemble la perdita di un numero limitato di
membri è accettabile e gestita nel postprocessing.

Questo comportamento è disabilitabile dinamicamente impostando nella
configurazione della suite `STOP_ON_FAIL=Y`, in tal caso gli errori
sono fatali e la suite si blocca.

#### Input gestito tramite arkimet

L'input alle suite è fornito in termini di archivio arkimet, sia per i
dati osservati (bufr per le osservazioni in situ e in futuro anche
parte dei dati sat, hdf5/odim per i volumi radar, grib per le
precipitazion da radar) che per le condizioni iniziali e al contorno
(grib).

Questo permette un maggiore livello di astrazione rispetto
all'uso dei file diretti e quindi facilita ad es. l'uso del sistema per fare esperimenti, al
costo di un maggiore overhead di archiviazione e delle prestazioni
instabili di arkimet su fs tipo lustre.


### nwprun/ecflow/script_python3

Contiene gli script per generare la diagnostica quotidiana dell'assimilazione con kenda (statistiche sul numero di osservazioni utilizzate per ogni tipologia ad ogni run orario di kenda), per lo più opera di Thomas.

### nwprun/postproc_eps

Questa cartella contiene una serie di script python per lo più opera di Virgina, che generano i prodotti grafici della previsione di ensemble (plot schematici di vari tipo, per lo più aggregati su aree di allertamento, oltre ad alcune mappe geografiche di ensemble).

Questi grafici al momento sono visibili solo sul sito Infomet di Arpae.

### nwprun/cron

Questa cartella contiene una serie di script per lo più dedicati all'accesso dati e all'importazione in archivio e alla disseminazione dei dati così ottenuti, così come dei dati prodotti dalle suite modellistiche interne.

Gli script sono lanciati via cron, e usano ecflow solo per un monitoraggio passivo, ma potrebbero essere gestiti completamente con ecflow.

#### Accesso ai dati

Gli script per l'accesso ai dati (via rete o locali) si basano su uno script comune [get_common_ng.sh](https://github.com/ARPA-SIMC/nwprun/blob/master/cron/get_common_ng.sh) che definisce il workflow principale comune a tutti (configurazione, logging, avanzamento al run successivo, gestione degli errori) e si limitano a definire una serie di callback (funzioni di shell) per descrivere le specificità di una concreta procedura.

Le procedure di accesso dati, al termine di ogni ciclo di download, popolano una cartella con i dati ottenuti secondo lo schema "configured importer". Lo stesso fanno anche i task di postprocessing delle corse modellistiche.

#### Importazione in archivio e disseminazione

Lo script [threaded_multi_importer.sh](https://github.com/ARPA-SIMC/nwprun/blob/master/cron/threaded_multi_importer.sh), con diverse configurazioni, permette di importare in arkimet, disseminare via filesystem o sincronizzare via rsync su un server remoto i dati prodotti dagli script di importazione dati o dalle suite modellistiche, pescandoli da cartelle che seguono lo schema "configured importer".

#### Cartella che segue lo schema "configured importer"

```
start.sh_______________________
         |reftime=202511060000|
         |format=grib         |
         |signal=icon_eu_dwd  |
         |____________________|
file1.grib
file2.grib
...
filen.grib
end.sh
```

## Per riassumere

Suite modulare ma con un'unica struttura, posso accendere o spegnere i
pezzi rilevanti per ottenere una suite tipo kenda, forecast, ensemble
forecast con frequenza di attivazione arbitraria (nwprun/ecflow) e
posso usarla in varie modalità operative e di test e con vari tipi di IC/BC.

## Grosse mancanze

 * Un ambiente test (desiderabile un ambiente non completamente slegato dall'ambiente operativo, ad es. se voglio solo testare il postprocessing EPS vorrei evitare di girare tutti i membri dell'ensemble)

 * Monitoraggio e diagnostica dell'andamento operativo

