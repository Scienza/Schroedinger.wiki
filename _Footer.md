### Gabriele:
```
Classe Potentials: 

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


Questa è una progettazione su due piedi di come potrebbe essere strutturata. In questo modo dall'oggetto potential non si può accedere direttamente a x_values e y_values (information hiding), se non passando da metodi appositi (qui possono essere effettuate altre operazioni come ad esempio conversioni a runtime etc). Non può essere settato l'y_values se non tramite i costruttori (leggendo i mesh da file, oppure in input attraverso un vettore, o richiamando i metodi per il calcolo quindi una volta testata la correttezza delle funzioni che scrivono y_values si ha più certezza sulla correttezza complessiva dei valori). Essendo un esempio su due piedi sono sicuro che perdendo qualche minuto in più si possa strutturare in maniera migliore

(userò la notazione java per l'esempio)
In questo modo facendo
```Potentials p = new Potentials('mesh.txt')```
creerà un oggetto p avente come x_values quelli letti dal file. Facendo poi
```p.eval_func_type_1()```
, senza quindi passare puntatori a variabili e robe contorte, prende dal suo stesso attributo gli x_values e va a settare gli y_values. Per ottenere i valori calcolati, ad esempio se serve per il solver —>
```waveform.solve ( p.get_y_values() )```