# Product Service

A basic Spring Boot microservice for managing products.

## Running the Application

To run the application, use the following command:

```bash
mvn spring-boot:run
```

The application will start on port 8080.

## Endpoints

### Health Check
- `GET /actuator/health` - Returns the health status of the service.

### Product Management
- `GET /api/products` - Get all products
- `GET /api/products/{id}` - Get a product by ID
- `POST /api/products` - Create a new product (JSON body: {"name": "string", "description": "string", "price": double})
- `PUT /api/products/{id}` - Update a product by ID
- `DELETE /api/products/{id}` - Delete a product by ID

## Building the Application

To build the application, use:

```bash
mvn clean package
```