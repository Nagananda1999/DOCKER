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