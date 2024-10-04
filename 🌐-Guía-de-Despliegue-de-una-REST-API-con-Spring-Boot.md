En esta página, aprenderás cómo desplegar una aplicación REST API backend utilizando Spring Boot, desde la preparación del entorno hasta el despliegue en la nube.

## 📑 Tabla de Contenidos

1. [🔧 Requisitos Previos](#1-requisitos-previos)
2. [💻 Configuración del Entorno Local](#2-creación-del-recursos)
3. [🗄️ Configuración de la Base de Datos (Azure SQL)](#3-configuración-del-app-services)
4. [🌐 Creación del Perfil de Producción](#4-despliegue-de-la-aplicación)
5. [☁️ Despliegue en Azure App Service](#5-ajustes-e-integración-continua-con-github-actions)
6. [🔄 Integración Continua con GitHub Actions](#5-ajustes-e-integración-continua-con-github-actions)
7. [🧪 Pruebas de Despliegue](#7-pruebas-de-despliegue)
8. [🛠️ Solución de Problemas Comunes](#8-solución-de-problemas-comunes)
9. [📚 Recursos Adicionales](#9-recursos-adicionales)

---

## 1. 🔧 Requisitos Previos

- **Java 21**: Asegúrate de tener instalado JDK 21.
- **Maven**: Herramienta de gestión de dependencias.
- **Cuenta en Azure**: Necesitarás una cuenta de Azure para desplegar la aplicación.
- **GitHub**: La integración continua será configurada mediante GitHub Actions.
- **Postman**: Para realizar pruebas a la API después del despliegue.

---

## 2. 💻 Creación del recursos

1. Vaya al portal de [Azure](https://azure.microsoft.com/es-es/get-started/azure-portal/).

![Portal](https://github.com/user-attachments/assets/2374620d-55ea-4cd6-8b7e-467bc92aa1b9)

2. Seleccione **App Services** y dele en **crear**:

![AppServices](https://github.com/user-attachments/assets/f21d0e51-2e02-4901-b6e1-0eae16b2fecf)

3. Rellene los campos como desee y cree el recurso:

![CrearAPP](https://github.com/user-attachments/assets/f7d112b3-0781-4ece-8d66-50cf8e02b7d7)

---

## 3. 🗄️ Configuración del App Services

1. Dentro del recurso buscamos las variables de entorno.

![Config1](https://github.com/user-attachments/assets/a934a158-011e-4106-920f-2d14449fcc4b)

2. Creamos las 3 variables de entorno importantes para la conexion de la base de datos.

![Config2](https://github.com/user-attachments/assets/7da8930b-75f1-42c4-8929-ccca76ada149)

---

## 4. 🌐 Despliegue de la aplicación.

1. Dentro del recurso buscamos **Centro de Implementación**:

![implementacion](https://github.com/user-attachments/assets/0d268591-d52f-4a8d-b478-d98fefcb4d19)

2. Rellenas los campos solicitados y le das **guardar**.

![implementacion1](https://github.com/user-attachments/assets/d9a6cdda-76a1-437d-b702-275a3e18fb38)
> Nota: Esto creará un GitHub Actions en la rama de tu repositorio.

---

## 5. ☁️ Ajustes e Integración Continua con GitHub Actions

> Nota: hasta la fecha de esta publicación, Azure genera un GitHub Action incorrecto.

1. El GitHub Action generado será:

```yaml
name: Build and deploy JAR app to Azure Web App - prueba-filmhub

on:
  push:
    branches:
      - main
  workflow_dispatch:

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4

      - name: Set up Java version
        uses: actions/setup-java@v4
        with:
          java-version: 'java21'
          distribution: 'microsoft'

      - name: Build with Maven
        run: mvn clean install

      - name: Upload artifact for deployment job
        uses: actions/upload-artifact@v4
        with:
          name: java-app
          path: '${{ github.workspace }}/target/*.jar'

  deploy:
    runs-on: ubuntu-latest
    needs: build
    environment:
      name: 'production'
      url: ${{ steps.deploy-to-webapp.outputs.webapp-url }}
    permissions:
      id-token: write #This is required for requesting the JWT
  
    steps:
      - name: Download artifact from build job
        uses: actions/download-artifact@v4
        with:
          name: java-app
      
      - name: Login to Azure
        uses: azure/login@v2
        with:
          client-id: ${{ secrets.__clientidsecretname__ }}
          tenant-id: ${{ secrets.__tenantidsecretname__ }}
          subscription-id: ${{ secrets.__subscriptionidsecretname__ }}

      - name: Deploy to Azure Web App
        id: deploy-to-webapp
        uses: azure/webapps-deploy@v3
        with:
          app-name: 'prueba-filmhub'
          slot-name: 'production'
          package: '*.jar'

```
> PD: Azure automáticamente creará los secretos que requerirá este GitHub Action.

2. Lo modificaremos asi:

   ```yaml
      - name: Set up Java version
        uses: actions/setup-java@v4
        with:
          java-version: '21'
          distribution: 'microsoft'
      - name: Build with Maven
        run: ./mvnw clean install
        env:
          SPRING_DATASOURCE_URL: ${{ vars.SPRING_DATASOURCE_URL }}
          SPRING_DATASOURCE_USERNAME: ${{ vars.SPRING_DATASOURCE_USERNAME }}
          SPRING_DATASOURCE_PASSWORD: ${{ secrets.SPRING_DATASOURCE_PASSWORD }}
   ```

> PD: La computadora ajena necesita las credenciales de la base de datos para hacer el Build.

3. Agrega el `SPRING_DATASOURCE_PASSWORD` en los secretos de GitHub Actions.
4. Agrega el `SPRING_DATASOURCE_URL` y `SPRING_DATASOURCE_USERNAME` en las variables de entorno de GitHub Actions.

## 6. 💻 Configuración del Entorno Local
1. Clona el repositorio del proyecto:
   
```bash
   git clone https://github.com/tu-usuario/tu-repositorio.git
   cd tu-repositorio
   ```
2. Crear el archivo `env.sh`:

   ```sh
   #!/bin/sh

   echo "Estableciendo variables de entorno"

   export AZ_RESOURCE_GROUP=filmhub-backend
   export AZ_DATABASE_NAME=filmhub-server
   export AZ_LOCATION=australiaeast
   export AZ_SQL_SERVER_USERNAME=spring
   export AZ_SQL_SERVER_PASSWORD=XXXXXXXXXXXXXXXXXX
   export AZ_LOCAL_IP_ADDRESS=$(curl -s https://api.ipify.org)

   export SPRING_DATASOURCE_URL="jdbc:sqlserver://$AZ_DATABASE_NAME.database.windows.net:1433;database=demo;encrypt=true;trustServerCertificate=false;hostNameInCertificate=*.database.windows.net;loginTimeout=30;"
   export SPRING_DATASOURCE_USERNAME=spring@$AZ_DATABASE_NAME
   export SPRING_DATASOURCE_PASSWORD=$AZ_SQL_SERVER_PASSWORD
   ```

2. Configura tu entorno local con `application-pdn.properties`:
   ```properties
   spring.datasource.url=${SPRING_DATASOURCE_URL}
   spring.datasource.username=${SPRING_DATASOURCE_USERNAME}
   spring.datasource.password=${SPRING_DATASOURCE_PASSWORD}
   swagger.server.url=https://prueba-filmhub.azurewebsites.net/api
   ```

Nota: Es importante que la base de datos ya este creada en Azure SQL Database.

3. Configura tu entorno local con `application.properties`

   ```properties
   spring.profiles.active=pdn
   ```

3. Asegurate de tener las variables de entorno:

  ```sh
  source env.sh
  ```

4. Verifica que tu aplicación funcione.
   
   ```bash
   mvn clean install # O ./mvnw clean install
   ```

   ```bash
   mvn spring-boot:run # O ./mvnw spring-boot:run
   ```

> Nota: Asegúrate de que la base de datos de Azure permita conexiones desde la IP pública de tu PC.

5. Una vez hecho todos los pasos anteriores hacer un push a la rama "main"
---

## 7. 🧪 Pruebas de Despliegue
1. Verifica que la API esté funcionando correctamente con herramientas como Postman:
   - URL: `https://<tu-app>.azurewebsites.net/api/`
2. Verifica la conexión a la base de datos y los endpoints críticos.

---

## 8. 🛠️ Solución de Problemas Comunes (En desarrollo)
- **Error de conexión a la base de datos**: Verifica que las credenciales de Azure SQL estén correctamente configuradas.
- **Timeout en el despliegue**: Asegúrate de que la aplicación no esté bloqueada por el firewall de la base de datos.

---

## 9. 📚 Recursos Adicionales
- [Documentación de Spring Boot](https://spring.io/projects/spring-boot)
- [Guía de Azure SQL Database](https://docs.microsoft.com/en-us/azure/azure-sql/)
- [Guía de Azure para Java](https://learn.microsoft.com/en-us/java/)
- [Documentación de Azure App Service](https://learn.microsoft.com/en-us/azure/app-service/)
- [Documentación de GitHub Actions](https://docs.github.com/en/actions)