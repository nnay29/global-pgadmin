

## Global pgAdmin with Docker Compose
This repository provides a Docker Compose configuration to run a global instance of pgAdmin4.
The goal is to make database management easier by hosting a single pgAdmin client that can connect to any PostgreSQL service, as long as both are attached to the same global Docker network.

By the end you will have a global pgAdmin4 instance running in Docker, connected to any PostgreSQL service running in the same network.
### ✨ Features
- Centralized pgAdmin: One pgAdmin instance accessible to all developers or services.
- Global network support: Any PostgreSQL container added to the shared network can be managed directly from pgAdmin.
- Flexible connections: No need to run multiple pgAdmin containers — just connect new DB services to the network.
- Portable setup: Defined entirely in Docker Compose for easy deployment and reuse.
### 🛠 How it works
- The Compose file spins up a pgAdmin container.
- pgAdmin is attached to a global Docker network.
- Any PostgreSQL service that joins this network becomes accessible from pgAdmin by simply adding its connection details in the pgAdmin UI.
- You can nowconnect pgAdmin to any Postgres service in the global network.  
[See instructions below](#accessing-a-postgres-db-with-this-container)

### ⚙️ Setup Instructions

1. Clone this repository
2. Copy the ```.env.example``` into ```.env``` and fill in your credentials as environment variables
3. pgadmin will be accessed at ```http://localhost:8085``` change the port number to your convinence at line 15 of the ```docker-compose``` file provided
4. Run the command ```docker compose up -d``` making sure you are in the parent directory of the ```docker-compose.yml``` file.
5. Access pgAdmin4 at ```http://localhost:8085``` using the credentials you set in the ```.env``` file.


Here’s a minimal Postgres service snippet you can drop into another docker-compose.yml so it attaches to the same global network as our pgAdmin instance: 
```yml
services:
  postgres:
    image: postgres:16
    container_name: my_postgres
    restart: always
    environment:
      POSTGRES_USER: myuser
      POSTGRES_PASSWORD: mypassword
      POSTGRES_DB: mydb
    # ports:
    #   - "5432:5432"
    volumes:
      - postgres-data:/var/lib/postgresql/data
    networks:
      - global_pgadmin-network

networks:
  global_pgadmin-network:
    external: true   # important: reuse the already-created network

volumes:
  postgres-data:

```

* Take note that the service is attacheed to the _global_pgadmin-network_ making it accessible to our pgadmin4 instance we just set up

### 🌍 Environment Variables (TODO)

### Accessing a Postgres DB with this Container 
To connect your pgAdmin instance to another PostgreSQL container running on your machine, follow these steps:

---

## 1. Attach the Postgres Container to the Network

Make sure your target PostgreSQL service is connected to the same Docker network used by pgAdmin (`global_pgadmin-network`).

In the `docker-compose.yml` file of your Postgres service, specify the external network:

```yaml
services:
  postgres:
    image: postgres:16
    container_name: my_postgres
    environment:
      POSTGRES_USER: myuser
      POSTGRES_PASSWORD: mypassword
      POSTGRES_DB: mydb
    networks:
      - global_pgadmin-network

networks:
  global_pgadmin-network:
    external: true  # Reuses the network created by global-pgadmin

```

> **Note:** If you are running a container manually without Docker Compose, attach it using the `--network` flag:
> ```bash
> docker run --name my_postgres --network global_pgadmin-network -e POSTGRES_PASSWORD=mypassword -d postgres:16
> 
> ```
> 
> 

---

## 2. Register the Server in pgAdmin

1. Open **pgAdmin** in your browser at `http://localhost:8085` (or whichever port you set).
2. Log in using the credentials configured in your `.env` file (`PGADMIN_DEFAULT_EMAIL` and `PGADMIN_DEFAULT_PASSWORD`).
3. In the left navigation pane, right-click **Servers** $\rightarrow$ **Register** $\rightarrow$ **Server...**

---

## 3. Fill in the Connection Details

### **General Tab**

* **Name:** Give your server a friendly name (e.g., `My Postgres DB`).

### **Connection Tab**

* **Host name/address:** Enter the **Docker container name** or **service name** (e.g., `my_postgres` or `postgres`).
> ⚠️ **Crucial:** Do **not** use `localhost` or `127.0.0.1`, as `localhost` inside pgAdmin refers to the pgAdmin container itself, not your host machine or Postgres container.


* **Port:** `5432` (or your Postgres container's internal port).
* **Maintenance database:** `mydb` (or `postgres`).
* **Username:** `myuser` (or your configured `POSTGRES_USER`).
* **Password:** `mypassword` (or your configured `POSTGRES_PASSWORD`).

Click **Save**. You should now be connected to your PostgreSQL container!
(Upcoming — I might be lazy sometimes I KNOW)

_Maybe listen to some [music](https://youtu.be/KMOOr7GEkj8?si=NUNj17oHjVxqLeQf&t=39) ?_


### 🛠️ Troubleshooting

#### 🔑 Common Issues

- **pgAdmin login fails**
  - Make sure you set `PGADMIN_DEFAULT_EMAIL` and `PGADMIN_DEFAULT_PASSWORD` correctly in your `.env` file.
  - Restart the container after updating environment variables.

- **Cannot connect to Postgres**
  - Verify that your Postgres service is attached to the same `global_pgadmin-network`.
  - Use the **service name** (e.g., `postgres`) as the host in pgAdmin, not `localhost`.
  - Ensure the Postgres container is running and listening on port `5432`.

- **Network not found**
  - If you see errors about `global_pgadmin-network`, check that it was created by Compose.
  - For other Compose files, mark the network as `external: true` to reuse it.

<!-- - **Data not persisting**
  - Confirm that the `pgadmin-data` volume is being used. -->
