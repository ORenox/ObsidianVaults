| **Pregunta**         | **Comando en la terminal**                                                                                                                                                                                                                                                                                                           | **Comando dentro de `psql`**                                                                                                |
| -------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------- |
| **¿Está instalado?** | `postgres -V` o `psql --version`[](https://www.phoenixnap.de/kb/check-postgresql-version)[](https://www.rockdata.net/tutorial/admin-check-version/)                                                                                                                                                                                  | (No aplica)                                                                                                                 |
| **¿Qué versión?**    | `postgres -V` o `psql --version`[](https://www.postgresql.org/message-id/AK0P299MB0101E928EFD8958BB7A8E9FBFFF22%40AK0P299MB0101.NZLP299.PROD.OUTLOOK.COM)[](https://www.phoenixnap.de/kb/check-postgresql-version)                                                                                                                   | `SELECT version();`[](https://www.rockdata.net/tutorial/admin-check-version/)                                               |
| **¿Está corriendo?** | `sudo systemctl status postgresql` (para Linux)[](https://www.yisu.com/ask/34420352.html)[](https://www.yisu.com/ask/81092044.html)[](https://docs.neevcloud.com/neevcloud-guide/neevcloud-knowledgebase/how-to-install-postgresql-on-ubuntu-22.04) o `pg_isready`[](https://labex.io/questions/how-to-check-database-status-675309) | `SELECT pg_isready();`[](https://labex.io/questions/how-to-check-database-status-675309)                                    |
| **¿Qué puerto usa?** | `sudo netstat -plnt \| grep postgres`[](https://www.dbvis.com/thetable/default-postgresql-port-5432-configure-verify-and-change-your-postgres-port/) o `sudo ss -antpl \| grep 5432`[](https://docs.neevcloud.com/neevcloud-guide/neevcloud-knowledgebase/how-to-install-postgresql-on-ubuntu-22.04)                                 | `SHOW port;`[](https://www.dbvis.com/thetable/default-postgresql-port-5432-configure-verify-and-change-your-postgres-port/) |
|                      |                                                                                                                                                                                                                                                                                                                                      |                                                                                                                             |

para saber si el puerto es el por defecto

```bash
netstat -aon | findstr :5432
```

# Conectarse a postgres

- **Método 1: El "SQL Shell (psql)"**:  
    Busca "SQL Shell (psql)" en el menú de inicio. Al abrirlo, te pedirá los datos de conexión. Puedes presionar Enter para usar los valores por defecto (`localhost`, `postgres` como base de datos, puerto `5432` y usuario `postgres`), y solo tendrás que escribir tu contraseña [](https://www.devart.com/blog/connect-to-postgresql-database.html#respond)[](https://www.enterprisedb.com/resources/tutorials/connecting-postgresql-using-psql-and-pgadmin).
    
- **Método 2: Desde el Símbolo del sistema (cmd)**:  
    Navega hasta la carpeta `bin` de PostgreSQL, por ejemplo [](https://www.commandprompt.com/education/how-to-selectaccess-a-database-in-postgresql/)[](https://github.com/CertifaiAI/data-science-fundamentals/blob/main/day_6/1S_Creating%20Database%20%26%20SQL%20Querying.md):
    
    bash
    
    cd "C:\Program Files\PostgreSQL\16\bin"
    
    Luego, ejecuta el comando de conexión. La forma más completa es:
    
    bash
    
    psql -h localhost -p 5432 -U postgres -d postgres
    
    - `-h`: El host (localhost para tu PC) [](https://www.commandprompt.com/education/how-to-selectaccess-a-database-in-postgresql/)[](https://documentation.commvault.com/11.42/software/verifying_connection_to_postgresql_database_server.html?view=saas).
        
    - `-p`: El puerto (el que tengas configurado) [](https://www.commandprompt.com/education/how-to-selectaccess-a-database-in-postgresql/)[](https://documentation.commvault.com/11.42/software/verifying_connection_to_postgresql_database_server.html?view=saas).
        
    - `-U`: El usuario (por defecto, `postgres`) [](https://www.commandprompt.com/education/how-to-selectaccess-a-database-in-postgresql/)[](https://github.com/CertifaiAI/data-science-fundamentals/blob/main/day_6/1S_Creating%20Database%20%26%20SQL%20Querying.md).
        
    - `-d`: El nombre de la base de datos a la que quieres conectarte (por defecto, `postgres`) [](https://github.com/CertifaiAI/data-science-fundamentals/blob/main/day_6/1S_Creating%20Database%20%26%20SQL%20Querying.md).
        
    
    Te pedirá la contraseña y, si todo es correcto, verás el prompt `postgres=#`