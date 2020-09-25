* verifica se sia possibile generalizzare il codice in eos_convert.jl (es. vnir, [1:66] --> label-iesima, [1:lenght()]) in modo si possa applicare a tutte le immagini iperspettrali con metadati eos5
* verificare l'uso di filter e map (eventuale do) al posto dei cicli for, per rendere il codice più leggibile (le funzioni sono oggetti)
* renderei il porting da R più snello, separando la parte degli indici (che metterei a sé stante e che riguarda praticamente solo il visibile e non tutto lo spettro di prisma)  o più in generale: lettura scrittura [IO] (compresi geotiff) in hdfeos5.jl + moduli di analisi (compreso quello degli indici, trasformandoli in funzioni [tieni conto che uno dei nostri obbiettivi è proprio quello di verificare nuove possibilità di combinazioni tra bande, ossia di creare indici iperspetralli]), le funzionalità potrebbero essere simili a queste: https://it.mathworks.com/help/images/explore-hyperspectral-data-in-the-hyperspectral-viewer.html
* prepariamoci a creare un package, vedi ad es. qui: https://julialang.github.io/Pkg.jl/v1/creating-packages/; https://www.youtube.com/watch?v=QVmU29rCjaA; https://julia.quantecon.org/more_julia/testing.html

* come gestiamo dati e metadati prisma? controllatina qui: https://github.com/SciML/LabelledArrays.jl e qui: https://github.com/SciML/MultiScaleArrays.jl
* julia reflection introspection
* study on julia base struct (e.g. SparseMatrixCSC) [also take a look at https://www.youtube.com/watch?v=ConoBmjlivs&list=RDCMUC9IuUwwE2xdjQUT_LMLONoA&start_radio=1&t=1451]
* transition from jupyter notebooks (json) to Pluto.jl (pure julia reusable code)
* some clear interesting lessons starting from: https://www.youtube.com/watch?v=DGojI9xcCfg&list=PLP8iPy9hna6Q2Kr16aWPOKE0dz9OnsnIJ&index=2
* singular value decomposition in julia (why?)
* Prisma hdf-eos5 first attempts