# Docker: Service Containers  
## SetUp Step by Step

---

## 1. Execute MariaDB Container First

### Requirements
- **Static container name:** `my-mariadb-container`
- **Environment Variables:**
  - `MARIADB_ROOT_PASSWORD`
  - `MARIADB_USER`
  - `MARIADB_PASSWORD`
  - `MARIADB_DATABASE`

### Example Command
```bash
docker run -d \
  --name my-mariadb-container \
  -e MARIADB_ROOT_PASSWORD=root_password_here \
  -e MARIADB_USER=db_user \
  -e MARIADB_PASSWORD=db_password \
  -e MARIADB_DATABASE=wordpress_db \
  mariadb:latest
```

## 2. Execute WordPress Container

### Requirements
- **Static container name:** `wordpress-container`
- **Environment Variables:**
  - `WORDPRESS_DB_HOST` → must point to MariaDB container name
  - `WORDPRESS_DB_NAME`
  - `WORDPRESS_DB_USER`
  - `WORDPRESS_DB_PASSWORD`
- **Expose Front-End Port:** : `8080:80`
- **Access URL**: `http://localhost:8080`
### Example Command
```bash
docker run -d \
  --name wordpress-container \
  -p 8080:80 \
  -e WORDPRESS_DB_HOST=my-mariadb-container \
  -e WORDPRESS_DB_NAME=wordpress_db \
  -e WORDPRESS_DB_USER=db_user \
  -e WORDPRESS_DB_PASSWORD=db_password \
  --link my-mariadb-container \
  wordpress:latest
```