# Mi Primera API con Express.js - Gestión de Productos

Esta es una API RESTful básica construida con Node.js y Express.js. Permite realizar operaciones CRUD (Crear, Leer, Actualizar, Eliminar) sobre un catálogo de productos almacenado en memoria.

## Requisitos Previos
- Node.js instalado en el sistema (compatible con Linux, Windows y macOS).

## Instalación y Ejecución

1. Clona este repositorio o descarga los archivos.
2. Abre una terminal en la carpeta del proyecto.
3. Instala las dependencias:
   ```bash
   npm install
   npm start
   
   
NOTA: en un terminal Linux:


1. GET → Listar todos los registros

   curl -X GET http://localhost:3000/api/productos
   

2. POST → Crear un nuevo registro

   curl -X POST http://localhost:3000/api/productos \
-H "Content-Type: application/json" \
-d '{"nombre": "Silla Ergonomica", "precio": 199.99, "categoria": "Mobiliario"}'


3. PUT → Actualizar un registro existente

   curl -X PUT http://localhost:3000/api/productos/1 \
-H "Content-Type: application/json" \
-d '{"nombre": "Teclado Mecánico Keychron K8", "precio": 135.00, "categoria": "Periféricos"}'


4. DELETE → Eliminar un registro

   curl -X DELETE http://localhost:3000/api/productos/2
   

Manejo de Errores

   curl -X POST http://localhost:3000/api/productos \
-H "Content-Type: application/json" \
-d '{"nombre": "Cable USB", "precio": "diez"}'
"# mi-api-tareas" 
