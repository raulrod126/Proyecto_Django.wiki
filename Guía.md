Máquina Virtual
- ls
- virtualenv env
- python 3 -m venv .env "creamos entorno virtual en python3 con el . lo ocultamos"
- ls -al "visualizamos los archivos ocultos"
- source env/bin/activate
- deactivate "desactiva entorno virtual"
- pip freeze "vemos las librerías instaladas en nuestro entorno virtual activo"
- pip Install Django

Iniciar Proyecto Django
- Django-admin.py startproject frikr . # El (.) es para que no cree una carpeta frikr adicional.
- Django-admin.py startproject platzigram .

- Python3 manage.py runserver

En el browser colocamos localhost:8000

22/09/18
- al ingresar por terminal hay que activar el entorno virtual

source env/bin/activate

- Luego levantamos el servidor

Python3 manage.py runserver

01/10/18 - Base de Datos

python3 manage.py migarte  Actualiza la base de datos

Para ejectar Shell de Python
python3 manage.py shell

Una vez dentro del shell de la aplicación
from posts.models import User

pablo = User.objects.create(
     email = 'aaaa@gmail.com',
     password = '1234',
     first_name = 'Roberto',
     last_name = 'Rodri'
)

Una vez actualizado el valor en la base de datos 

podemos consultar el objeto pablo para los valores asignados
 - pablo.id / pablo.pk o pablo.email

Para modificar una valor en la clase
pablo.email = 'pollita@iseguros.com

pablo.save()
