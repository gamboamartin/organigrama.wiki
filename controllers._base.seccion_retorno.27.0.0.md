## seccion_retorno

Esta función recibe el nombre de una tabla como parámetro y devuelve el mismo nombre de tabla, a menos que se haya enviado un valor diferente para la sección de retorno mediante POST. Retorna el nombre de la tabla si el parámetro proporcionado no está vacío, o un mensaje de error si está vacío. 



### Signatura

```php
private function seccion_retorno(string $tabla): string|array
```
### Parámetros
**$tabla** (string): El nombre de la tabla.


### Retorna
* **string|array**:   El nombre de la tabla si el parámetro proporcionado es válido, o un mensaje de error si el nombre de la tabla está vacío.

### Explicación Detallada

1. **Validación del nombre de la tabla**:
   - Se utiliza la función `trim()` para eliminar espacios en blanco alrededor del nombre de la tabla.
   - Se verifica si el nombre de la tabla está vacío. Si lo está, se devuelve un mensaje de error utilizando el objeto `error`.

2. **Obtención de la sección de retorno**:
   - Si se ha enviado un valor para la sección de retorno mediante POST (`$_POST['seccion_retorno']`), se asigna ese valor a la variable `$seccion_retorno`.

3. **Retorno**:
   - Si el nombre de la tabla no está vacío y no se ha enviado un valor diferente para la sección de retorno, se retorna el nombre de la tabla.
   - Si el nombre de la tabla no está vacío pero se ha enviado un valor diferente para la sección de retorno, se retorna ese valor.
   - En caso de que el nombre de la tabla esté vacío, se retorna un mensaje de error indicando que la tabla está vacía.

### Ejemplos
```php
```php
// Ejemplo 1: Nombre de tabla válido
$tabla1 = 'mi_tabla';
$resultado1 = seccion_retorno($tabla1);

echo "El nombre de la tabla es: $resultado1";

// Ejemplo 2: Nombre de tabla vacío
$tabla2 = '';
$resultado2 = seccion_retorno($tabla2);

echo "Mensaje de error:";
print_r($resultado2);

// Ejemplo 3: Nombre de tabla con sección de retorno enviada por POST
$_POST['seccion_retorno'] = 'otra_seccion';
$tabla3 = 'mi_tabla';
$resultado3 = seccion_retorno($tabla3);

echo "El nombre de la tabla con sección de retorno es: $resultado3";

```

### Código de la Función
```php
private function seccion_retorno(string $tabla): string|array
    {
        $tabla = trim($tabla);
        if($tabla === ''){
            return $this->error->error(mensaje: 'Error tabla esta vacia',data:  $tabla, es_final: true);
        }
        $seccion_retorno = $tabla;
        if(isset($_POST['seccion_retorno'])){
            $seccion_retorno = $_POST['seccion_retorno'];
        }
        return $seccion_retorno;
    }
```