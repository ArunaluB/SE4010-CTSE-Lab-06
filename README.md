"# SE4010-CTSE-Lab-06
## Event-Driven Architecture with Kafka (KRaft Mode)

### Architecture
```
Client (Postman)
        ↓
API Gateway (Port 8080)
        ↓
Order Service (8081) → Publishes Event (OrderCreated)
        ↓
Kafka (9092) - KRaft Mode
        ↓
Inventory Service (8082) - Consumes Event & Updates Stock
Billing Service (8083) - Consumes Event & Generates Invoice
```

### Services
| Service | Port | Role |
|---------|------|------|
| API Gateway | 8080 | Routes requests to microservices |
| Order Service | 8081 | Creates orders, publishes Kafka events |
| Inventory Service | 8082 | Consumes order events, updates stock |
| Billing Service | 8083 | Consumes order events, generates invoices |
| Kafka (KRaft) | 9092 | Event broker (no ZooKeeper) |

### How to Run

#### 1. Start Kafka (Docker)
```bash
docker-compose up -d
```

#### 2. Build & Run Each Service
```bash
# In separate terminals:
cd order-service && mvn spring-boot:run
cd inventory-service && mvn spring-boot:run
cd billing-service && mvn spring-boot:run
cd api-gateway && mvn spring-boot:run
```

#### 3. Test with Postman
```
POST http://localhost:8080/orders
Content-Type: application/json

{
  "orderId": "ORD-1001",
  "item": "Laptop",
  "quantity": 1
}
```

**Expected Response:** `Order Created & Event Published`

Check Inventory Service and Billing Service logs to see consumed events." 
