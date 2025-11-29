# Start server
* node index.js

# API
* GET /health - health check
* POST /decode - decodes the barcode. Body: {string imageUrl}. Returns {bool success, string title}