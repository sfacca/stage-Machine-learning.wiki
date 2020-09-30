# Compiti futuri

1. continuare tutorial github
14. vedere linux alpine? [anche no per ora GS]

### Julia

1. ricercare appstack tree
13. vedere AST di julia
4. controlla che pkg.activate basti per prendere toml da cartella del nb
12. vedere package compiler.jl
4. vedere presentazione "dependency aware jupyter notebooks" del giorno 2020/7/29 juliacon
2. vedere metodi per lanciare pacchetti/lib compilate in C come funzioni di julia (per api hdf-eos5)
8. vedi modo per definire in julia var env comuni a tutto il progetto per definire al volo eg cartella da dove caricare dati
1. julia relfection introspection
2. study on julia base struct (e.g. SparseMatrixCSC) [also take a look at  
  https://www.youtube.com/watch?v=ConoBmjlivs&list=RDCMUC9IuUwwE2xdjQUT_LMLONoA&start_radio=1&t=1451 ]
1. some clear interesting lessons starting from: https://www.youtube.com/watch?v=DGojI9xcCfg&list=PLP8iPy9hna6Q2Kr16aWPOKE0dz9OnsnIJ&index=2
2. vedi ArchGDAL.jl https://github.com/yeesian/ArchGDAL.jl/
3. vedi GDAL.jl https://github.com/JuliaGeo/GDAL.jl


#### task specifiche hdfeos.jl
1. imparare come si fanno i package julia
2. snellire codice nei file singoli partizionando i sottopassaggi dlle singole funzioni
3. generalizzare codice sostituendo valori presi dall'hdf di input a valori hard coded particolalri per file del prisma
4. aumentare leggibilità codice, filter/map invece di for?; sostituire funzioni ausiliarie con funzioni di base di julia
8. convertire pr_create_pan
10. convertire pr_basegeo
10. convertire get_geoloc
10. convertire pr_setext_L2D
11. convertire eos_create_vnir in eos_create + eos_create_vnir
2. guarda pkg templates per trasformare in un pkg https://github.com/invenia/PkgTemplates.jl
3. pulisci codice

### Organizzazione

11. mettere apposto organizzazione repo rispetto a struttura dei pkg julia
16. fare readme.md della repo meglio, più esplicativo
17. portare tutti gli using in un ambiente virtuale comune a tutti i notebook?
3. transition from jupyter notebooks (json) to Pluto.jl (pure julia reusable code) https://www.youtube.com/watch?v=IAF8DjrQSSk

### Altro

1. guarda invenia https://invenia.github.io/blog/
2. confronta specifiche prisma con specifiche di altri prodotti hdf eos https://webapps.itc.utwente.nl/sensor/Default.aspx?view=allsensors
3. vedi ImagePhaseCongruency
4. vedi GeometricFlux.jl
5. vedi JLD2 in rapporto a HDF5 https://github.com/JuliaIO/JLD2.jl
6. vedi come fare wrapper con Clang.jl
7. vedi https://github.com/appelmar/gdalcubes_R come esempio di rappresentazione dati (in R)


