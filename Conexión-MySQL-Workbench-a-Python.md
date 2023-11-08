## Requisitos

Para conectar MySQL a Workbench, debes seguir varios pasos y asegurarte de que cumples con ciertos requisitos:

Descarga e Instalación:

* Descarga MySQL Workbench desde la página oficial de MySQL.
* Elige la versión adecuada para tu sistema operativo.
* Sigue los pasos de instalación que se muestran durante el proceso​ (https://mysqlya.com.ar/tecnologia/requisitos-mysql-workbench/)

### Para usuarios Linux Ubuntu:

Pueden hacer el proceso desde el terminal guiados de este video: https://youtu.be/KM2y_BeDxGg?si=55n2Q24u59Ml1xmf

- Al momento de conseguir esta instalación, si te aparece algun error al darle click a a base de datos en mi caso en el cuadro donde dice *Local instance 3306*, ahí deberias ingresar contraseña. Si te aparece errores es posible que sea que no le hayas dado los permisos requeridos.

![Captura desde 2023-11-08 07-35-58](https://github.com/juan1031/Bases_de_Datos/assets/98434713/ef0416ae-61c7-4a3c-80f4-99966494212a)

- El siguiente paso seria crear una base de datos dentro de nuestro servidor, le das al servidor, entras con tu contraseña y así queda.

![Captura desde 2023-11-08 07-46-04](https://github.com/juan1031/Bases_de_Datos/assets/98434713/4bf34463-a532-43e8-8923-d19218ba11df)

Ya en la salida se creo la base de datos **dbmysql**

## Pasos de Conexión en python

`!pip install mysql-connector-python  # Empezamos descargando la libreria para la conexión`

### Importamos librerias

`import mysql.connector`

### Proceso de conexión

`conexion = mysql.connector.connect(user='root', 
                                   password='1234', 
                                   host='localhost', 
                                   database='bdmysql', 
                                   port='3306')`

`print(conexion) # Observamos el objeto creado por la conexión`

Debe aparecer como salida un obejto: `<mysql.connector.connection_cext.CMySQLConnection object at 0x7fa2e811c790>`