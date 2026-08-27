# Unstray Cloud Backend Services

## Student and Project Information

- **Student Name:** Kamesh Nethsara
- **Student ID:** 241722037
- **GCP Project ID:** `unstray-506517`

## Project Description

Unstray Cloud Backend Services is a Maven multi-module Spring Boot backend for the Unstray lost-and-found platform. The repository contains independently deployable microservices for user management, lost-and-found item workflows, and media file storage.

## Services

| Service                                          | Responsibility                                                                   | Application name | Persistence or storage                                                             |
| ------------------------------------------------ | -------------------------------------------------------------------------------- | ---------------- | ---------------------------------------------------------------------------------- |
| [User Service](unstray-user-service/README.md)   | User registration, login, CRUD operations, and profile data                      | `user-service`   | MySQL through Spring Data JPA; datasource configuration is currently commented out |
| [Item Service](unstray-item-service/README.md)   | Lost/found item reports, filtering, status changes, claims, and activity logging | `item-service`   | Google Cloud Firestore (`items` and `activity_logs` collections)                   |
| [Media Service](unstray-media-service/README.md) | Multipart media upload and deletion                                              | `media-service`  | Local filesystem by default, or Google Cloud Storage when configured               |

All services use Java 25, Spring Boot 4.1.0, Maven, Spring Cloud Config Client, and Eureka Client support. Spring Boot Actuator is enabled where provided by the module.

## Technology Stack

- Java 25
- Spring Boot 4.1.0
- Spring Cloud 2025.1.2
- Spring Web MVC
- Spring Data JPA and MySQL Connector/J for the user service
- Google Cloud Firestore for the item service
- Google Cloud Storage for optional media-service cloud storage
- Maven 3.9+ or the service-specific Maven wrappers
- PM2 may be used as an external process manager for packaged JARs; it is not configured as a project dependency

## Repository Structure

```text
unstray-cloud-backend-services/
├── pom.xml
├── unstray-user-service/
├── unstray-item-service/
├── unstray-media-service/
└── uploads/
```

## Prerequisites

- JDK 25 available on `PATH` and `JAVA_HOME` configured
- Maven 3.9+, or `mvnw.cmd` in the service directory on Windows
- A reachable Spring Cloud Config Server is optional. The current service configurations import `http://10.160.0.42:8888` and mark the import optional.
- Google Cloud Application Default Credentials for the item service:

  ```bash
  gcloud auth application-default login
  ```

- A Google Cloud project and Firestore database for item persistence
- MySQL for user persistence after enabling the datasource configuration
- Google Cloud Storage credentials and a bucket only when media storage mode is `gcs`

## Getting Started

### Build all services

Run from the repository root:

```bash
mvn clean install
```

### Run an individual service

Run the command from the selected service directory:

```bash
cd unstray-user-service
mvnw.cmd spring-boot:run
```

Use the equivalent commands for the other services:

```powershell
cd ..\unstray-item-service
mvnw.cmd spring-boot:run

cd ..\unstray-media-service
mvnw.cmd spring-boot:run
```

On Linux or macOS, replace `mvnw.cmd` with `./mvnw`. Maven can also be used directly with `mvn spring-boot:run`.

To build or test one module from the root:

```bash
mvn -pl unstray-item-service -am clean install
mvn -pl unstray-item-service test
```

Replace `unstray-item-service` with `unstray-user-service` or `unstray-media-service` as needed.

## Local Configuration

The active `application.yaml` in each module defines the service name and optional Config Server import. Server ports are commented out, so Spring Boot uses port `8080` unless a port is supplied externally. When running multiple services locally, assign unique ports, for example:

```powershell
mvnw.cmd spring-boot:run "-Dspring-boot.run.arguments=--server.port=8081"
```

### User service and MySQL

The user service includes JPA and MySQL dependencies, but its datasource settings are commented out. Enable them through environment-specific configuration before running with MySQL. Do not commit database passwords.

```yaml
spring:
	datasource:
		url: jdbc:mysql://localhost:3306/unstray_users?createDatabaseIfNotExist=true&useSSL=false&allowPublicKeyRetrieval=true&serverTimezone=UTC
		username: root
		password: ${DB_PASSWORD}
		driver-class-name: com.mysql.cj.jdbc.Driver
	jpa:
		hibernate:
			ddl-auto: update
```

### Item service and Firestore

The item service writes item documents to Firestore and activity records to the `activity_logs` collection. Configure Google Cloud credentials and ensure the active project is `unstray-506517` or provide the intended project through the deployment environment.

### Media service storage

The media service defaults to local storage under `./uploads`. To use Google Cloud Storage, configure the storage type, project, and bucket through the Config Server or external application properties:

```yaml
unstray:
	storage:
		type: gcs
		project-id: unstray-506517
		bucket-name: unstray-media-bucket
```

Keep cloud credentials outside source control. For local development, the service can use the default credentials chain or `GOOGLE_APPLICATION_CREDENTIALS`.

## API Quick Reference

- User API: `/api/v1/users`
- Item API: `/api/v1/items`
- Media API: `/api/v1/media`
- Actuator health: `/actuator/health`

Detailed endpoint tables and request examples are available in each service README.

## Testing

Run all module tests from the repository root:

```bash
mvn test
```

Or test a single module with the `-pl` command shown above.

## Deployment Notes

Each module produces a Spring Boot executable JAR under its `target` directory. PM2 can supervise a packaged service where required by the deployment pipeline, but the repository does not currently contain a PM2 ecosystem file. Configure the process command, environment variables, ports, credentials, and restart policy in the deployment environment rather than committing secrets.

## Related Documentation

- [Item service documentation](unstray-item-service/README.md)
- [Media service documentation](unstray-media-service/README.md)
- [User service documentation](unstray-user-service/README.md)
