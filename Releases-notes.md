* Versión 2.42.0 09/10/2025 : Added more properties to Client/Provider migration
* Versión 2.39.0 23/09/2025 : Added code of new IGIC transaction
* Versión 2.38.0 06/02/2025 : 🔥 Eliminados el orígen a3asesor nomina
* Versión 2.35.0 13/01/2025 : 🚀 Añadido soporte para .net9
* Versión 2.32.0 26/04/2024 : ✨ .net 8 supported
* Versión 2.31.0 07/02/2024 : Se añaden TaxCodes a los WithHoldings 
* Versión 2.30.0 14/06/2023 : Se eliminan validaciones de TypeOfTax para factura recibida y emitida
* Versión 2.29.0 29/03/2023 : Se añaden ValidateDescription & ValidateDuaDocumentId
* Versión 2.28.0 28/03/2023 : Se añaden ValidateAdditionalData y ValidateMaturities
* Versión 2.27.0 25/03/2023 : Agregadas validaciones para AdditionalData in Input and Output invoices
* Versión 2.26.0 24/03/2023 : Añadido retorno de motivos de error en MigrationInfo
* Versión 2.25.0 08/03/2023 : Se añaden validaciones de baseAmountZero de facturas
* Versión 2.24.0 30/01/2023 : Se añaden validaciones adicionales a TaxCode
* Versión 2.22.0 27/01/2023 : Se añaden TaxCode opcionales para facturas
* Versión 2.16.1 23/03/2022 : Eliminadas operaciones duplicadas para facturas emitidas y recibidas
* Versión 2.15.0 13/01/2022 : En los datos adicionales, los valores de las propiedades TypeOfDocument y Fundamental (las combos) estaban como unos enumerados y ahora son unos códigos decididos por negocio.
* Versión 2.14.1 22/12/2021 : Fix validaciones de los datos adicionales de las facturas (Los documentos inicial y final pueden ser nulos).
* Versión 2.14.0 14/12/2021 : Añadidos los datos adicionales de las facturas.
* Versión 2.13.0  03/12/2021 : Añadido soporte para .net6.0, desechado soporte para .netFramework4.0
* Versión 2.12.2 02/12/2021 : Corregido un error en el formato del nombre de assembly en el a3innuvaSerializationBinder para las opciones por defecto de serialización
* Versión 2.12.1 29/09/2021 : Añadidas validaciones en el formato de las fechas
* Versión 2.12.0 03/09/2021 : Se añade nuevo tipo de origen de importación (A3Factura)
* Versión 2.11.3 16/07/2021 : Serialización segura al usar el nuget a3innuva.importia.Serialization.
* Versión 2.11.2 04/05/2021 : El campo baseAccount ahora se llama CounterPart. Se añade el campo CounterPartDescription.
* Versión 2.11.1 30/04/2021 : Validación del tipo de importacion y si contenido.
* Versión 2.11.0 29/04/2021 : Cuenta de contrapartida en las lineas de factura.
* Versión 2.10.0 06/04/2021 : Marca de contabilización para vencimientos.
* Versión 2.09.0 12/03/2021 : Desglose de vencimientos en la factura.
* Versión 2.08.3 17/03/2021 : Fix nuevas operaciones de tipo exento para IGIC.
* Versión 2.08.2 12/03/2021 : Añadidas nuevas operaciones de tipo exento para IGIC.
* Versión 2.08.1 26/02/2021 : Version inicial.