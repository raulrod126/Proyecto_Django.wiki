07/10/2018

pip install createsuperuser -->> raulrodriguez #zxcvbn12

pip install pillow

06/10/2018

python3 manage.py startapp Users

<<<>>><<<>>><<<>>><<<>>><<<>>><<<>>><<<>>><<<>>><<<>>><<<>>><<<>>>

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

python3 manage.py migrate  #Actualiza la base de datos

python3 manage.py makemigrations #Crea el archivo de migración en el proyecto. 

python3 manage.py migrate #Actualizamos la base de datos con los cambios pendientes.  

03/10/2018

python3 manage.py Shell # levanta el Shell de Python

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

arturo = User()


