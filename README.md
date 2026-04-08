# SnapCart Exam - Docker & CI/CD Pipeline

Final examination project for DevOps Fundamentals course.

## Project Structure

- `server.js` - Node.js HTTP server with /health endpoint
- `health.test.js` - Test file for health endpoint
- `package.json` - Node.js project configuration
- `.eslintrc.json` - ESLint configuration
- `Dockerfile` - Docker container configuration
- `.github/workflows/ci-pipeline.yml` - GitHub Actions CI/CD pipeline

## Local Testing

### Install dependencies
```bash
npm install
```

### Run lint
```bash
npm run lint
```

### Run tests
```bash
npm test
```

### Start server
```bash
npm start
```

### Test health endpoint
```bash
curl http://localhost:3000/health
```

## Docker

### Build image
```bash
docker build -t snapcart-exam:local .
```

### Run container
```bash
docker run --rm -p 3000:3000 snapcart-exam:local
```

### Test containerized app
```bash
curl http://localhost:3000/health
```

## CI/CD Pipeline

The GitHub Actions workflow includes three jobs:
1. **lint** - Runs ESLint to check code quality
2. **test** - Runs health endpoint tests
3. **build-and-push** - Builds Docker image and pushes to GitHub Container Registry

## Submission Requirements

### Required Screenshots
1. `project_structure.png` - Terminal showing ls -la with all files
2. `local_test_pass.png` - Terminal showing npm test passing
3. `local_docker_run.png` - Terminal showing docker run and curl /health
4. `ci_all_green.png` - GitHub Actions showing all jobs green
5. `ghcr_image.png` - GitHub Packages showing published image
