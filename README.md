## DevOps Fundamentals — Assignment 02

Local Tourism Promotion Website built with **HTML + CSS** and bundled using **Parcel**.

### Required structure
This project follows the required folder structure from the assignment handout using the student ID folder `L1F21BSSE0429/`.

### Prerequisites
- Node.js (LTS recommended)
- Docker Desktop (for the container steps)

### Run locally (Parcel dev server)
From inside `L1F21BSSE0429/`:

```bash
npm install
npm run dev
```

Parcel will print a local URL (open it in your browser).

### Build locally (generates `dist/`)
```bash
npm run build
```

### Build & run with Docker
From inside `L1F21BSSE0429/`:

```bash
docker build -t local-tourism:dev .
docker run --rm -p 8080:80 local-tourism:dev
```

Then open `http://localhost:8080`.

### Docker Hub (for submission)
Tag and push using your Docker Hub username/repo:

```bash
docker tag local-tourism:dev fazalabbas13/devops-assignment-02:v1
docker push fazalabbas13/devops-assignment-02:v1
```

