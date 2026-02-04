## Documentación del código PHP

El proyecto utiliza PHPDocumentor para generar documentación automática del código.

### Archivo documentado
- php/conexion.php

### Formato DocBlock
Se añadieron comentarios con:
- Descripción de la clase
- Propiedades con @var
- Método conectar() con @return y @throws

### Generación de documentación
Comando utilizado:
sudo phpdoc -d php -t docs --template=clean

### Resultado
La documentación se genera en la carpeta docs/ y contiene:
- index.html
- Archivos CSS y JS
- Diagramas y recursos
