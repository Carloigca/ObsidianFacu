Falta probar:
- Generar dos órdenes del día

Mejoras:
- React no tiene componentes reactivos como vue? Porque si o si debo actualizar la página del administrativo para que los estudios se muestren en camino o siendo retirados
- 
-  Apreté Actualizar ubicación y se mostró eso en rojo, cuando el estudio YA ESTÁ entregado al laboratorio central. Ver por qué informa eso, y además agregar el lab central como parada final en cada recorrido del transportista, así al admin también le aparece como parada.
  ![[Pasted image 20261204164417.png]]
- Además de agregar el lab central como parada final, revisar si la entrega del día desaparece al día siguiente (?)
![[Pasted image 20261204164644.png]]
- Cuando refresco la página dsp de entregar al lab central, recién ahí desaparecen los estudios. Debería hacer q desaparezcan solas? O que aparezcan en estado "Entregadas al laboratorio central" ? 

- Botón de cierre de Orden del día para transportista (o que desaparezca sola o se actualice la página sola dsp de entregar al lab central) Aunque como es orden DEL DÍA, capaz habría q ver que al día siguiente no siga apareciendo otra (Se verifica la fecha de la orden a mostrar?)

- El retiro de FedEx: En qué momento se actualiza? Porque si dejo la pagina abierta, si o si debo apretar el botón para actualizar
  La API lo resuelve cuando llegue la fecha? en ese caso, en la página se actualizaría? porque en los estudios no pasaba q se actualice.

---
## Códigos SQL
Acá tenés los **3 bloques SQL separados** para usar en **pgAdmin 4 → Query Tool** sobre `ttps`:

---
### 1. Limpieza completa de datos de prueba de los flujos
Borra todos los estudios, turnos, órdenes del día, paradas, lotes y archivos (CSV/PDF) generados en las pruebas, **sin borrar tus usuarios, sesiones activas, dispositivos verificados, permisos, provincias, centros de extracción ni feriados**:

```sql
TRUNCATE parada_estudio, orden_parada, orden_del_dia, turno, estudio, lote, archivo CASCADE;
```

*(Si corrés esto, no hace falta volver a loguearte ni correr `seed-db`.)*

---
### 2. SQL — Flujo 1 (10 muestras comunes, 3 pacientes distintos, 3 centros de CABA)
Carga 10 muestras comunes (`es_pompe_urgente = FALSE`) repartidas entre **Paula Paciente (`30111222`)**, **Lucía Gómez (`35222333`)** y **Carlos Fernández (`40444555`)** en los 3 centros de CABA.

```sql
DO $$
DECLARE
    v_prov_id     UUID;
    v_transp_id   UUID;
    v_med_id      UUID;
    v_pac1_id     UUID;
    v_pac2_id     UUID;
    v_pac3_id     UUID;
    v_pacientes   UUID[];
    v_centros     UUID[];
    v_est_id      UUID;
    v_centro_id   UUID;
    v_pac_actual  UUID;
    i             INT;
BEGIN
    SELECT id INTO v_prov_id   FROM provincia WHERE nombre = 'Ciudad Autónoma de Buenos Aires';
    SELECT id INTO v_transp_id FROM usuario   WHERE email = 'transportista@exoma.test';
    SELECT id INTO v_med_id    FROM usuario   WHERE email = 'medico@exoma.test';
    SELECT id INTO v_pac1_id   FROM usuario   WHERE email = 'paciente@exoma.test';

    -- Paciente 2: Lucía Gómez (DNI 35222333)
    SELECT id INTO v_pac2_id FROM usuario WHERE lower(email) = 'lucia.gomez@exoma.test';
    IF v_pac2_id IS NULL THEN
        INSERT INTO usuario (email, password_hash, nombre, apellido, telefono, rol, debe_cambiar_password, activo)
        VALUES ('lucia.gomez@exoma.test', 'hash-demo', 'Lucía', 'Gómez', '1144442222', 'paciente', FALSE, TRUE)
        RETURNING id INTO v_pac2_id;

        INSERT INTO paciente (usuario_id, dni, fecha_nacimiento, medico_alta_id, tipo_sospecha, historia_clinica)
        VALUES (v_pac2_id, '35222333', DATE '1992-08-20', v_med_id, 'clinica', 'Paciente de prueba 2.');
    END IF;

    -- Paciente 3: Carlos Fernández (DNI 40444555)
    SELECT id INTO v_pac3_id FROM usuario WHERE lower(email) = 'carlos.fernandez@exoma.test';
    IF v_pac3_id IS NULL THEN
        INSERT INTO usuario (email, password_hash, nombre, apellido, telefono, rol, debe_cambiar_password, activo)
        VALUES ('carlos.fernandez@exoma.test', 'hash-demo', 'Carlos', 'Fernández', '1144443333', 'paciente', FALSE, TRUE)
        RETURNING id INTO v_pac3_id;

        INSERT INTO paciente (usuario_id, dni, fecha_nacimiento, medico_alta_id, tipo_sospecha, historia_clinica)
        VALUES (v_pac3_id, '40444555', DATE '1985-03-11', v_med_id, 'familiar', 'Paciente de prueba 3.');
    END IF;

    v_pacientes := ARRAY[v_pac1_id, v_pac2_id, v_pac3_id];

    SELECT ARRAY[
        (SELECT id FROM centro_extraccion WHERE nombre = 'Stamboulian Belgrano'),
        (SELECT id FROM centro_extraccion WHERE nombre = 'Stamboulian Barrio Norte'),
        (SELECT id FROM centro_extraccion WHERE nombre = 'Centro Médico Rossi Microcentro')
    ] INTO v_centros;

    INSERT INTO transportista (usuario_id, provincia_id)
    VALUES (v_transp_id, v_prov_id)
    ON CONFLICT DO NOTHING;

    FOR i IN 1..10 LOOP
        v_centro_id  := v_centros[((i - 1) % 3) + 1];
        v_pac_actual := v_pacientes[(((i - 1) / 3) % 3) + 1];

        INSERT INTO estudio (paciente_id, medico_id, estado, es_pompe_urgente)
        VALUES (v_pac_actual, v_med_id, 'listo_para_retirar', FALSE)
        RETURNING id INTO v_est_id;

        INSERT INTO turno (estudio_id, centro_id, fecha_hora, estado)
        VALUES (v_est_id, v_centro_id, NOW() - (i * INTERVAL '15 minutes'), 'asistido');
    END LOOP;
END $$;
```

---
### 3. SQL — Flujo 2 (3 muestras comunes + 1 Pompe urgente `< 4 meses`)

> **Si querés correr el Flujo 2 justo después del Flujo 1 el mismo día** (sin borrar el lote que armaste en el Flujo 1), ejecutá primero esta sola línea para liberar la orden de hoy:
> ```sql
> DELETE FROM orden_del_dia WHERE fecha = CURRENT_DATE;
> ```

Luego ejecutá el bloque del Flujo 2 (usa a Paula, Lucía y Carlos para las 3 muestras comunes, y crea a **Mateo Bebé Pompe `55000001`** de 2 meses de edad para la muestra urgente):

```sql
DO $$
DECLARE
    v_prov_id     UUID;
    v_transp_id   UUID;
    v_med_id      UUID;
    v_pac1_id     UUID;
    v_pac2_id     UUID;
    v_pac3_id     UUID;
    v_bebe_id     UUID;
    v_pacientes   UUID[];
    v_centro1_id  UUID;
    v_centro2_id  UUID;
    v_est_id      UUID;
    i             INT;
BEGIN
    SELECT id INTO v_prov_id    FROM provincia WHERE nombre = 'Ciudad Autónoma de Buenos Aires';
    SELECT id INTO v_transp_id  FROM usuario   WHERE email = 'transportista@exoma.test';
    SELECT id INTO v_med_id     FROM usuario   WHERE email = 'medico@exoma.test';
    SELECT id INTO v_pac1_id    FROM usuario   WHERE email = 'paciente@exoma.test';
    SELECT id INTO v_centro1_id FROM centro_extraccion WHERE nombre = 'Stamboulian Belgrano';
    SELECT id INTO v_centro2_id FROM centro_extraccion WHERE nombre = 'Stamboulian Barrio Norte';

    -- Asegurar pacientes 2 y 3 si se corrió Flujo 2 sin haber corrido Flujo 1
    SELECT id INTO v_pac2_id FROM usuario WHERE lower(email) = 'lucia.gomez@exoma.test';
    IF v_pac2_id IS NULL THEN
        INSERT INTO usuario (email, password_hash, nombre, apellido, telefono, rol, debe_cambiar_password, activo)
        VALUES ('lucia.gomez@exoma.test', 'hash-demo', 'Lucía', 'Gómez', '1144442222', 'paciente', FALSE, TRUE)
        RETURNING id INTO v_pac2_id;
        INSERT INTO paciente (usuario_id, dni, fecha_nacimiento, medico_alta_id, tipo_sospecha, historia_clinica)
        VALUES (v_pac2_id, '35222333', DATE '1992-08-20', v_med_id, 'clinica', 'Paciente de prueba 2.');
    END IF;

    SELECT id INTO v_pac3_id FROM usuario WHERE lower(email) = 'carlos.fernandez@exoma.test';
    IF v_pac3_id IS NULL THEN
        INSERT INTO usuario (email, password_hash, nombre, apellido, telefono, rol, debe_cambiar_password, activo)
        VALUES ('carlos.fernandez@exoma.test', 'hash-demo', 'Carlos', 'Fernández', '1144443333', 'paciente', FALSE, TRUE)
        RETURNING id INTO v_pac3_id;
        INSERT INTO paciente (usuario_id, dni, fecha_nacimiento, medico_alta_id, tipo_sospecha, historia_clinica)
        VALUES (v_pac3_id, '40444555', DATE '1985-03-11', v_med_id, 'familiar', 'Paciente de prueba 3.');
    END IF;

    -- Paciente bebé de 2 meses con Pompe urgente
    SELECT id INTO v_bebe_id FROM usuario WHERE lower(email) = 'bebe.pompe@exoma.test';
    IF v_bebe_id IS NULL THEN
        INSERT INTO usuario (email, password_hash, nombre, apellido, telefono, rol, debe_cambiar_password, activo)
        VALUES ('bebe.pompe@exoma.test', 'hash-demo', 'Mateo', 'Bebé Pompe', '1155550001', 'paciente', FALSE, TRUE)
        RETURNING id INTO v_bebe_id;
        INSERT INTO paciente (usuario_id, dni, fecha_nacimiento, medico_alta_id, tipo_sospecha, historia_clinica)
        VALUES (
            v_bebe_id,
            '55000001',
            (CURRENT_DATE - INTERVAL '2 months')::DATE,
            v_med_id,
            'clinica',
            'Lactante menor de 4 meses con sospecha urgente de enfermedad de Pompe.'
        );
    END IF;

    INSERT INTO transportista (usuario_id, provincia_id)
    VALUES (v_transp_id, v_prov_id)
    ON CONFLICT DO NOTHING;

    v_pacientes := ARRAY[v_pac1_id, v_pac2_id, v_pac3_id];

    -- 3 muestras comunes (una por paciente: 2 en Belgrano, 1 en Barrio Norte)
    FOR i IN 1..3 LOOP
        INSERT INTO estudio (paciente_id, medico_id, estado, es_pompe_urgente)
        VALUES (v_pacientes[i], v_med_id, 'listo_para_retirar', FALSE)
        RETURNING id INTO v_est_id;

        INSERT INTO turno (estudio_id, centro_id, fecha_hora, estado)
        VALUES (
            v_est_id,
            CASE WHEN i <= 2 THEN v_centro1_id ELSE v_centro2_id END,
            NOW() - ((i + 20) * INTERVAL '15 minutes'),
            'asistido'
        );
    END LOOP;

    -- 1 muestra Pompe urgente (< 4 meses) en Barrio Norte
    INSERT INTO estudio (paciente_id, medico_id, estado, es_pompe_urgente)
    VALUES (v_bebe_id, v_med_id, 'listo_para_retirar', TRUE)
    RETURNING id INTO v_est_id;

    INSERT INTO turno (estudio_id, centro_id, fecha_hora, estado)
    VALUES (v_est_id, v_centro2_id, NOW() - INTERVAL '10 minutes', 'asistido');
END $$;
```