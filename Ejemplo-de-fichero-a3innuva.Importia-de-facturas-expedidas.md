```json
{
  "$type": "a3innuva.TAA.Migration.SDK.Implementations.MigrationSet, a3innuva.TAA.Migration.SDK.Implementations",
  "Info": {
    "$type": "a3innuva.TAA.Migration.SDK.Implementations.MigrationInfo, a3innuva.TAA.Migration.SDK.Implementations",
    "VatNumber": "D95753067",
    "Year": 2020,
    "Type": 3,
    "Origin": 10,
    "FileName": "C:\\OnPremisesApp\\D95753067_Expedidas_2020.csv",
    "Version": "2.0"
  },
  "Entities": {
    "$type": "a3innuva.TAA.Migration.SDK.Interfaces.IMigrationEntity[], a3innuva.TAA.Migration.SDK.Interfaces",
    "$values": [
      {
        "$type": "a3innuva.TAA.Migration.SDK.Implementations.OutputInvoice, a3innuva.TAA.Migration.SDK.Implementations",
        "Id": "53d32e79-1e89-432c-a585-5d533301da89",
        "Line": 1,
        "Source": "eco",
        "InvoiceDate": "2020-01-15T00:00:00Z",
        "JournalDate": "2020-01-15T00:00:00Z",
        "InvoiceNumber": "1",
        "Lines": {
          "$type": "a3innuva.TAA.Migration.SDK.Interfaces.IOutputInvoiceLine[], a3innuva.TAA.Migration.SDK.Interfaces",
          "$values": [
            {
              "$type": "a3innuva.TAA.Migration.SDK.Implementations.OutputInvoiceLine, a3innuva.TAA.Migration.SDK.Implementations",
              "Id": "654dc45b-4152-4ef1-b3ab-bfd29edd4d41",
              "Line": 1,
              "Index": 0,
              "BaseAmount": 850,
              "TaxAmount": 59.5,
              "TaxSurchargeAmount": 0,
              "TaxDeductibleAmount": 59.5,
              "TaxDeductibleSurchargeAmount": 0,
              "WithHoldingPercentage": 0,
              "WithHoldingAmount": 0,
              "Transaction": "OP_INT"
            },
            {
              "$type": "a3innuva.TAA.Migration.SDK.Implementations.OutputInvoiceLine, a3innuva.TAA.Migration.SDK.Implementations",
              "Id": "6ceeff71-dfd2-44f0-b9dc-cfbc7096957a",
              "Line": 2,
              "Index": 0,
              "BaseAmount": 120,
              "TaxSurchargeAmount": 0,
              "TaxDeductibleSurchargeAmount": 0,
              "WithHoldingPercentage": 0,
              "WithHoldingAmount": 0,
              "Transaction": "OP_INT"
            },
            {
              "$type": "a3innuva.TAA.Migration.SDK.Implementations.OutputInvoiceLine, a3innuva.TAA.Migration.SDK.Implementations",
              "Id": "a158bf98-a070-4460-898c-7ce325d2b7ca",
              "Line": 3,
              "Index": 0,
              "BaseAmount": 321.6,
              "TaxAmount": 0,
              "TaxSurchargeAmount": 0,
              "TaxDeductibleAmount": 0,
              "TaxDeductibleSurchargeAmount": 0,
              "WithHoldingPercentage": 19,
              "WithHoldingAmount": 61.1,
              "Transaction": "OP_INT",
              "WithHolding": "CIN_ARR"
            }
          ]
        },
        "PartnerName": "Pablo Escobar",
        "VatNumber": "66335599V",
        "PartnerAccount": "43000001",
        "IsCorrective": false,
        "VatType": 0,
        "AccountingAffected": false,
        "PendingAmount": 1290,
        "SatisfiedAmount": 0
      }
    ]
  }
}
```