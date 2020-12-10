# Machine learning for satellite imagery, land cover and biodiversity spatio-temporal datasets

2020-09-01, 2020-11-10, 2020-12-10

Gianluca Salogni

## Roadmap

from $\emptyset$ to *progressive learning*...

### IV month - production

- III month unresolved tasks (x...) 
- produzione 1 - continuare con il pacchetto PrismaConvert: 0) testing (vedi test di pacchetti standard - cerca di fare qualcosa di simile), a) aggiungere almeno due esempi con pluto in cartella separata (senza dati in origine); b) attribuire la licenza MIT (verifica la possibilità) e mettere il tuo nome e riferimento come sviluppatore principale nei vari file; c) aggiungere documentazione a tutti i file .jl (se vuoi ora in italiano - poi lo traduco o lo traduciamo insieme); d) verificare le linee guida julia per la pubblicazione: https://github.com/JuliaRegistries/Registrator.jl, https://juliaregistries.github.io/Registrator.jl/stable/webui/#Usage-(For-Package-Maintainers)-1 [https://invenia.github.io/PkgTemplates.jl/stable/user/] (ma per ora non chiediamo registrazione)
- produzione 2 - analisi codice: fare modulo di analisi codice-pacchetto-"programma" con funzionalita AST-CST (da collegare logicamente), dipendenze, variabili, type stability, allocazioni, ecc. (vedi anche: MethodAnalysis.jl, https://github.com/timholy/FlameGraphs.jl, https://discourse.julialang.org/t/disabling-allocations/51028) per salvare il tutto in un grafo, un dict, named tuples, dataframe..., o quanto ti sembra meglio (da spiegarmi)
- produzione 3 - firme spettrali: analisi e riconoscimento firme spettrali "pure" su pixel basandosi su banca dati .txt (suggerimenti, vedere anche le firme identificabili negli intervalli-sottoinsiemi dello spettro intero: intervalli modulabili sia sulla funzione interpolabile dai valori delle bande per pixel, sia sulla sua derivata)


### III month - statistic tasks

- II month unresolved tasks (pulire il codice, minimizzare le dipendenze, preparare il pacchetto HDFEos5.jl e copiarlo su repository github/sfacca a sé stante - possibilità di caricamento tramite git-PKg: ] add https://github.com/sfacca/HDFEos5.jl | Pkg.add("https://github.com/sfacca/HDFEos5.jl")) 
- studio della statistica con julia [cartella dedicata] (https://statisticswithjulia.org/; https://github.com/h-Klok/StatsWithJuliaBook)
- statistiche applicate: riprodurre in julia le funzioni (moduli vari se necessario) e gli esempi (con Pluto.jl) di Applied Hierarchical Modeling in Ecology (https://github.com/mikemeredith/AHM_code; https://github.com/mikemeredith/AHMbook). Obiettivo: scrivere le funzioni in diversi modi per avvantaggiarsi delle funzionalità di julia nel ridurre allocazioni e produrre codice veloce 
- studio Genie app - Genie framework (https://github.com/GenieFramework; https://genieframework.github.io/Genie.jl/dev/guides/Working_With_Genie_Apps.html). ! attenzione a gestire correttamente i comandi da REPL - script, senza fare autonomamente le cartelle in VS Code...
- app Genie per Prisma, con funzionalità base di: autenticazione, file browser - picker - saver, analisi statistica spettrogrammi, grafici, collegamento a dB locale sqlite e a dB spaziale postgres-postgis 13 (12?) [su quest'ultimo lavoriamo insieme] , grafi di dati [prendere spunto anche da Queryverse.jl, DataVoyager, Electron]  
- grafo AST-CST del codice julia e analisi comparativa del pacchetto HDFEos5.jl 


### II month [aggregated but explodable] tasks

- First month unresolved tasks  
- DataFrame.jl + julia academy DataFrame  
- plots and graphs  
- [? StatsKit.jl]  
- Queryverse.jl + Electron  
- matrices, tensors and graphs  
- HDF5.jl  


### First month [aggregated but explodable] tasks
... *not by relevance-logical order*  

- Setup a basic development environment (julia, python, R, VS Code, Docker) + minimal reproducible tutorial
- First steps in julia through julia academy (https://juliaacademy.com/ : a. _introduction to julia_; b. _julia for data science_; **c.** **not this month** [questi sono costituiti da più lezioni segnalare regolarmente dove sei arrivato])
- stage github repository + minimal reproducible tutorial
- [? python, R, C-C++, java from julia]
- tex-latex setup and reporting + minimal reproducible tutorial (https://github.com/sisl/tufte_algorithms_book)
- Prisma satellite specs: ongoing study and information exchange


**Metodo**

0. mailto (fatto salvo quando sei in ufficio) gianluca.salogni@regione.veneto.it: quando inizi, nelle pause pranzo (inizio-fine), quando termini;


1. **ogni mattina**, il primo quarto d'ora, fai una lista di 6 compiti progressivi (vedi sotto) da portare a termine nella giornata e girala via mail a me;


2. **ogni sera**, un'ora prima di terminare, segnala quali compiti hai portato a termine e di questi:
    
    a. i problemi che hai incontrato e come li hai risolti o come intendi risolverli
    
    b. i risultati che ritieni importanti
    
    c. le difficoltà-perplessità che ti rimangono
    
    d. le necessità future
    
    e. mail + jupyter[?], altro [Pluto.jl]
    

3. confronto fra noi e soluzioni che proporremo
 
### Some hints

- segnalami sempre le tue necessità   
- fai tutte le domande che ti vengano in mente  
- se arriviamo a vedere come strutturare una rete per il progressive learning dipende anche da te: **è un obiettivo ambizioso**  