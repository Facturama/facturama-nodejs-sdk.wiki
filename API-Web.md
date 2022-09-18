# Operaciones generales del CFDI

## Clientes
### Crear Nuevo Cliente

```javascript
Facturama.Clients.Create(
    client,
    (response) => {
      console.log(response);
    },
    (e) => {
      console.log("Error:" + e);
    }
  );

```

### Listar Clientes

```javascript

  Facturama.Clients.List((response) => {
    console.log(response);
  });

```

### Eliminar Clliente

```javascript

  var Id_client = "y3q-RGcHopKpekP1z-zWZQ2";
  Facturama.Clients.Remove(
    Id_client,
    (response) => {
      console.log(response);
    },
    (e) => {
      console.log(e);
    }
  );

```

### Editar Cliente

```javascript

    var Id_client = "YVoZroGx4koDU0W3TiOTCw2";
    Facturama.Clients.Get(
        Id_client, 
        (response) => {
        console.log(response);

        //Actualizar correo
        response.Email = "1111@correo.com";
        var clienteUpdate = response;

        Facturama.Clients.Update(
            Id_client,
            clienteUpdate,
            (response) => {
                console.log("Completo");
            },
            (e) => {
                console.log("Error al actualzar " + e);
            });
  });

```
### Obtener cliente filtrado por RFC

```javascript




```

### Obtener cliente filtrado por ID

```javascript

```

## Productos
### Agregar Producto

```javascript

```

### Listar Productos

```javascript

```

### Obtener producto por ID

```javascript

```

### Eliminar Producto

```javascript

```

## Lugares de Expedición

### Crear nueva sucursal (branch office)

```javascript

```


### Listar sucursales

```javascript

$params = [];
$result = $facturama->get('api/BranchOffice', $params);
printf('<pre>%s<pre>', var_export($result, true));

```

## CFDI 3.3
### Tipo Ingreso

```javascript

```

### Tipo Egreso

```javascript

```

## CFDI 4.0
### Tipo Ingreso

```javascript


```

## Cancelar CFDI
Consulta la guía en el siguiente link: https://apisandbox.facturama.mx/guias/api-web/cfdi/cancelacion

Datos en parametros:
type=(issued | payroll)
motive=(01 | 02 | 03 | 04)
uuidReplacement=(UUID | null)


```javascript


```
## Descargar factura

```javascript


```

## Cancelar Retenciones

```javascript


```


## Obtener CFDI con keyword
```javascript

```
## Enviar CFDI por email
```javascript

```
