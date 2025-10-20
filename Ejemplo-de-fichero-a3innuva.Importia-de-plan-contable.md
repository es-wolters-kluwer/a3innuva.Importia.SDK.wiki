```json
{
    "$type": "a3innuva.TAA.Migration.SDK.Implementations.MigrationSet, a3innuva.TAA.Migration.SDK.Implementations",
    "Info": {
        "$type": "a3innuva.TAA.Migration.SDK.Implementations.MigrationInfo, a3innuva.TAA.Migration.SDK.Implementations",
        "VatNumber": "XXXXXXX",
        "Year": 0,
        "Type": 2,
        "Origin": 90,
        "FileName": "XXXXXXX_Plan_Contable.json",
        "Version": "2.0"
    },
    "Entities": {
        "$type": "a3innuva.TAA.Migration.SDK.Interfaces.IMigrationEntity[], a3innuva.TAA.Migration.SDK.Interfaces",
        "$values": [{
                "$type": "a3innuva.TAA.Migration.SDK.Implementations.Account, a3innuva.TAA.Migration.SDK.Implementations",
                "Code": "4030000030",
                "Description": "Cliente sin datos ampliados",
                "Name": "Sin datos, S.L.",
                "VatNumber": "XXXXXXXX",
                "PostalCode": "00000",
                "VatType": 2,
                "Id": "b41d8e3f-2b78-484c-b1f1-8711768c1912",
                "Line": 5
        },
        {
                "$type": "a3innuva.TAA.Migration.SDK.Implementations.Account, a3innuva.TAA.Migration.SDK.Implementations",
                "Code": "4030000826",
                "Description": "Proveedor configurado",
                "VatType": 0,
                "Partner": {
                    "$type": "a3innuva.TAA.Migration.SDK.Implementations.Partner, a3innuva.TAA.Migration.SDK.Implementations",
                    "VatType": 2,
                    "Taxation": 2,
                    "Name": "Configurado, S.L.",
                    "VatNumber": "YYYYYYYY",
                    "PostalCode": "00000",
                    "CountryCode": "",
                    "HasSurchage": false,
                    "CounterPartAccountCode": "6000000000",
                    "TaxCode": "General",
                    "TransactionCode": "OP_INT",
                    "WithHoldingCode": "SIN_RET",
                    "MaturitiesFirstPaymentDay": 1,
                    "MaturitiesSecondPaymentDay": 3,
                    "MaturitiesPaymentType": 10,
                    "MaturitiesPeriodicityDescription": "Vtos. a 30/60",
                    "MaturitiesPeriodicity": [30,60],
                    "MaturitiesAccountCode": "6000000000"
                },
                "Id": "b41d8e3f-2b78-484c-b1f1-8711768c1442",
                "Line": 1
            }
        ]
    }
}
```