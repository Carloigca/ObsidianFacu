##### Particiones Equivalentes >
Antes de particionar por una de las particiones equivalentes, se subrayan las dos claves? 
Después de particionar, queda subrayada la que elija como PK, y la otra se subraya punteado. 
Al particionar por una de las DF equivalentes, se perfila como PK la CCx (que sea una de las CC que definí antes)

### BCNF
- Esquema no está en BCNF porque... 
- Particiono tomando la DFn

P5 (...)
P6 (...)
-No se pierde información por obtener la clave en la interseccion
-No se pierden DFs ya que por validación simple en P1 valen ... , y en P2 valen ...
	-Si un determinante (de una DF que ya usé para particionar) se va en la partición, hay que aclarar que por transitividad se recupera. Debería explicar cómo se da la transitividad entre las DFs
	-Si tengo dos DFs equivalentes, hay que aclarar que por validación simple sabemos que valen las 2 (o más) DFs en la partición. 
-P1 está en BCNF xq 
-P2 no está en BCNF ya que...

---
### 4FN
##### Elegir las DMs
Al hacer las DMs, tengo que omitir las que invaliden la independencia de otras, y que estén cubiertas.
Ej: Solo vale la DM3. 
	DM3:#hospital,#sala,#cama ->> dniPaciente
	DM4: dniPaciente ->>#hospital,#sala,#cama
	DM5:#hospital,#sala ->>#cama 
	DM6:#hospital ->>#sala
DM4 se descarta ya que solo puede existir DM4 o DM3, elegí DM3. Si existen las dos se rompe la independencia (teniendo X->>Y, Y no puede ser la X de otra DM)
DM5 y DM6 se descartan ya que también rompen la independencia.


Empezar por las que tengan menos determinantes e ir a las que tienen más. 

- La última partición en BCNF (con atributos de la CC) está en 4FN?
Particiono tomando la DMn
P11 (...)
P12 (...)
-La P11 está en 4FN ya que la DM valida en el esquema es trivial (tenemos X->>Y, y se cumple que XuY=P11)
-La P12 está en 4FN? 

OJO: Si en una partición resultante ya es válida una DM que cubre todos los atributos restantes de la CC, ya se corta ahí
##### Después de escribir todas las particiones 
- Las primeras particiones en BCNF están en 4FN? (Sí, están ya que no existen DMs
- No poner las que sean proyecciones (o sea que están contenidas por el esquema de otra partición). Por ejemplo si particiono por una DM con vacío, capaz el atributo q queda solo está guardado en otra tabla. 
