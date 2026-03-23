# File Upload API

Small Spring Boot project for uploading and serving files.

## Features
- Upload one or more files using multipart/form-data.
- Store files in `src/main/resources/images`.
- Generate unique file names (UUID) to avoid collisions.
- Access uploaded files by file name.
- Swagger UI available via SpringDoc.

## Tech Stack
- Java 21
- Spring Boot 3.2.4
- Maven
- Spring Web
- Lombok
- SpringDoc OpenAPI UI

## Configuration
Multipart limits are configured in `src/main/resources/application.properties`:
- Max file size: `5MB`
- Max request size: `10MB`

## Run Locally
From the project root:

```bash
./mvnw spring-boot:run
```

On Windows PowerShell:

```powershell
.\mvnw.cmd spring-boot:run
```

App runs on `http://localhost:8080`.

## API Endpoints

### Upload files
- **POST** `/files`
- Content-Type: `multipart/form-data`
- Form field: `files` (can send multiple)

Example with cURL:

```bash
curl -X POST "http://localhost:8080/files" \
  -F "files=@C:/path/to/image1.png" \
  -F "files=@C:/path/to/document.pdf"
```

### Get file
- **GET** `/files?fileName=<saved-file-name>`

Example:

```bash
curl "http://localhost:8080/files?fileName=<saved-file-name>"
```

## API Docs
When the app is running, open:
- `http://localhost:8080/swagger-ui/index.html`
