### Gabriele:
### Classe Potentials
```
attributi: 
-vector<float> x_values; 
-vector<float> y_values;

metodi:
~Potentials(File f)  (costruttore)
~Potentials(vector<float> x_values) (costruttore)

-set_x_values(vector<float> x)
+get_x_values()
+get_y_values()

+eval_func_type_1() //legge l'attributo x_values e setta l'attributo  y_values
....
+eval_func_type_n() 

+plot()
```

***


Questa è una progettazione su due piedi di come potrebbe essere strutturata. In questo modo dall'oggetto potential non si può accedere direttamente a x_values e y_values (information hiding), se non passando da metodi appositi (qui possono essere effettuate altre operazioni come ad esempio conversioni a runtime etc). Non può essere settato l'y_values se non tramite i costruttori (leggendo i mesh da file, oppure in input attraverso un vettore, o richiamando i metodi per il calcolo quindi una volta testata la correttezza delle funzioni che scrivono y_values si ha più certezza sulla correttezza complessiva dei valori). 

Al posto di utilizzare un numero indefinito di funzioni hardcoded, può essere opportuno utilizzare un parser di espressioni matematiche open source. [Qui](https://github.com/ArashPartow/math-parser-benchmark-project) ci sono dei benchmark di soluzioni opensource da includere. 

(userò la sintassi java per l'esempio di utilizzo)
Istanzio un oggetto Potentials leggendo da file
```Potentials p = new Potentials('mesh.txt')```
L' oggetto p ha a questo punto come x_values quelli letti dal file. Calcoliamo quindi gli y_values attraverso
```p.eval_func_type_1()```
, senza quindi passare puntatori e valori come accade attualmente: il metodo elabora i valori presenti nella variabile membro x_values e scrive i risultati in y_values. 
Essi potranno essere restituiti attraverso il metodo getter relativo, nell'esempio usato per fornire i valori ad un oggetto waveform al fine di confrontare i valori ottenuti.  
```waveform.equalsTo ( p.get_y_values() )```