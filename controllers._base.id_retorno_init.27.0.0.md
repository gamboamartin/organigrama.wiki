## id_retorno_init

Esta función inicializa el valor de retorno del ID basado en el valor enviado mediante POST. Retorna el valor de retorno del ID inicializado, utilizando el valor enviado mediante POST si está disponible, o asignando un valor predeterminado de -1 si no se proporciona ningún valor.


### Signatura

```php
private function id_retorno_init(): int
```
### Parámetros
**Sin parametros**


### Retorna
* **int**:  El valor de retorno del ID inicializado.

### Explicación Detallada

1. **Inicialización del valor de retorno**:
   - Se asigna un valor predeterminado de -1 a la variable `$id_retorno`.

2. **Obtención del valor del ID de retorno**:
   - Se verifica si se ha enviado un valor para el ID de retorno mediante POST (`$_POST['id_retorno']`).
   - Si se ha enviado un valor, se convierte a entero utilizando `(int)` y se asigna a la variable `$id_retorno`.

3. **Retorno**:
   - Se retorna el valor de `$id_retorno`, que puede ser el valor enviado mediante POST o -1 si no se proporciona ningún valor.

### Ejemplos
```php
// Ejemplo: Inicialización del ID de retorno
$id_retorno = id_retorno_init();
echo "El valor inicial del ID de retorno es: $id_retorno";

```

### Código de la Función
```php
private function id_retorno_init(): int
    {
        $id_retorno = -1;
        if(isset($_POST['id_retorno'])){
            $id_retorno = (int)$_POST['id_retorno'];
        }
        return $id_retorno;
    }
```