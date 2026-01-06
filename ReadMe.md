[See instructions below](#accessing-a-postgres-db-with-this-container).

### Global pgAdmin with Docker Compose
This repository provides a Docker Compose configuration to run a global instance of pgAdmin4.
The goal is to make database management easier by hosting a single pgAdmin client that can connect to any PostgreSQL service, as long as both are attached to the same global Docker network.

By the end you will have a global pgAdmin4 instance running in Docker, connected to any PostgreSQL service running in the same network.
## ✨ Features
- Centralized pgAdmin: One pgAdmin instance accessible to all developers or services.
- Global network support: Any PostgreSQL container added to the shared network can be managed directly from pgAdmin.
- Flexible connections: No need to run multiple pgAdmin containers — just connect new DB services to the network.
- Portable setup: Defined entirely in Docker Compose for easy deployment and reuse.
## 🛠 How it works
- The Compose file spins up a pgAdmin container.
- pgAdmin is attached to a global Docker network.
- Any PostgreSQL service that joins this network becomes accessible from pgAdmin by simply adding its connection details in the pgAdmin UI.
- You can nowconnect pgAdmin to any Postgres service in the global network.  
[See instructions below](#accessing-a-postgres-db-with-this-container)

## ⚙️ Setup Instructions
.

## 🌍 Environment Variables

## Accessing a Postgres DB with this Container 