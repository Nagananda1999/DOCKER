# Vote App 

Run from: `08Voting_APP/VOTE`

### 1. Create Network
```bash
docker network create VOTE
```

### 2. Run Redis
```bash
docker run -d --name=redis --network=VOTE -v ./redis-data:/data redis:7-alpine
```

### 3. Build and run voting-app
```bash
docker build -t voting-app .

docker run -d --name=vote --network=VOTE -p 5000:5000 voting-app
```

> Open: http://localhost:5000

### 4. Run Postgres image

```bash
docker run -d --name=db --network=VOTE -e POSTGRES_USER=postgres  -e POSTGRES_PASSWORD=postgres -v ./db-data:/var/lib/postgresql/data -p 5432:5432 postgres:15-alpine
```


### 5. Build and run worker-app

```bash
docker build -t worker .

docker run -d --name=worker --network=VOTE worker
```

### 5. Build and run Result-App

```bash
docker build -t result-app .

docker run -d --name result --network=VOTE -p 5001:80 result-app
```

> Open: http://localhost:5001
