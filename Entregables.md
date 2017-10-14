# Entregables

# Proyecto 1 - WSDL
Para este proyecto se pretende llevar acabo los siguientes diagramas

**Diagrama Casos de Uso**
<p align="center">
  <img src="https://github.com/PUJWebServices1730/JaveArticulos/blob/master/Jave_Articulos_DCU.png" width="700" alt = "diagrama"/>
</p>

**Diagrama de Clases**
<p align="center">
  <img src="" width="700" alt = "diagrama"/>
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
<br>
Es creado como Web Service con un Web method llamado autenticarse que recibe un correo y una contraseña y autentica a partir del objeto de autenticación.

  #### API Usuario
  #### API Submision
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
### Revisión.
### Submisión.
### Usuario.
```
Main
```
   

 https://github.com/jhonan18/Web-Server-Soap.git
---