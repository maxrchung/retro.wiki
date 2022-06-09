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
# Update frontend IP addresses
export const GRAPHQL_HTTP_URI = 'http://192.168.1.228:4000'
export const GRAPHQL_WEB_SOCKET_URI = 'ws://192.168.1.228:4000/graphql'
# Update graphql CORS so that IP is allowed
cors: {
  origin: ['http://localhost:3000', 'http://192.168.1.228:3000'],
  credentials: true,
}
```