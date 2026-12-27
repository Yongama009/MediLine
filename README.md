# MediLine

## Run the project

### Backend

**Start the backend with MySQL**

Make sure MySQL is running locally and that a database named `mediline` exists:

```bash
sudo service mysql start
mysql -u root -p -e "CREATE DATABASE IF NOT EXISTS mediline; CREATE USER IF NOT EXISTS 'mediline'@'localhost' IDENTIFIED BY 'mediline'; GRANT ALL PRIVILEGES ON mediline.* TO 'mediline'@'localhost'; FLUSH PRIVILEGES;"
```

Then start the backend:

```bash
cd backend
export DB_URL='jdbc:mysql://localhost:3306/mediline?useSSL=false&allowPublicKeyRetrieval=true&serverTimezone=UTC'
export DB_USERNAME=mediline
export DB_PASSWORD=mediline
export ADMIN_REGISTRATION_CODE='choose-a-private-code'
mvn spring-boot:run
```

The backend runs on `http://localhost:8080` and uses MySQL by default.

## Deploy the backend to Azure App Service

The backend runs on Java 21 and uses MySQL. Deploy the executable Spring Boot
JAR to a Linux Azure App Service and use Azure Database for MySQL Flexible
Server for the database.

### Create Azure resources

1. Install the Azure CLI and sign in:

   ```bash
   az login
   az account set --subscription "<subscription-id>"
   ```

2. In the Azure portal, create a resource group, an Azure Database for MySQL
   Flexible Server, and a database named `mediline`. Configure the server's
   networking to allow the App Service to connect, without opening MySQL to all
   internet addresses.
3. Create a Linux App Service plan and a Web App using the Java 21 runtime.
   The App Service plan can incur charges.

   **Use a Web App (App Service), not a Static Web App.** Static Web Apps are
   intended for static frontend sites and do not run this Spring Boot JAR.

### Configure and deploy

In the Web App's **Settings → Environment variables** (or **Configuration →
Application settings**), add:

- `DB_URL`: `jdbc:mysql://<mysql-server>.mysql.database.azure.com:3306/mediline?sslMode=REQUIRED&serverTimezone=UTC`
- `DB_USERNAME`: the MySQL Flexible Server user
- `DB_PASSWORD`: the database password
- `ADMIN_REGISTRATION_CODE`: a private registration code
- `CORS_ALLOWED_ORIGINS`: the deployed frontend origin, such as
  `https://<frontend-host>`

Keep credentials in App Service settings or Azure Key Vault, not in source
control. The database must be reachable from the Web App; prefer private
networking, or allow only the Web App's outbound IP addresses in the database
firewall.

Build and deploy the JAR from the repository root:

```bash
cd backend
mvn clean package
az webapp deploy \
  --resource-group "<resource-group>" \
  --name "<web-app-name>" \
  --src-path target/queue-1.0.0-SNAPSHOT.jar \
  --type jar
```

The GitHub Actions workflow also builds and deploys on pushes to `main` (or
when run manually). It expects the Azure OpenID Connect secrets configured by
the App Service deployment setup to be present in the repository.

The application listens on port `8080`. Flyway migrations are packaged with
the application and run on startup. Find the Web App URL with:

```bash
az webapp show \
  --resource-group "<resource-group>" \
  --name "<web-app-name>" \
  --query defaultHostName \
  --output tsv
```

If startup fails, check the Web App's deployment and application logs in the
Azure portal. The frontend is maintained in the separate `MediLine-front`
repository; set `CORS_ALLOWED_ORIGINS` to its deployed HTTPS origin.

**Optional: use H2 locally**

If you want to switch back to the embedded H2 database for local testing, set the following before running:

```bash
export DB_URL='jdbc:h2:./data/mediline;MODE=MySQL;DB_CLOSE_DELAY=-1;DB_CLOSE_ON_EXIT=FALSE'
export DB_DRIVER=''
export DB_USERNAME='sa'
export DB_PASSWORD=''
export DB_DIALECT='org.hibernate.dialect.H2Dialect'
```

## Separate frontend

The frontend is maintained in the sibling `MediLine-front` repository. Start it
in a separate terminal after starting the backend:

```bash
cd ../MediLine-front/frontend
python3 -m http.server 3000
```

Open `http://localhost:3000`. The frontend calls the backend at
`http://localhost:8080/api`; the backend allows `http://localhost:3000` through
CORS by default. The frontend should communicate with the backend over HTTP and
should never connect directly to MySQL.

WTC-SQKPVED4
WTC-SQKPVED4
