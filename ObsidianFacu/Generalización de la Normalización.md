##### Particiones Equivalentes >
Antes de hacer la partición eligiendo una de las particiones equivalentes, se subrayan las dos claves
Después de particionar, queda subrayada la que elija como PK, y la otra se subraya punteado en esa partición 
OJO: al poner todas las particiones resultantes dsp de normalizar a BCNF, SOLO SUBRAYAR LA PK, no subrayar punteado
ACLARAR: Al particionar por una de las DF equivalentes, se perfila como PK la CCn (que sea una de las CC que definí antes)

---
### BCNF
##### Ejemplo de normalizacion a BCNF
Teniendo esquema R, con n DFs:
- R no está en BCNF porque... 
- Particiono tomando la DFn
...
P5 (...)
P6 (...)
-No se pierde información por obtener la clave en la interseccion...
-No se pierden DFs ya que por validación simple en P1 valen ... , y en P2 valen ...
	-Si un determinante (de una DF que ya usé para particionar) se va en la partición, hay que aclarar que por transitividad este se recupera. Debería explicar cómo se da la transitividad entre las DFs (de una, voy a otra, y de esa a otra, etc.)
	-Si tengo dos o más DFs equivalentes, hay que aclarar que por validación simple sabemos que valen las 2 (o más) DFs en la partición. 
-P1 está en BCNF xq ...
-P2 no está en BCNF ya que ...

---
### 4FN
##### Elegir las DMs
Al hacer las DMs, tengo que omitir:
- las que invaliden la independencia de otras (Teniendo la DF: X->>Y, el multideterminado (Y) no puede ser determinante en otra DM) como la DM4
- las que estén cubiertas por otras (Que están contenidas en otra partición) como la DM5 y DM6

Ej de la 2da fecha: Solo vale la DM3. 
	DM3:#hospital,#sala,#cama ->> dniPaciente
	DM4: dniPaciente ->>#hospital,#sala,#cama
	DM5:#hospital,#sala ->>#cama 
	DM6:#hospital ->>#sala
DM4 se descarta ya que solo puede existir DM4 o DM3, yo elegí DM3. Si existen las dos se rompe la independencia (teniendo X->>Y, Y no puede ser el multideterminante de otra DM)
DM5 y DM6 se descartan ya que también rompen la independencia por estar contenidas en la DM3

Empezar a particionar por las que tengan menos determinantes e ir a las que tienen más, o sea que el orden debe ser:
	Primero las de vacío
	Segundo las de un determinante
	Después las de 2 determinantes y seguir aumentando así si se dieran las DMs
##### Ejemplo de Normalización a 4FN
Teniendo 10 particiones (P10 es igual a la CC) y n DMs:

- P10 está en 4FN? Justifico
Particiono tomando la DMn
P11 (...)
P12 (...)
-La P11 está en 4FN ya que la DM valida en el esquema es trivial (tenemos X->>Y, y se cumple que XuY=P11)
-La P12 está en 4FN? 

OJO: Si en una partición resultante ya es válida una DM que cubre todos los atributos restantes de la CC, ya se corta ahí (como la DM3 de 2da fecha)
##### Después de escribir todas las particiones en 4FN según las DMs, faltaría
- Las primeras particiones en BCNF, están en 4FN? (Sí, están ya que no existen DMs)
- No poner en las particiones finales las que sean proyecciones (o sea que están contenidas por el esquema de otra partición). 
  Por ejemplo si particiono por una DM con vacío, capaz el atributo q queda solo está guardado en otra tabla. 
