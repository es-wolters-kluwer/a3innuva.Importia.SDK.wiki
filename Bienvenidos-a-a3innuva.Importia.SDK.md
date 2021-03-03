## Objetivo 

En Wolters Kluwer nos gusta colaborar con nuestros socios y clientes participando en todos sus retos y por eso hemos creado [a3innuva.Importia.SDK](https://github.com/es-wolters-kluwer/a3innuva.Importia.SDK) con el objetivo de facilitar las migraciones de datos desde aplicaciones on premises o las integraciones con aplicaciones cloud que no usan nuestras APIs públicas. 

Para ello hemos definido un formato que sustituye a Suenlace y facilita la integración de datos con las aplicaciones de contabilidad de a3innuva. 
Actualmente es posible crear un fichero de migración con datos de plan contable, asientos, facturas expedidas y facturas recibidas, pronto el tipo de entidades disponibles ira creciendo. 

## Contenido
* [Definición de estructuras](https://www.nuget.org/packages/a3innuva.Importia.SDK.Interfaces/) en .net. 
* Configuración de la [serialización](https://www.nuget.org/packages/a3innuva.Importia.SDK.Serialization/).
* [Validaciones](https://www.nuget.org/packages/a3innuva.Importia.SDK.Implementations/) necesarias.
* Conjunto de [extensiones](https://www.nuget.org/packages/a3innuva.Importia.SDK.Extensions/) para facilitar la creación del fichero.

## Versiones soportadas

![](https://user-images.githubusercontent.com/79579659/109793501-04b41400-7c15-11eb-89e4-c8e4f0a90edc.png)

## ¿Dónde puedo ver un ejemplo?

Si quieres ver cómo puedes convertir tus datos al formato de a3innuva.Importia puedes consultar [esta aplicación de ejemplo](https://github.com/es-wolters-kluwer/TutorialA3innuvaImportia) en la que se muestra cómo crear las estructuras, validarlas, serializarlas y generar el fichero comprimido. 

## ¿Qué más ayuda necesito?

Es posible que estés creando un fichero de a3innuva.Importia desde un lenguaje o tecnología que no te permite usar directamente el SDK (.net framework, .net Core, .net 5) pero necesitas validar el contenido antes de subirlo a a3innuva.Importia, para ello tienes disponible esta [aplicación de validación](https://github.com/es-wolters-kluwer/a3innuva.Importia.Validations/actions) (WPF de momento, pronto en consola .net 3.1 para todos los sistemas Windows, Linux, Mac)

## ¿Cómo puedo reportar errores o peticiones?

A3innuva.Importia es un proyecto publico y colaborativo, si necesitas ponerte en contacto con nosotros puedes hacerlo usarlo los canales habituales (customer support, comerciales, etcétera) o bien participar directamente a través de los [issues](https://github.com/es-wolters-kluwer/a3innuva.Importia.SDK/issues). 
