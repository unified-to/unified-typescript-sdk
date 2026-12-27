<!-- Start SDK Example Usage [usage] -->
```typescript
import { UnifiedTo } from "@unified-api/typescript-sdk";

const unifiedTo = new UnifiedTo({
  security: {
    jwt: "<YOUR_API_KEY_HERE>",
  },
});

async function run() {
  const result = await unifiedTo.accounting.createAccountingAccount({
    accountingAccount: {
      balance: 12092,
      createdAt: new Date("2022-07-03T17:57:07.391Z"),
      currency: "CAD",
      customerDefinedCode: "6170",
      description: "Comedo vilitas harum cupiditate animus quo iste.",
      id: "817245c6-d4fa-44f1-8924-ee0f104c8dcf",
      isPayable: false,
      metadata: [],
      name: "Savings Account",
      status: "ARCHIVED",
      taxonomy: [
        {
          originalType: "peccatus",
          type: "SUBGROUP",
          value: "vesper",
        },
      ],
      type: "ACCOUNTS_RECEIVABLE",
      updatedAt: new Date("2023-08-23T20:41:46.534Z"),
    },
    connectionId: "<id>",
  });

  console.log(result);
}

run();

```
<!-- End SDK Example Usage [usage] -->