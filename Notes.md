```bash
# Setup dev environment
cd frontend
yarn dev

cd backend 
docker-compose up
./dynamodb-admin.ps1
yarn dev

# Testing on mobile device
# Find local IP server is running on
ipconfig
# Update frontend IP addresses in frontend/.env.local
NEXT_PUBLIC_GRAPHQL_HTTP_URI=http://192.168.1.228:4000
NEXT_PUBLIC_GRAPHQL_WEB_SOCKET_URI=ws://192.168.1.228:4000/graphql
# Update backend CORS so that IP is allowed
cors: {
  origin: ['http://localhost:3000', 'https://retro.maxrchung.com', '192.168.1.228:4000'],
  credentials: true,
}
```