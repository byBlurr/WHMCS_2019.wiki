### Contents
* [Installation](#installation)
* [Normal Implementation](#normal_implementation)
* [Asynchronous Implementation](#asynchronous_implementation)

--------------------------------------------------------------------------

### Installation
- [Download NuGet Package](https://www.nuget.org/api/v2/package/WHMCS_2019/0.1.2)
- [Guide on Installing Packages](https://docs.microsoft.com/en-us/nuget/tools/package-manager-ui)

Please remember WHMCS_2019 is the package name, not WHMCS_API. [WHMCS_API](https://github.com/PedroCavaleiro/whmcs-api/) is the outdated version.

--------------------------------------------------------------------------

### Normal Implementation
```csharp
using System;
using WHMCS;
using WHMCS.Clients;

namespace WHMCS_Example
{
    public partial class Example
    {
        private void Example_Load()
        {
            try
            {
                API api = new API("WHMCS_USERNAME", "WHMCS_PASSWORD", "WHMCS_ACCESSKEY", "WHMCS_FRONTEND_URL");
                Contact contact = new Contact("Bill", "Gaits", "Microhard", "BillGaits@mmail.com");
                int contactId = api.AddContact(1, contact);

                Console.WriteLine("Contact Id: {0}", contactId);
            }
            catch (Exception exception)
            {
                Console.WriteLine("API Error: {0}", exception.Message);
            }
        }
    }
}
```

--------------------------------------------------------------------------

### Asynchronous Implementation
```csharp
using System;
using System.Threading.Tasks;
using WHMCS;

namespace WHMCS_Example
{
    public partial class Example
    {
        private async Task ExampleAddInvoiceAsync(int invoiceId, string transactionId, string gateway)
        {
            try
            {
                API api = new API("WHMCS_USERNAME", "WHMCS_PASSWORD", "WHMCS_ACCESSKEY", "WHMCS_FRONTEND_URL");
                await api.AddInvoicePaymentAsync(invoiceId, transactionId, gateway);
            }
            catch (Exception exception)
            {
                Console.WriteLine("API Error: {0}", exception.Message);
            }
        }
    }
}
```