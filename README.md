# Calculadora Serverless

API Serverless que implementa operaciones matemáticas básicas utilizando AWS Lambda y API Gateway.

## Funcionalidades

- Suma
- Resta
- Multiplicación
- División

## Requisitos previos

- Node.js instalado
- Serverless Framework instalado (`npm install -g serverless`)
- Cuenta de AWS y credenciales configuradas
- AWS CLI instalado y configurado

## Instalación

1. Clonar el repositorio
2. Instalar dependencias:
   ```bash
   npm install
   ```

## Ejecución local

Para ejecutar el proyecto localmente:

```bash
npm start
```

El servidor local estará disponible en: http://localhost:3000

## Ejemplo de uso

Realizar una petición POST a `/dev/calcular` con el siguiente formato:

```json
{
  "operacion": "suma",
  "a": 10,
  "b": 5
}
```

Operaciones disponibles:
- suma
- resta
- multiplicacion
- division

## Despliegue

Para desplegar en AWS:

```bash
serverless deploy
```

## Estructura del proyecto

- `handler.js`: Contiene la lógica de las operaciones matemáticas
- `serverless.yml`: Configuración del servicio serverless
- `package.json`: Dependencias y scripts del proyecto