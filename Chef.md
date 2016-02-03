## Chef: 
Automatización de tareas, para llevar administración compleja de diferentes servicios y dispositivos ya sean virtuales o físicos

# Instalación 
En Ubuntu
`aptitude install ruby chef`

En Fedora
`curl -L https://www.opscode.com/chef/install.sh | bash`
Con esto ya debemos tener instalado chef.

# Creando nuestra primera receta:
Con knife:
`knife cookbook create (Nombre de la receta) -C (Nombre del creador de la receta o copyright) -I (Licencia como gplv3, apache, etc)  -m correo electronico`

* Es importante rellenar todos los datos para que este alimente el archivo metadata el cual guarda la información asociada a la receta.
* Con este simple paso ya tenemos creada nuestra receta, todas las recetas son almacenadas en el directorio /var/chef/cookbook/
* knife nos crea una receta estandar la cual esta compuesta de varios ficheros y directorios: muy parecido a esto:


(Nom Receta)/ <br>
├── attributes <br>
├── CHANGELOG.md <br>
├── definitions <br>
├── files <br>
│   └── default <br>
├── libraries <br>
├── metadata.rb <br>
├── providers <br>
├── README.md <br>
├── recipes <br>
│   └── default.rb <br>
├── resources <br>
└── templates <br>
    └── default <br>



