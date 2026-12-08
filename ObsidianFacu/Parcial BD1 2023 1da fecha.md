### Normalizacion
##### DFs=
DF1:#sucursal -> ciudad, telefono
DF2:#empleado ->#sucusal, dni, nombre, fecha_ingreso
DF3: dni ->#sucursal,#empleado, nombre, fecha_ingreso
DF4:#departamento,#pago -> monto_pago, fecha_pago
DF5:#honorario -> monto_h, descripcion_h

CC1:#empleado,#departamento,#pago,#honorario
CC2: dni,#departamento,#pago,#honorario

###### DMs=
DM1:#departamento ->>#empleado
DM1:#departamento ->>#pago
DM2: {} ->>#honorario
