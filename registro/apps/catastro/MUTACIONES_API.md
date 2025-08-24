# API de Mutaciones Catastrales

## Descripción General

Esta API permite procesar mutaciones catastrales validando que el usuario sea el analista asignado al radicado correspondiente. El sistema soporta diferentes tipos de mutaciones y valida automáticamente los permisos y estados.

## Endpoints Disponibles

### 1. Procesar Mutación
**POST** `/api/mutacion/procesar/`

Procesa una mutación catastral específica según su tipo.

#### Autenticación y Permisos
- **Autenticación**: JWT Cookie Authentication
- **Permisos**: Solo usuarios con rol `Analista` o `Admin`
- **Validación adicional**: El usuario debe ser el analista asignado a la mutación

#### Request Body
```json
{
    "radicado_id": 123,
    "asignacion_id": 456,
    "mutacion": {
        "tipo_mutacion": "Mutacion_Primera_Clase.Cambio_Propietario",
        "predios": [
            {
                "npn": "12345678901234567890123456789",
                "interesados": [
                    {
                        "tipo_documento": "Cedula_Ciudadania",
                        "numero_documento": "1234567890",
                        "primer_nombre": "Juan",
                        "primer_apellido": "Pérez"
                    }
                ],
                "fuente_administrativa": {
                    "tipo": "Escritura_Publica",
                    "numero_documento": "ESC-001-2024",
                    "fecha_documento_fuente": "2024-01-15"
                }
            }
        ]
    }
}
```

#### Response Success (200)
```json
{
    "success": true,
    "mensaje": "Mutación Mutacion_Primera_Clase procesada exitosamente",
    "radicado": "RAD-2024-001",
    "predio": "12345678901234567890123456789",
    "resultado": {
        "tipo": "Mutacion_Primera_Clase",
        "descripcion": "Cambio de propietario procesado exitosamente",
        "predios_procesados": 1,
        "resolucion": "RES-RAD-2024-001-20241215143022"
    }
}
```

#### Response Error (400)
```json
{
    "error": "Datos de validación incorrectos",
    "detalle": {
        "radicado_id": ["No existe un radicado con ID 123"]
    }
}
```

### 2. Consultar Estado de Mutación
**GET** `/api/mutacion/estado/{asignacion_id}/`

Consulta el estado actual de procesamiento de una asignación.

#### Response Success (200)
```json
{
    "asignacion": {
        "id": 456,
        "numero_radicado": "RAD-2024-001",
        "numero_predial_nacional": "12345678901234567890123456789",
        "estado_asignacion": "Revision",
        "mutacion": "Mutacion_Primera_Clase",
        "usuario_analista": "Juan Analista",
        "usuario_coordinador": "Ana Coordinadora"
    },
    "tramites_procesados": [
        {
            "numero_resolucion": "RES-RAD-2024-001-20241215143022",
            "fecha_resolucion": "2024-12-15",
            "fecha_inscripcion": "2024-12-15",
            "mutacion": "Mutacion_Primera_Clase"
        }
    ],
    "total_tramites": 1
}
```

## Tipos de Mutación Soportados

**Importante**: El campo `tipo_mutacion` debe enviar el valor completo tal como está registrado en la base de datos, incluyendo el subtipo específico.

### Mutacion_Primera_Clase.Cambio_Propietario
- **Valor para tipo_mutacion**: `"Mutacion_Primera_Clase.Cambio_Propietario"`
- **Descripción**: Permite actualizar o incorporar nuevos propietarios
- **Características**:
  - Conserva los terrenos y unidades existentes del predio
  - Permite modificar la fuente administrativa
  - Requiere interesados obligatorios
  - Copia los avalúos del predio actual

### Mutacion_Tercera_Clase.Incorporacion_Nueva
- **Valor para tipo_mutacion**: `"Mutacion_Tercera_Clase.Incorporacion_Nueva"`
- **Descripción**: Permite crear nuevos predios con todos sus elementos
- **Características**:
  - Crea nuevos predios, terrenos y unidades
  - Requiere información geométrica
  - Requiere interesados obligatorios  
  - Requiere terrenos obligatorios
  - Permite avalúos nuevos

## Obtener Valores de Tipo de Mutación

Para obtener los valores correctos de `tipo_mutacion`, puedes consultar el endpoint de dominios:

**GET** `/api/dominios/mutacion-tipo/`

Esto retornará todos los tipos de mutación disponibles con sus valores exactos. Ejemplo de respuesta:
```json
[
    {
        "t_id": 1,
        "ilicode": "Mutacion_Primera_Clase.Cambio_Propietario",
        "description": "Cambio de propietario del predio"
    },
    {
        "t_id": 2,
        "ilicode": "Mutacion_Tercera_Clase.Incorporacion_Nueva", 
        "description": "Incorporación de nuevo predio"
    }
]
```

**⚠️ Importante**: El valor del campo `tipo_mutacion` en tu request debe coincidir exactamente con el `ilicode` de la asignación en la base de datos.

## Validaciones Automáticas

El sistema realiza las siguientes validaciones automáticamente:

1. **Validación de Radicado**: Verifica que el radicado exista
2. **Validación de Asignación**: Verifica que la asignación exista y corresponda al radicado
3. **Validación de Usuario**: Verifica que el usuario sea el analista asignado
4. **Validación de Estado**: Verifica que el estado de asignación permita la operación
5. **Validación de Coherencia**: Verifica que el tipo de mutación coincida exactamente entre asignación y datos

## Estructura de Datos de Mutación

### Campos Comunes
```json
{
    "tipo_mutacion": "Mutacion_Primera_Clase.Cambio_Propietario|Mutacion_Tercera_Clase.Incorporacion_Nueva",
    "predios": [
        {
            "npn": "string (30 chars max)",
            "interesados": [...],
            "fuente_administrativa": {...},
            "avaluos": [...] // Opcional para Primera, permitido para Tercera
        }
    ]
}
```

### Interesados
```json
{
    "tipo_documento": "Cedula_Ciudadania|NIT|...",
    "numero_documento": "string",
    "primer_nombre": "string",
    "segundo_nombre": "string", // opcional
    "primer_apellido": "string",
    "segundo_apellido": "string", // opcional
    "sexo": "Masculino|Femenino",
    "razon_social": "string", // para personas jurídicas
    "tipo_interesado": "Persona_Natural|Persona_Juridica"
}
```

### Fuente Administrativa (Opcional)
```json
{
    "tipo": "Escritura_Publica|Resolucion|...",
    "ente_emisor": "Notaria|Alcaldia|...",
    "numero_documento": "string",
    "fecha_documento_fuente": "YYYY-MM-DD",
    "estado_disponibilidad": "Disponible"
}
```

## Estados de Asignación

- **Pendiente**: Estado inicial, permite procesamiento
- **En_proceso**: En procesamiento, permite operaciones  
- **Revision**: Completado exitosamente, en revisión
- **Asignado**: Asignado para procesamiento

## Errores Comunes

### Error 400 - Bad Request
- Datos de validación incorrectos
- Radicado no existe
- Asignación no existe
- Inconsistencia en tipo de mutación

### Error 403 - Forbidden
- Usuario sin permisos
- Usuario no es el analista asignado
- Estado de asignación no permite operación

### Error 404 - Not Found
- Asignación no encontrada para consulta de estado

### Error 500 - Internal Server Error
- Error en procesamiento de mutación
- Error de base de datos
- Error inesperado del sistema

## Ejemplo de Uso Completo

```javascript
// 1. Autenticarse (obtener JWT token)
const response = await fetch('/auth/login/', {
    method: 'POST',
    headers: {
        'Content-Type': 'application/json',
    },
    body: JSON.stringify({
        username: 'analista1',
        password: 'password123'
    })
});

// 2. Procesar mutación
const mutacionResponse = await fetch('/api/mutacion/procesar/', {
    method: 'POST',
    headers: {
        'Content-Type': 'application/json',
    },
    credentials: 'include', // Para incluir cookies JWT
    body: JSON.stringify({
        radicado_id: 123,
        asignacion_id: 456,
        mutacion: {
            tipo_mutacion: "Mutacion_Primera_Clase.Cambio_Propietario",
            predios: [{
                npn: "12345678901234567890123456789",
                interesados: [{
                    tipo_documento: "Cedula_Ciudadania",
                    numero_documento: "1234567890",
                    primer_nombre: "Juan",
                    primer_apellido: "Pérez",
                    sexo: "Masculino",
                    tipo_interesado: "Persona_Natural"
                }]
            }]
        }
    })
});

// 3. Consultar estado
const estadoResponse = await fetch('/api/mutacion/estado/456/', {
    credentials: 'include'
});
```

## Notas Importantes

1. **Transaccionalidad**: Si ocurre un error durante el procesamiento, se revierten los cambios (rollback)
2. **Logs**: Todos los errores se registran en los logs del sistema para debugging
3. **Performance**: Use `select_related` para optimizar consultas de base de datos
4. **Seguridad**: Todas las validaciones de permisos se realizan a nivel de base de datos

## Extensibilidad

Para agregar nuevos tipos de mutación:

1. Crear nueva clase en `/mutacion/incorporacion_[tipo].py`
2. Implementar método `incorporar_[tipo]()`
3. Agregar caso en `_procesar_mutacion()` de `ProcesarMutacionView`
4. Actualizar documentación

```python
# Ejemplo para Segunda clase
elif mutacion_tipo == 'Segunda':
    return self._procesar_mutacion_segunda(mutacion_data, instance_resolucion)
``` 