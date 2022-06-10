```bash
# Setup dev environment
cd frontend
yarn dev

cd graphql 
docker-compose up
./dynamodb-admin.ps1
yarn dev

# Testing on mobile device
# Find local IP server is running on
ipconfig
# Update frontend IP addresses in frontend/.env.local
NEXT_PUBLIC_GRAPHQL_HTTP_URI=http://localhost:4000
NEXT_PUBLIC_GRAPHQL_WEB_SOCKET_URI=ws://localhost:4000/graphql
# Update graphql CORS so that IP is allowed
cors: {
  origin: ['http://localhost:3000', 'https://retro.maxrchung.com'],
  credentials: true,
}
```