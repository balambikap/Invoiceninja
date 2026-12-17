# InvoiceNinja Tutorial (Corrected)

Corrected code snippets for the InvoiceNinja tutorial. Each chapter's PHP now uses valid
assignments, snake_case fields, and Invoice Ninja's real patterns (company_id, user_id,
line items, invoice service, inventory settings, recurring service, document pipeline).

## Chapter 1: Client Management

```php
// Create a new client
$client = new Client();
$client->company_id = $company->id;
$client->user_id = $user->id;
$client->name = "John Doe";
$client->phone = "123-456-7890";
$client->address1 = "123 Elm St.";
$client->city = "Somewhere";
$client->state = "CA";
$client->postal_code = "90210";
// payment_terms is stored in client settings, not a direct column
$client->public_notes = "Loves quick responses";
$client->private_notes = "Interested in bulk discounts";

// Save the client to the database
$client->save();

// Create an associated client contact
$contact = new ClientContact();
$contact->client_id = $client->id;
$contact->first_name = "John";
$contact->last_name = "Doe";
$contact->email = "john@example.com";
$contact->is_primary = true;
$contact->save();
```

```php
class Client extends BaseModel {
    protected $fillable = [
        'company_id',
        'user_id',
        'name',
        'phone',
        'address1',
        'city',
        'state',
        'postal_code',
        'public_notes',
        'private_notes',
    ];
}
```

## Chapter 2: Invoice Handling

```php
// Create a new invoice
$invoice = InvoiceFactory::create($company->id, $user->id);
$invoice->client_id = $client->id;
$invoice->date = now();
$invoice->public_notes = "Thank you for your business!";

// Amounts are calculated from line items via the invoice service
$invoice = $invoice->service()
    ->fillDefaults()
    ->save();
```

```php
// Find the existing invoice
$invoice = Invoice::find($invoiceId);
$invoice->public_notes = "Updated notes";
$invoice->save();
```

```php
// Mark the invoice as paid
$invoice->status_id = Invoice::STATUS_PAID;
$invoice->save();
```

```php
$invoice->discount = 50.00;
$invoice->is_amount_discount = true;
$invoice->save();
```

```php
$pdf = $invoice->service()->getInvoicePdf();
```

```php
class Invoice extends BaseModel {
    protected $fillable = [
        'client_id',
        'company_id',
        'user_id',
        'date',
        'public_notes',
        'status_id',
        'discount',
        'is_amount_discount',
    ];
}
```

## Chapter 3: Product Management

```php
// Create a new product
$product = new Product();
$product->company_id = $company->id;
$product->user_id = $user->id;
$product->product_key = "Smartphone";
$product->cost = 300.00;
$product->price = 500.00;
$product->quantity = 10;

// Save the product to the database
$product->save();
```

```php
// Find the existing product
$product = Product::find($productId);
$product->price = 450.00;
$product->quantity = 8;
$product->save();
```

```php
// Check stock level (depends on company inventory settings)
if ($product->quantity < 5) {
    echo "Stock is low for: " . $product->product_key;
}
```

```php
class Product extends BaseModel {
    protected $fillable = [
        'company_id',
        'user_id',
        'product_key',
        'cost',
        'price',
        'quantity',
    ];
}
```

## Chapter 4: Payment Processing

```php
// Create a new payment
$payment = new Payment();
$payment->company_id = $company->id;
$payment->user_id = $user->id;
$payment->client_id = $client->id;
$payment->amount = 200.00;
$payment->date = now();
$payment->status_id = Payment::STATUS_COMPLETED;

// Save the payment to the database
$payment->save();
```

```php
// Update payment status
$payment->status_id = Payment::STATUS_COMPLETED;
$payment->save();
```

```php
// Get all completed payments
$completedPayments = Payment::where('status_id', Payment::STATUS_COMPLETED)->get();
```

```php
class Payment extends BaseModel {
    protected $fillable = [
        'company_id',
        'user_id',
        'client_id',
        'amount',
        'date',
        'status_id',
    ];
}
```

## Chapter 5: Recurring Transactions

```php
// Create a new recurring invoice
$recurringInvoice = new RecurringInvoice();
$recurringInvoice->company_id = $company->id;
$recurringInvoice->user_id = $user->id;
$recurringInvoice->client_id = $client->id;
$recurringInvoice->amount = 100.00;
$recurringInvoice->frequency_id = RecurringInvoice::FREQUENCY_MONTHLY;
$recurringInvoice->next_send_date = now()->addMonth();
$recurringInvoice->remaining_cycles = 5;
$recurringInvoice->auto_bill_enabled = true;
$recurringInvoice->status_id = RecurringInvoice::STATUS_ACTIVE;

// Save the recurring invoice to the database
$recurringInvoice->save();
```

```php
// Set the frequency to charge every two weeks
$recurringInvoice->frequency_id = RecurringInvoice::FREQUENCY_TWO_WEEKS;
$recurringInvoice->save();
```

```php
// Set remaining cycles
$recurringInvoice->remaining_cycles = 5;
$recurringInvoice->save();
```

```php
// Enable auto billing
$recurringInvoice->auto_bill_enabled = true;
$recurringInvoice->save();
```

Note: actual recurring invoice generation and sending is handled by Invoice Ninja's
recurring invoice service and scheduler, not by saving properties alone.

```php
class RecurringInvoice extends BaseModel {
    protected $fillable = [
        'company_id',
        'user_id',
        'client_id',
        'amount',
        'frequency_id',
        'next_send_date',
        'remaining_cycles',
        'auto_bill_enabled',
        'status_id',
    ];
}
```

## Chapter 6: Expense Tracking

```php
// Create a new expense
$expense = new Expense();
$expense->company_id = $company->id;
$expense->user_id = $user->id;
$expense->client_id = $client->id;
$expense->amount = 150.00;
$expense->date = now();
$expense->public_notes = "Monthly software subscription";

// Save the expense to the database
$expense->save();
```

```php
// Associate a vendor with the expense
$expense->vendor_id = $vendor->id;
$expense->save();
```

```php
// Attach a document to the expense
$expense->documents()->create([
    'file_path' => 'path/to/receipt.pdf',
]);
$expense->save();
```

```php
class Expense extends BaseModel {
    protected $fillable = [
        'company_id',
        'user_id',
        'client_id',
        'vendor_id',
        'amount',
        'date',
        'public_notes',
    ];
}
```

```php
class Vendor extends BaseModel {
    protected $fillable = [
        'company_id',
        'user_id',
        'name',
        'public_notes',
        'private_notes',
    ];
}
```

## Chapter 7: Document Generation

```php
// Use the invoice template
$template = new InvoiceTemplate();
$template->header = "Your Company Name";
$template->footer = "Thank you for your business!";
$template->save();
```

```php
// Create a new invoice
$invoice = InvoiceFactory::create($company->id, $user->id);
$invoice->amount = 200.00;
$invoice->client_id = $client->id;

// Generate PDF via Invoice Ninja's PdfService (HtmlEngine / Design pipeline)
$pdfService = new PdfService($invoice->invitations()->first());
$pdf = $pdfService->boot()->getPdf();
```

Note: use Invoice Ninja's actual HTML/design rendering (HtmlEngine / Design) and PDF
generation pipeline rather than a placeholder "PDF Document" class.

```php
class PdfService
{
    public function __construct($entity)
    {
        $this->entity = $entity;
    }

    public function getPdf()
    {
        $html = $this->generateHtml();
        $pdf = $this->convertHtmlToPdf($html);
        return $pdf;
    }
}
```

## Conclusion

This corrected tutorial covers Client Management, Invoice Handling, Product Management,
Payment Processing, Recurring Transactions, Expense Tracking, and Document Generation
using Invoice Ninja's real models and services. Verify each chapter against the running
app at http://127.0.0.1:8080/.