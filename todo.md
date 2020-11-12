# Compiti futuri

1. continuare tutorial github
14. vedere linux alpine? [anche no per ora GS]

### Julia

1. ricercare appstack tree
12. vedere package compiler.jl
8. vedi modo per definire in julia var env comuni a tutto il progetto per definire al volo eg cartella da dove caricare dati
1. julia relfection introspection
1. some clear interesting lessons starting from: https://www.youtube.com/watch?v=DGojI9xcCfg&list=PLP8iPy9hna6Q2Kr16aWPOKE0dz9OnsnIJ&index=2
2. vedi pacchetti in https://discourse.julialang.org/t/random-variables-in-julia-working-list/48762 (fatto fine rmath incluso)
6. vedi  Genie app - Genie framework (https://github.com/GenieFramework; https://genieframework.github.io/Genie.jl/dev/guides/Working_With_Genie_Apps.html)
7. fai app Genie per prisma con funzionalità base di: autenticazione, file browser - picker - saver, analisi statistica spettrogrammi, grafici, collegamento a dB locale sqlite e a dB spaziale postgres-postgis 13 (12?) [su quest'ultimo lavoriamo insieme] , grafi di dati [prendere spunto anche da Queryverse.jl, DataVoyager, Electron]

#### statistica in Julia
3. vedi (https://statisticswithjulia.org/; https://github.com/h-Klok/StatsWithJuliaBook)
4. riprodurre in julia le funzioni/moduli di Applied Hierarchical Modeling in Ecology (https://github.com/mikemeredith/AHM_code; https://github.com/mikemeredith/AHMbook) con un occhio per l'ottimizzazione memoria/velocità
5. riprodurre in Julia(con Pluto.jl) gli esempi di Applied Hierarchical Modeling in Ecology (https://github.com/mikemeredith/AHM_code; https://github.com/mikemeredith/AHMbook)



#### task specifiche hdfeos.jl
1. imparare come si fanno i package julia
3. generalizzare codice sostituendo valori presi dall'hdf di input a valori hard coded particolalri per file del prisma
4. aumentare leggibilità codice, filter/map invece di for?; sostituire funzioni ausiliarie con funzioni di base di julia
3. preparare pacchetto HDFeos5.jl e copiarlo su repository a parte in maniera che sia caricabile con Pkg.add(url="")
5. pulisci codice e minimizza dipendenze
6. grafo AST-CST del codice julia e analisi comparativa del pacchetto HDFEos5.jl



### Organizzazione

11. mettere apposto organizzazione repo rispetto a struttura dei pkg julia
16. fare readme.md della repo meglio, più esplicativo
17. portare tutti gli using in un ambiente virtuale comune a tutti i notebook?
3. transition from jupyter notebooks (json) to Pluto.jl (pure julia reusable code) https://www.youtube.com/watch?v=IAF8DjrQSSk

### Altro

1. guarda invenia https://invenia.github.io/blog/
2. confronta specifiche prisma con specifiche di altri prodotti hdf eos https://webapps.itc.utwente.nl/sensor/Default.aspx?view=allsensors
5. vedi JLD2 in rapporto a HDF5 https://github.com/JuliaIO/JLD2.jl
7. vedi https://github.com/appelmar/gdalcubes_R come esempio di rappresentazione dati (in R)




