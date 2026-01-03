# LiterAlura — Instrucciones rápidas

Este proyecto usa Spring Boot + Spring Data JPA. A continuación están los pasos actualizados para preparar PostgreSQL localmente (usando Docker) y ejecutar la aplicación apuntando a Postgres.

---

## Requisitos

- Docker (recomendado) o PostgreSQL instalado localmente.
- `psql` accesible desde la terminal si quieres ejecutar el script manualmente (opcional).
- Java 21 y Maven wrapper (`mvnw`).

## 1) Resumen rápido

- El proyecto puede usar el perfil `postgres` para conectarse a una instancia PostgreSQL.
- Para evitar conflictos con una instalación de Postgres en el host (puerto 5432), en este README recomendamos usar Docker exponiendo el contenedor en el puerto `55432`.

## 2) Levantar Postgres con Docker (recomendado)

Levanta un contenedor PostgreSQL y expónlo en el puerto `55432` del host (así no choca con un Postgres ya instalado en `:5432`):

```powershell
# En PowerShell (desde la raíz del proyecto)
docker run -d --name literalura-postgres \
  -e POSTGRES_USER=postgres \
  -e POSTGRES_PASSWORD=admin \
  -e POSTGRES_DB=literdb \
  -v ${PWD}\scripts:/docker-entrypoint-initdb.d:ro \
  -p 55432:5432 \
  postgres:14
```

Notas:

- La variable `POSTGRES_DB=literdb` hará que la imagen oficial cree la base `literdb` al inicializarse.
- Cualquier script SQL colocado en `scripts/` será ejecutado automáticamente en el primer arranque del contenedor por el entrypoint oficial.

Si ya tienes el contenedor en marcha y prefieres ejecutar el script manualmente dentro del contenedor:

```powershell
docker cp scripts/create_postgres_literdb.sql literalura-postgres:/tmp/
docker exec -it literalura-postgres psql -U postgres -f /tmp/create_postgres_literdb.sql
```

## 3) Ejecutar el script SQL localmente (opcional)

Si tienes `psql` instalado en Windows y quieres ejecutar el script manualmente desde PowerShell, usa alguno de estos ejemplos:

```powershell
# Si psql está en el PATH
& psql -U postgres -h localhost -p 55432 -f .\scripts\create_postgres_literdb.sql

# Si psql no está en el PATH, usa la ruta completa al ejecutable (ejemplo):
& "C:\Program Files\PostgreSQL\14\bin\psql.exe" -U postgres -h localhost -p 55432 -f .\scripts\create_postgres_literdb.sql

# Para evitar ingresar la contraseña manualmente puedes exportarla en la sesión (PowerShell):
$env:PGPASSWORD='admin'; & psql -U postgres -h localhost -p 55432 -f .\scripts\create_postgres_literdb.sql; Remove-Item Env:PGPASSWORD
```

> Importante: el ejemplo usa el puerto `55432` para apuntar al contenedor Docker. Si instalaste Postgres localmente y usas el puerto `5432`, cambia `-p 55432` por `-p 5432` o ajusta el parámetro `-p` en `psql`.

## 4) Arrancar la aplicación con perfil Postgres

El proyecto trae `application-postgres.properties` con `username=postgres` y `password=admin`.

Usa estas opciones para arrancar la app apuntando al contenedor Docker en el puerto `55432`:

```powershell
# Usando variables de entorno para apuntar al contenedor
$env:SPRING_PROFILES_ACTIVE='postgres'
$env:SPRING_DATASOURCE_URL='jdbc:postgresql://localhost:55432/literdb'
$env:SPRING_DATASOURCE_USERNAME='postgres'
$env:SPRING_DATASOURCE_PASSWORD='admin'
.\mvnw.cmd -DskipTests spring-boot:run

# O con el JAR empaquetado
java -jar target\literalura-0.0.1-SNAPSHOT.jar --spring.profiles.active=postgres --spring.datasource.url=jdbc:postgresql://localhost:55432/literdb
```

La aplicación usa `spring.jpa.hibernate.ddl-auto=update` en `application-postgres.properties`, por lo que JPA creará/actualizará las tablas automáticamente.

## 5) Probar flujo CLI

Al arrancar la aplicación en la consola verás el menú interactivo donde puedes:

- Buscar un libro (opción 1) y guardarlo en la BD.
- Listar libros por idioma.
- Consultar estadísticas por idioma (opción 6).

Los datos persistidos irán a la base `literdb` dentro del contenedor Docker (puedes inspeccionarla con `psql -h localhost -p 55432 -U postgres -d literdb`).

## 6) Problemas comunes y soluciones rápidas

- Si recibes `FATAL: database "literdb" does not exist`:
  - Asegúrate de haber arrancado el contenedor Docker con `POSTGRES_DB=literdb`, o crea la BD manualmente con `psql` en el puerto correcto.
- Si `psql` no se conecta, revisa que el contenedor esté en ejecución y que uses el puerto correcto (`55432` en las instrucciones de este README):

```powershell
docker ps --filter "name=literalura-postgres"
```

---

Archivo relevante: [scripts/create_postgres_literdb.sql](scripts/create_postgres_literdb.sql)

## 7) Arrancar todo con un solo comando (PowerShell)

Si quieres que un desarrollador pueda levantar Postgres + ejecutar la aplicación en un solo paso desde PowerShell, usa este comando desde la raíz del repositorio. El comando elimina cualquier contenedor previo con el nombre `literalura-postgres`, crea uno nuevo en el puerto `55432`, exporta las variables de entorno necesarias y arranca la app con `mvnw`:

```powershell
docker rm -f literalura-postgres 2>$null ; `
docker run -d --name literalura-postgres `
  -e POSTGRES_USER=postgres `
  -e POSTGRES_PASSWORD=admin `
  -e POSTGRES_DB=literdb `
  -v ${PWD}\scripts:/docker-entrypoint-initdb.d:ro `
  -p 55432:5432 `
  postgres:14 ; `
$env:SPRING_PROFILES_ACTIVE='postgres' ; `
$env:SPRING_DATASOURCE_URL='jdbc:postgresql://localhost:55432/literdb' ; `
$env:SPRING_DATASOURCE_USERNAME='postgres' ; `
$env:SPRING_DATASOURCE_PASSWORD='admin' ; `
.\mvnw.cmd -DskipTests spring-boot:run
```

Notas:

- El comando es para PowerShell en Windows. Si usas Bash/macOS/Linux ajusta la sintaxis y el path del `mvnw`.
- Si prefieres ejecutar la app en segundo plano, empaqueta con `.
mvnw.cmd -DskipTests package` y arranca el JAR con `Start-Process -NoNewWindow -FilePath 'java' -ArgumentList '-jar','target\literalura-0.0.1-SNAPSHOT.jar','--spring.profiles.active=postgres'`.
