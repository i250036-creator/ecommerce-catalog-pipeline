# WooCommerce, QuickBooks and shipping sync

**n8n · WooCommerce · QuickBooks · Spreadsheets · Excel · Email**

I designed and built four workflows for an e-commerce store. The operations team needed to compare orders with invoices and estimates, keep track of partial payments and prepare a weekly shipping file.

[Original Upwork portfolio entry](https://www.upwork.com/freelancers/~01df000fe1bec0fc1f?p=2077561397036695552) · [Separate catalog pipeline](../README.md)

## The four workflows

| Workflow | Input | Output |
| --- | --- | --- |
| Order intake | WooCommerce order | Order information in a master sheet |
| Payment tracking | QuickBooks invoice or estimate | Accounting details in the master sheet, including partial payments |
| Purchasing | Order information | An entry in the purchasing tracker |
| Shipping | Weekly shipment records | A consolidated Excel workbook sent by email |

## Why partial payments matter

An order can exist before the final payment arrives. The amount received and the amount still due should remain visible as separate values. Shipping decisions depend on the store's dispatch policy.

### Synthetic example for review

| Event | Invoice | Received to date | Outstanding |
| --- | ---: | ---: | ---: |
| Invoice issued | 800 | 0 | 800 |
| Deposit received | 800 | 300 | 500 |
| Remaining payment received | 800 | 800 | 0 |

An estimate is distinct from a payment. Matching the order to an estimate alone should never cause the balance to appear settled.

## Handover checks for a new store

1. Replay the same order and confirm that it does not create a second purchasing request.
2. Replay the deposit event and confirm that the balance remains 500.
3. Flag a payment with an unknown order reference for human review.
4. Compare the weekly workbook with the dispatch list, including a cancelled order and a shipment at the weekly cutoff.
5. Check the email recipient and sample workbook in a sandbox before enabling delivery.

This is a portfolio case study with illustrative test data. The original client workflows, invoices, customer data and credentials are excluded. The catalog pipeline in the parent repository is a separate project.
