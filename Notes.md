```bash
# Setup dev environment
cd frontend
yarn dev

cd graphql 
docker-compose up
./dynamodb-admin.ps1
yarn dev

# When testing on mobile, need to set up IPs and CORS
# Find IP to set frontend URI endpoints
ipconfig
# Update CORS so that this IP is allowed
  cors: {
    origin: ['http://localhost:3000', 'http://192.168.1.228:3000'],
    credentials: true // <-- REQUIRED backend setting
  },
```