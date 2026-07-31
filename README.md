<div align="center">
  <h1>🚀 GoFileBeam</h1>
  <p><strong>A lightweight, secure, and fast file-sharing service written in Go.</strong></p>
  <p>
    <a href="#features">Features</a> • 
    <a href="#quick-start">Quick Start</a> • 
    <a href="#configuration">Configuration</a> • 
    <a href="#security">Security</a> • 
    <a href="#api-reference">API</a>
  </p>
</div>

---

**GoFileBeam** is an advanced file-sharing solution that prioritizes security and simplicity. Built as a single binary with zero external runtime dependencies, it provides end-to-end encryption, robust expiration policies, and storage quota management. Whether you need an internal tool for sharing sensitive documents or a public-facing file drop, GoFileBeam delivers a seamless experience out-of-the-box.

![GoFileBeam Screenshot](docs/gofilebeam.png)

## ✨ Features

- **Secure File Sharing**: Upload files effortlessly. Option to enforce password protection.
- **End-to-End Encryption**: Files are encrypted with AES-256-GCM prior to persistent storage.
- **Dynamic Expiration Policies**: Configure files to expire after a set time or a predefined number of downloads.
- **Storage & Quota Management**: Cap disk usage with configurable storage limits (default: 1GB).
- **Zero-Dependency Deployment**: Compiled as a single static binary. Easy to deploy on any platform (Linux, macOS, Windows).
- **Built-in Web UI & API**: Features a beautiful TailwindCSS-powered frontend and a clean REST API for automation.
- **Multi-File Support**: Automatically zips multiple uploaded files on the fly.

## 🚀 Quick Start

### Prerequisites
- [Go 1.24+](https://go.dev/) (For building from source)
- Node.js & npm (Optional, for UI modifications)

### 1. Build from Source

Clone the repository and build the binary:

```bash
git clone https://github.com/Suleman-Elahi/GoFileBeam.git
cd GoFileBeam
go build -o gofilebeam ./cmd/gofilebeam
```

### 2. Run the Service

Execute the compiled binary:

```bash
./gofilebeam
```

By default, the server runs on `http://localhost:8080`.

Upon startup, the system will initialize critical security components:
```text
✓ Sandbox initialized
✓ Rate limiter initialized (60 req/min)
✓ Brute force protection initialized
✓ File validator initialized
✓ Storage initialized
✓ Handlers initialized
```

## ⚙️ Configuration

GoFileBeam is configured entirely via environment variables. Create a `.env` file in the root directory or export them directly in your shell.

| Environment Variable | Description | Default |
|----------------------|-------------|---------|
| `GOFILEBEAM_PORT` | Server port | `8080` |
| `GOFILEBEAM_HOST` | Server host/interface | `0.0.0.0` |
| `GOFILEBEAM_STORAGE_PATH` | Path for physical file storage | `./uploads` |
| `GOFILEBEAM_MAX_STORAGE_GB` | Global storage limit (GB) | `1` |
| `GOFILEBEAM_MAX_FILE_SIZE_MB` | Maximum size per upload (MB) | `100` |
| `GOFILEBEAM_ENABLE_HTTPS` | Enable TLS/HTTPS | `false` |
| `GOFILEBEAM_TLS_CERT_PATH` | Path to TLS certificate | `""` |
| `GOFILEBEAM_TLS_KEY_PATH` | Path to TLS private key | `""` |
| `GOFILEBEAM_RATE_LIMIT_PER_MINUTE`| Global API rate limit | `60` |
| `GOFILEBEAM_CLEANUP_INTERVAL_MINUTES`| Background cleanup interval | `60` |

**Example Production Configuration:**
```bash
export GOFILEBEAM_PORT=443
export GOFILEBEAM_ENABLE_HTTPS=true
export GOFILEBEAM_TLS_CERT_PATH=/etc/ssl/certs/gofilebeam.crt
export GOFILEBEAM_TLS_KEY_PATH=/etc/ssl/private/gofilebeam.key
export GOFILEBEAM_MAX_STORAGE_GB=50
export GOFILEBEAM_STORAGE_PATH=/var/lib/gofilebeam/data
./gofilebeam
```

## 🛡️ Security

Security is built into the foundation of GoFileBeam.

- **Filesystem Sandbox**: Uploaded files are strictly isolated and stored with `0444` (read-only, no-execute) permissions.
- **Encryption**: Robust AES-256-GCM encryption is used when a password is provided.
- **Brute Force Protection**: IP addresses are automatically blocked for 30 minutes after 5 consecutive failed password attempts.
- **Rate Limiting**: Strictly enforces configurable rate limits per IP to mitigate DoS attacks.
- **Path Traversal Prevention**: Absolute path sanitization and strict ID formatting prevent unauthorized directory access.
- **Security Headers**: Enforces strict `Content-Security-Policy`, `X-Frame-Options`, `X-Content-Type-Options`, and optional `HSTS`.

For an in-depth security overview, check out the [Security Documentation](docs/SECURITY.md).

## 🔌 API Reference

Integrate GoFileBeam into your own tools using the straightforward REST API.

### Upload a File
```http
POST /api/upload
Content-Type: multipart/form-data
```
**Parameters:**
- `file` / `files`: The file(s) to upload.
- `expiration_option`: E.g., `"1 Download or 1 Day"`, `"10 Downloads or 7 Days"`.
- `password` *(Optional)*: Password for encrypting the payload.

### Download a File
```http
GET /api/download/{file_id}
GET /api/download/{file_id}?password={password}
```

### Get Storage Info
```http
GET /api/storage
```
*Returns JSON detailing `used_bytes`, `total_bytes`, `file_count`, and `usage_percent`.*

### Health Check
```http
GET /api/health
```

## 💻 Development & Web UI

The built-in web interface allows users to drag-and-drop files, set passwords, choose expiration policies, and monitor real-time storage metrics.

The UI leverages **Tailwind CSS**. A production-ready, minified CSS file is already bundled (`static/css/output.css`).

If you wish to modify the UI styles:

```bash
# 1. Install Node.js dependencies
npm install

# 2. Rebuild CSS
npm run build:css

# 3. Watch for changes during active UI development
npm run watch:css
```

### Testing
Run the comprehensive test suite before submitting pull requests:
```bash
# Run tests
go test ./...

# Run with race condition detector
go test -race ./...
```

## 🐋 Docker Deployment

Deploying with Docker is simple and isolates the application further.

```bash
# Build the image
docker build -t gofilebeam .

# Run the container (mapping the uploads directory)
docker run -d -p 8080:8080 -v $(pwd)/data:/uploads gofilebeam
```

## 📚 Additional Documentation

- [**QUICKSTART.md**](docs/QUICKSTART.md) - Get up and running quickly.
- [**SECURITY.md**](docs/SECURITY.md) - Deep dive into our security architecture.
- [**ARCHITECTURE_DIAGRAM.md**](ARCHITECTURE_DIAGRAM.md) - Visual representation of the system flow.

## 📄 License

This project is licensed under the **MIT License**. See the [LICENSE](LICENSE) file for details.