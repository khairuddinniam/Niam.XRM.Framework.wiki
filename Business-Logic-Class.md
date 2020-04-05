We develop our framework with the mindset of getting the code clean. That is why we divide the plugin components into 2 classes. One is business logic class, the second one is the caller which will be the plugin itself. 

Making business logic class is very easy, you just need to inherit from OperationBase class. By default, IntelliSense will ask you to implement the constructor with ITransactionContext and HandleExecute method. You can set as early-bound class or late-bound class. The code below is referring for early-bound sample:


```csharp
using Demo.Entities;
using Niam.XRM.Framework;
using Niam.XRM.Framework.Interfaces.Plugin;
using Niam.XRM.Framework.Plugin;

namespace Demo.Plugins.Business
{
    public class SetTransactionName : OperationBase<cr506_transaction>
    {
        public SetTransactionName(ITransactionContext<cr506_transaction> context) : base(context)
        {
        }

        protected override void HandleExecute()
        {
            var name = GetCustomerName();
            var dateFormat = GetDateString();

            Set(e => e.cr506_name, name + " - " + dateFormat);
        }

        private string GetCustomerName()
        {
            var customerRef = Get(e => e.cr506_customerid);
            if (customerRef == null) return "";

            var name = customerRef.LogicalName == Account.EntityLogicalName
                ? Service.GetReferenceName<Account>(customerRef)
                : Service.GetReferenceName<Contact>(customerRef);

            return name;
        }

        private string GetDateString()
        {
            var transactionDate = GetValue(e => e.cr506_transactiondate);

            var dateFormat = transactionDate.ToString("dd MMMM yyyy");
            return dateFormat;
        }
    }
}

```