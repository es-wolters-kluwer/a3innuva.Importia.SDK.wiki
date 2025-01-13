## Objetivo de a3innuva.Importia.SDK

En Wolters Kluwer nos gusta colaborar con nuestros socios y clientes participando en todos sus retos y por eso hemos creado [a3innuva.Importia.SDK](https://github.com/es-wolters-kluwer/a3innuva.Importia.SDK) con el objetivo de facilitar las migraciones de datos desde aplicaciones on premises o las integraciones con aplicaciones cloud que no usan nuestras APIs públicas. 

Para ello hemos definido un formato de fichero que sustituye a Suenlace y facilita la [integración de datos con las aplicaciones de contabilidad de a3innuva](https://a3responde.wolterskluwer.es/documentos/a3innuva-importia/trabajar-con-a3innuva-importia.html). 
Actualmente es posible crear un fichero de migración con datos de plan contable (cuentas y niveles), asientos, facturas expedidas y facturas recibidas, pronto el tipo de entidades disponibles crecera para facilitar el salto a la suite a3Innuva desde las aplicaciones de terceros. 

El [formato del fichero](https://github.com/es-wolters-kluwer/a3innuva.Importia.SDK/wiki/Ejemplo-de-fichero-a3innuva.Importia-de-facturas-expedidas) a3innuva se compone de una cabecera con información común relativa al tipo de importación, su origen, la versión de la suite, la empresa destino, el ejercicio fiscal y opcionalmente el fichero o ruta de la información usada como fuente y una lista de entidades. La estructura del fichero es de tipo json y hay que tener en cuenta que aunque el fichero a3innuva.Importia usa lenguaje moderno esta pensado para escenarios similares a los de Suenlace para facilitar la transición, por lo que aparecen algunos campos que sirven para mantener la coherencia a la hora de migrar la información. 

## Contenido del SDK
* [Definición de estructuras](https://www.nuget.org/packages/a3innuva.Importia.SDK.Interfaces/) en .net. 
* Configuración de la [serialización](https://www.nuget.org/packages/a3innuva.Importia.SDK.Serialization/).
* [Validaciones](https://www.nuget.org/packages/a3innuva.Importia.SDK.Implementations/) necesarias.
* Conjunto de [extensiones](https://www.nuget.org/packages/a3innuva.Importia.SDK.Extensions/) para facilitar la creación del fichero.

## Versiones .net soportadas

| Framework version| Última versión soportada| Versiones soportadas            |
| ---------------- |:-----------------------:| :-----------------------------: |
| .Net 9           | 9.0                     | net9.0                          |
| .Net 8           | 8.0                     | net8.0                          |
| .Net 6           | 6.0                     | net6.0                          |
| .Net 5           | 5.0                     | net5.0                          |
| .Net Standard    | 2.1                     | netstandard2.0;netstandard2.1   |
| .Net Core        | 3.1                     | netcoreapp3.1                   |
| .Net Framework   | 4.8                     | net451;net461;net471;net48 |

## Versión de a3innuva.Importia soportada en la suite a3innuva

| Paquete                              | Versión                 | 
| ------------------------------------ |:-----------------------:| 
| a3innuva.Importia.SDK.Interfaces     | 2.35.0                   | 
| a3innuva.Importia.SDK.Implementation | 2.35.0                   | 
| a3innuva.Importia.SDK.Serialization  | 2.35.0                   | 
| a3innuva.Importia.SDK.Extensions     | 2.35.0                   | 

Cuando generes un fichero a3innuva.Importia es importante que lo hagas usando la versión soportada en la suite para garantizar la compatibilidad y que tu información es importada correctamente en la contabilidad.

## ¿Cómo puedo conocer los cambios y nuevas funcionalidades?

En la pagina del [proyecto de a3innuva.Importa](https://github.com/es-wolters-kluwer/a3innuva.Importia.SDK/projects/1) podrás seguir el estado de las nuevas funcionalidades y correcciones de bugs que estamos realizando. Cuando lancemos una nueva versión publicaremos un aviso en la wiki. 

Creemos que es importante mantener la compatibilidad para facilitar el desarrollo de software de nuestros socios y clientes, pero a veces es necesario realizar cambios profundos para mejorar. Cuando planifiquemos una versión que rompe con las anteriores incrementaremos el primer digito del versionado y por supuesto daremos tiempo suficiente para realizar el cambio.

Puedes consultar las release notes [aquí](https://github.com/es-wolters-kluwer/a3innuva.Importia.SDK/wiki/Releases-notes).

## ¿Dónde puedo ver un ejemplo?

Si quieres ver cómo puedes convertir tus datos al formato de a3innuva.Importia puedes consultar [esta aplicación de ejemplo](https://github.com/es-wolters-kluwer/TutorialA3innuvaImportia) en la que se muestra cómo crear las estructuras, validarlas, serializarlas y generar el fichero comprimido. 

## ¿Qué más ayuda necesito?

Es posible que estés creando un fichero de a3innuva.Importia desde un lenguaje o tecnología que no te permite usar directamente el SDK (.net framework, .net Core, .net 5) pero necesitas validar el contenido antes de subirlo a a3innuva.Importia, para ello tienes disponible esta [aplicación de validación](https://github.com/es-wolters-kluwer/a3innuva.Importia.Validations) ([consola .net 3.1 para todos los sistemas Windows, Linux, Mac](https://github.com/es-wolters-kluwer/a3innuva.Importia.Validations/releases))

## ¿Cómo puedo reportar errores o peticiones?

A3innuva.Importia es un proyecto publico y colaborativo, si necesitas ponerte en contacto con nosotros puedes hacerlo usarlo los canales habituales (customer support, comerciales, etcétera) o bien participar directamente a través de los [issues](https://github.com/es-wolters-kluwer/a3innuva.Importia.SDK/issues). 

## FAQ

Puedes consultar el [FAQ de a3innuva.Importia](https://github.com/es-wolters-kluwer/a3innuva.Importia.SDK/wiki/FAQ)
