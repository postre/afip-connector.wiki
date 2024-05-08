## Instalación

Creamos la carpeta de proyecto o nos paramos en el proyecto con el cual querramos conectarnos con AFIP.

```bash

git clone https://github.com/postre/afip-connector.git .

```

no te olvides de poner el ` . ` al final.

## Estructura

```md
tu-proyecto
├── AfipConnector
│   ├── Afip
│   ├── Exceptions
│   ├── Models
│   ├── Traits
│   └── autoload.php
├── cert
├── examples
├── wsdl
├── xml
└── .AfipConnector_example
```
- **AfipConnector**: Contiene la librería en si y el autoload.php
- **cert**: aca tenes que poner los certificados.  
- **examples**: ejemplos funcionales de cada servicio
- **wsdl**: archivos de AFIP
- **xml**: acá se crearan subcarpetas con los xml de transacciones por punto de venta y servicio
- **.AfipConnector_example**: archivo de configuración


