# AgriNex Laravel API v1.3

**Smart Agriculture IoT System** - RESTful API untuk monitoring dan kontrol sistem irigasi pintar dengan Raspberry Pi.

## 🚀 Quick Start

```bash
# Install dependencies
composer install

# Setup environment
cp .env.example .env
php artisan key:generate

# Configure database di .env
DB_DATABASE=agri_lara
DB_USERNAME=your_username
DB_PASSWORD=your_password

# Start server
php artisan serve
```

API akan berjalan di `http://localhost:8000`

## 📡 API Endpoints

### Health & Info
- `GET /api/health` - Health check
- `GET /api/docs` - API documentation

### Sensor Data API
- `POST /api/v1/sensor-data` - Submit sensor data
- `GET /api/v1/sensor-data` - Get sensor data (with filters)
- `GET /api/v1/sensor-data/statistics` - Get statistics
- `GET /api/v1/sensor-data/latest` - Get latest readings

### Irrigation API
- `POST /api/v1/irrigation` - Submit irrigation data
- `GET /api/v1/irrigation` - Get irrigation logs
- `GET /api/v1/irrigation/statistics` - Get irrigation statistics

### Export API
- `GET /api/v1/export` - Export data (JSON/CSV/SQL)
- `GET /api/v1/export/list` - List export files
- `GET /api/v1/export/download/{filename}` - Download export file

### Monitor API
- `GET /api/v1/monitor/stats` - System statistics
- `GET /api/v1/monitor/logs` - Application logs
- `GET /api/v1/monitor/health` - Health check
- `GET /api/v1/monitor/nodes` - Node status

### Dashboard API
- `GET /api/v1/dashboard/charts` - Chart data (7 hari)

### Legacy Endpoints
- `POST /index.php` - Legacy sensor data
- `POST /api_getdata.php` - Legacy getdata endpoint

## 📚 Documentation

- **[API_DOCUMENTATION.md](API_DOCUMENTATION.md)** - Complete API reference dengan request/response examples
- **[AgriNex Laravel API V1.3.postman_collection.json](AgriNex%20Laravel%20API%20V1.3.postman_collection.json)** - Postman collection untuk testing

## ⚠️ Important Notes

### Request Format
Semua request dari IoT devices **WAJIB include field `statistics`**:

```json
{
  "metadata": {...},
  "data": {...},
  "statistics": {
    "total_records": 17,
    "records_by_table": {...},
    "node_status": {...}
  }
}
```

### JSON Backup
Setiap request otomatis disimpan ke table `json_backup` untuk:
- Audit trail & debugging
- Data recovery
- Analytics & monitoring

## 🗄️ Database

```
agri_lara (MySQL Database)
├── node (13 nodes: 1-12 + 65 weather)
├── getdata_logs (Sensor collection sessions)
├── sensor_node_data (Node 1-12 sensor readings)
├── sensor_weather_data (Node 65 weather data)
├── irrigate_logs (Irrigation sessions)
├── valve_logs (Valve operations: ON/OFF)
├── node_logs (Node communication & signal quality)
└── json_backup (Automatic request backup)
```

### Key Tables

**sensor_node_data:** Voltage, current, temperature, soil moisture dari Node 1-12  
**sensor_weather_data:** Light, rain, wind, humidity dari Node 65  
**valve_logs:** Status valve (ON/OFF), durasi, volume air, flow rate  
**json_backup:** Full JSON backup setiap request untuk audit trail

## 🧪 Testing

### Test dengan Postman

```bash
# Import Postman collection
File > Import > "AgriNex Laravel API V1.3.postman_collection.json"

# Set environment variables
base_url: http://localhost:8000/api
sesi_id: 999

# Test endpoints
1. Health Check
2. Submit Sensor Data
3. Get Sensor Data
4. Submit Irrigation Data
5. Export Data
```

### Test dengan cURL

```bash
# Health check
curl http://localhost:8000/api/health

# Submit sensor data
curl -X POST http://localhost:8000/api/v1/sensor-data \
  -H "Content-Type: application/json" \
  -H "X-Sesi-ID: 999" \
  -d @sensordata.json

# Get sensor data
curl "http://localhost:8000/api/v1/sensor-data?limit=10"

# Export data to JSON
curl "http://localhost:8000/api/v1/export?format=json&table=sensor_node_data&limit=10"
```

## 🛠️ Tech Stack

- **Laravel** 11.x
- **PHP** 8.2+
- **MySQL** 5.7+
- **REST API** JSON format

## 📦 Key Features

✅ Real-time sensor data ingestion  
✅ Automatic JSON backup system  
✅ Irrigation control & monitoring  
✅ Data export (JSON, CSV, SQL)  
✅ System monitoring & health checks  
✅ 7-day historical data  
✅ Weather station integration  
✅ 13 nodes monitoring (Node 1-12 + Node 65)  

## � API Version History

### v1.3 (Current - October 2025)
- Complete sensor data & irrigation endpoints
- JSON backup system untuk audit trail
- Export API dengan multi-format support
- Monitor & health check endpoints
- Comprehensive error handling
- Full Postman collection

## 📄 License

Laravel framework is open-sourced software licensed under the [MIT license](https://opensource.org/licenses/MIT).
