### Gabriele:
```
Classe POTENTIALS: 

attributi: 
private vector<float> x_values; 
private vector<float> y_values;

metodi:
Potentials(File f)  (costruttore)
Potentials(vector<float> x_values) (costruttore)

set_x_values(vector<float> x)
get_x_values()
get_y_values()

func_type_1() [legge l'attributo x_values e setta l'attributo  y_values]
func_type_2() 

plot()
.....
```

Questa è una progettazione grezzagrezzagrezza su due piedi di come potrebbe essere strutturata. In questo modo dall'oggetto potential non può essere preso direttamente l'x_values e y_values, se non passando da un metodo apposito, e non può essere settato l'y_values se non tramite gli appositi costruttori o richiamando i metodi per il calcolo (quindi riduci gradi di libertà per evitare trasformazioni anomale, errori, etc etc). Essendo un esempio su due piedi sono sicuro che perdendo qualche minuto in più si possa strutturare in maniera migliore

(userò la notazione java per l'esempio)
In questo modo facendo
```Potentials p = new Potentials('mesh.txt')```
creerà un oggetto p avente come x_values quelli letti dal file. Facendo poi
```p.funct_type_1()```
, senza quindi passare puntatori a variabili e robe contorte, prende dal suo stesso attributo gli x_values e va a settare gli y_values. Per ottenere i valori calcolati, ad esempio se serve per il solver —>
```waveform.solve ( p.get_y_values() )```