### Normalizacion

DFs:
DF1: .#torneo-> nombre_torneo
DF2: .#equipo-> nombre_equipo, estadio_equipo
DF3: .#torneo, año,#equipo -> puesto
DF4: .#torneo, año, puesto ->#equipo
DF5: .#reglamentacion ->descripcion

CC1:#torneo, año,#equipo,#reglamentacion,#auspiciante
CC2:#torneo, año, puesto,#reglamentacion,#auspiciante

- El esquema TORNEOS no está en BCNF ya que la DM3 es válida en el esquema y no es trivial (o sea que el determinado {puesto} no es subconjunto del determinante {#equipo,año})
Particiono tomando DM3
E1:#torneo,#equipo, año, puesto
E2:

DMs:
DM1: año,#torneo->>#auspiciante
DM2: año,#torneo->>#equipo
DM3:#torneo->>#reglamentacion