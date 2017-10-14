# Entregables

# Proyecto 1 - WSDL
Para este proyecto se pretende llevar acabo los siguientes diagramas

**Diagrama Casos de Uso**
<p align="center">
  <img src="https://github.com/PUJWebServices1730/JaveArticulos/blob/master/Jave_Articulos_DCU.png" width="700" alt = "diagrama"/>
</p>

**Diagrama de Clases**
<p align="center">
  <img src="https://github.com/PUJWebServices1730/JaveArticulos/blob/master/Modelo%20de%20clases.png" width="700" alt = "diagrama"/>
</p>


**Diagrama de Componentes**
<p align="center">
  <img src="https://github.com/PUJWebServices1730/JaveArticulos/blob/master/ModeloDeComponentes.png" width="700" alt = "diagrama"/>
</p>


**Diagrama de Despliegue**
<p align="center">
  <img src="https://github.com/PUJWebServices1730/JaveArticulos/blob/master/Deployment%20Model.bmp" width="700" alt = "diagrama"/>
</p>


## Server Soap
  Este proyecto cuenta con los siguientes paquetes :

```
Componentes
```

Dentro de este paquete están las siguientes clases : 
  #### Componente Autenticación
  #### Componente Usuario
  #### Componente Submision
```
 API 
```

Dentro de este paquete están las siguientes clases : 
  #### API Auth
Es creado como Web Service con un Web method llamado autenticarse que recibe un correo y una contraseña y autentica al usuario a partir del objeto tipo Componente autenticación.

  #### API Usuario
Web service que expone tres métodos Crear Autor, crear Revisor, Usuario Tipo (devuelve la lista de usuarios que pertenecen a cierto tipo), cuya implementación está dada por los métodos de la clase Usuario Componente.

  #### API Submision
Web Service que expone los servicios crear articulo, crear submision, agregar Revisor, calificar submision, calcular Calificación. Servicios provistos por el Submision Componente.

```
Entities
``` 
Dentro de este paquete se encuentran la siguientes clases:
 #### Artículo.
Queries:
 * FindAll
 * FindByTitulo
 * FindByIdarticulo
 * FindByResumen
 * FindByPalabrasClave
Atributos:
 * Titulo
 * idArticulo
 * Resumen
 * palabrasClave
 * usuarioIdusuario
 * submisionLista
### Evento.
Queries:
 * FindAll
 * FindByIdEvento
 * FindByTema
 * FindByfechaInicio
 * FindByfechaFin
Atributos:
 * idEvento
 * tema
 * fechaInicio
 * fechaFin
 * usuarioLista
 * submisionLista
### Revisión.
Queries:
 * FindAll
 * FindByIdrevision
 * FindByCalificacion
 * FindByComentarios
Atributos:
 * idRevision
 * Calificación
 * Comentarios
 * submicionIdsumision (Submision type)
 * usuarioIdusuario (Usuario type)
### Submisión.
Queries:
 * FindAll
 * FindByIdsubmision
 * FindByEstado
 * FindByFechaSubida
Atributos:
 * idsumision
 * estado
 * fechaSubida
 * revisionList
 * articuloIdArticulo
 * eventoIdevento
 * usuarioIdUsuario

### Usuario.
Queries:
 * FindAll
 * FindByIdUsuario
 * FindByCorreo
 * FindByContraseña
 * FindByNombres
 * FindByApellidos
 * FindByFechaNacimiento
 * FindByTipo
 * Autenticación
Atributos:
 * idUsuario
 * correo
 * contraseña
 * nombres
 * apellidos
 * fechaNacimiento
 * tipo
 * revisionList
 * articuloList
 * submisionList
 * eventoIdEvento
```
Main
```
   

 https://github.com/jhonan18/Web-Server-Soap.git
---