Módulo de administración de la base de datos mediante el navegador web.

Para acceder a él se debe ingresar a la url: `/admin`

Por instancia de servidor hay un solo usuario, el cual es creado al momento de guardar los registros iniciales necesarios para la aplicación.

# Creación de usuario

Para ingresar al admin es necesario tener un usuario, el cual es creado antes de levantar el servidor.

#### Datos de usuario

Los datos del usuario se encuentran el archivo `config.py`

```python
class AdminUser():
    first_name = "Ejemplo Usuario"
    last_name = "Ejemplo Usuario"
    login = "Ejemplo_login"
    email = "Ejemplo_correo"
    password = "Ejemplo_pass"
```

#### Crear usuario en DB

Para que el usuario quede registrado en la base de datos, se debe ejecutar el siguiente comando:

```
$ python manage.py populate
```