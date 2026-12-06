#materia

[[Clase 1 - TTPS]]
Clase 2 no me pude conectar, fue virtual como la 1
[[Clase 3 - Escenarios]]
[[Clase presencial TTPS]]
[[Clase 4 - Glosario LEL]]
[[Clase 5 - ttps]]
[[Clase 6 - Entrevista]]
[[Clase 7 - Agentes de IA y Supabase]]
[[Clase 8 - Módulos y Clase de Agentes]]
[[Clase 9 - Nuevos requerimientos]]
<<<<<<< HEAD
[[Clase 17-11]]
[[Video y consulta 5-oct]]

#### Proyecto TTPS
[[Plan de ejecución ttps]]
[[Comandos TTPS]]
[[Testeos TTPS]]


- Para levantar el frontend, te parás en la carpeta de frontend y ejecutas "npm run dev"
- Para levantar el backend, te paras en la carpeta de backend y ejecutas "poetry run python main.py"
- Para reiniciar la BD, te paras en el backend, y ejecutas 
	- poetry run flask --app main:create_app reset-db   # borra y recrea todas las tablas
	- poetry run flask --app main:create_app seed-db    # carga permisos, catálogos, patologías y usuarios demo
Para correr tests de lotes:
- ```
Primer comando: $env:TEST_DATABASE_URL="postgresql+psycopg2://admin:admin@localhost:5432/ttps_test"
Después: poetry run pytest tests/logistica/test_lotes.py -v
```

##### **Lo único pendiente (opcional / despliegue)**
1. **Tests automatizados (`pytest`):** En test_turnos.py ya hay test para `registrar_extraccion` (con el nuevo chequeo de consentimiento firmado), pero todavía **no hay tests** para `POST /api/turnos/procesar-inasistencias` (inasistencias 1..4, 5ta inasistencia y `401` sin token).
2. **Programar el disparo real al desplegar:** cuando suban el backend a producción, configurar el cron externo (Render Cron, GitHub Actions, etc.) para que invoque `POST /api/turnos/procesar-inasistencias` una vez al día con `X-Internal-Token`.

---
=======
[[Clase BI y consulta]]
>>>>>>> f7c113affcb6a4105264bf6257e834ca6c3f16b6


---
### Extras
[[Video y consulta 5-oct]]

1963