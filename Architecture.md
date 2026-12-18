Two containers share the private network sis-net:
- sis-postgres: postgres:latest, data stored in the named volume sis-pgdata
- sis-app: the C++ application image, started by start.sh and used through ./sis

The ./sis wrapper runs the CLI inside sis-app with docker exec. The application reaches the database by container name (sis-postgres) on port 5432.