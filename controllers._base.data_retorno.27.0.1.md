## data_retorno

Este método obtiene los datos de retorno basados en el nombre de la tabla.


### Signatura

```php
final public function data_retorno(string $tabla): array|stdClass
```
### Parámetros
**$tabla** (string): El nombre de la tabla.


### Retorna
* **array|stdClass**:   Retorna un objeto que contiene la sección de retorno y el ID de retorno inicializado, o un mensaje de error si el nombre de la tabla está vacío.

### Explicación Detallada

1. **Validación del nombre de la tabla**:
   - Se utiliza la función `trim()` para eliminar espacios en blanco alrededor del nombre de la tabla.
   - Se verifica si el nombre de la tabla está vacío. Si lo está, se retorna un mensaje de error utilizando el objeto `error`.

2. **Obtención de la sección de retorno**:
   - Se llama al método `seccion_retorno` para obtener la sección de retorno basada en el nombre de la tabla.

3. **Manejo de errores de la sección de retorno**:
   - Se verifica si hubo errores al obtener la sección de retorno. En caso afirmativo, se retorna un mensaje de error.

4. **Obtención del ID de retorno inicializado**:
   - Se llama al método `id_retorno_init` para obtener el ID de retorno inicializado.

5. **Manejo de errores del ID de retorno**:
   - Se verifica si hubo errores al obtener el ID de retorno. En caso afirmativo, se retorna un mensaje de error.

6. **Creación del objeto de datos**:
   - Se crea un objeto `stdClass` para almacenar la sección de retorno y el ID de retorno.

7. **Asignación de valores al objeto de datos**:
   - Se asignan la sección de retorno y el ID de retorno al objeto de datos.

8. **Retorno**:
   - Se retorna el objeto de datos que contiene la sección de retorno y el ID de retorno.

### Ejemplos
```php
// Ejemplo: Obtención de datos de retorno
$tabla = 'mi_tabla';
$resultado = $objeto->data_retorno($tabla);

echo "Los datos de retorno son: ";
print_r($resultado);

```

### Código de la Función
```php
final public function data_retorno(string $tabla): array|stdClass
    {
        $tabla = trim($tabla);
        if($tabla === ''){
            return $this->error->error(mensaje: 'Error tabla esta vacia',data:  $tabla, es_final: true);
        }

        $seccion_retorno = $this->seccion_retorno(tabla: $tabla);
        if(errores::$error){
            return $this->error->error(mensaje: 'Error al obtener seccion_retorno',data:  $seccion_retorno);
        }

        $id_retorno = $this->id_retorno_init();
        if(errores::$error){
            return $this->error->error(mensaje: 'Error al obtener id_retorno',data:  $id_retorno);
        }
        $data = new stdClass();

        $data->seccion_retorno = $seccion_retorno;
        $data->id_retorno = $id_retorno;

        return $data;

    }
```