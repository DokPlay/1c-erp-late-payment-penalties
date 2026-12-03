[Русская версия](README.ru.md)

# Late payment penalties for 1C:ERP

The extension accrues penalties on overdue customer invoices and lets an operator apply the balance to a customer order. It was built and tested on **1C:ERP 2.5.27.61** with **1C:Enterprise 8.5.1.1423 x64**.

[Download the 1C:ERP extension (.cfe)](https://github.com/DokPlay/1c-erp-late-payment-penalties/releases/latest/download/1C-ERP-Late-Payment-Penalties-2.5.27.61.cfe)

## Install

1. In Designer, open **Configuration → Configuration extensions**, then load `1C-ERP-Late-Payment-Penalties-2.5.27.61.cfe` and update the database configuration.
2. Open the test infobase in 1C:Enterprise with full rights and select **Late payment penalties**. Enable customer orders and the new settlements architecture in ERP. The scenario uses per-invoice settlements.
3. Use your preferred 1C interface language. The same extension provides English and Russian labels and messages.

To update an existing installation, load the new CFE into the existing extension in Designer and update the database configuration.

## 1. Accrue penalties

Select a partner, enter a range of completed calendar days and enter a daily rate in percent. Select **Accrue for period**. The extension reads the due date and unpaid balance from the standard ERP settlements-by-due-date register. It accrues the penalty from the day after the due date, using the remaining principal at the close of each day.

The example uses a 1% daily rate. The invoice balance is RUB 10,000 on the first overdue day and RUB 6,000 after a partial payment. The accrued penalty is RUB 160. Recalculating the same dates replaces their accruals as long as they still cover penalties already allocated to active orders. Balances are tracked by partner, company and currency across contracts.

![1C:ERP accrual form with the chosen partner, date range, daily rate and RUB 160 result](docs/screenshots/en/01-accrue.png)

## 2. Preview the allocation

Select a saved, unposted customer order. Enter `0` to use the available maximum, or enter a smaller amount. Select **Preview new prices**. The preview shows the available penalty, the 10% order cap, the old and new prices and the increase on each line.

The RUB 1,000 order has lines of RUB 600 and RUB 400. It can absorb RUB 100. The line totals increase by RUB 60 and RUB 40, and unit prices become RUB 330 and RUB 440.

![1C:ERP preview showing a 100-ruble cap and proportional increases of 60 and 40 rubles](docs/screenshots/en/02-preview.png)

## 3. Save the new prices

Select **Save prices to order**. The extension records the new order prices and the allocated penalty in one transaction. If the order or balance changes after the preview, recalculate before saving. An order can receive one allocation. Marking the order for deletion frees that amount for use elsewhere. Clearing the mark restores the allocation if the balance still covers it.

![1C:ERP confirmation that the prices were saved and 60 rubles remain available](docs/screenshots/en/03-save.png)

## 4. Check the effect of whole-unit prices

The next order contains 30 units at RUB 10.25 each. The 10% cap is RUB 30.75. Raising the unit price to RUB 11 adds RUB 22.50. A price of RUB 12 would exceed the cap. The extension can redistribute rounding differences between chargeable lines when that improves their proportional split. The unused penalty remains available for a later order.

![1C:ERP preview showing a whole-unit price of 11 rubles and a 22.50-ruble allocation](docs/screenshots/en/04-rounding.png)
