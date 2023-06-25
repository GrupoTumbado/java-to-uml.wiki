Estas instrucciones te guiarán para obtener una instancia lista para producción de Java to UML y ponerla en funcionamiento para atender a tus usuarios.
Java to UML utiliza springboot para iniciar un servidor REST, con el cual podemos enviar y recibir información a través de un simple API.

## Requisitos previos

## Java Development Kit 11
JDK11 debe estar instalado en el servidor que va a ejecutar Java to UML. 

# Obteniendo el código

Existen dos formas principales de obtener una copia de Java to UML.

## Usando los binarios compilados

Dirigite a la sección de [releases](https://github.com/GrupoTumbado/java-to-uml/releases) y descarga el JAR compilado.

## Compilando el código

También puedes [descargar el código](https://github.com/GrupoTumbado/java-to-uml.git) directamente desde GitHub y compilarlo tú mismo.

# Ejecutando el programa
Para ejecutar el programa simplemente hay que utilizar el comando
```
java -jar java-to-uml.jar
```

Recomendamos utilizar PM2 para manejar de manera automática el servidor de Java