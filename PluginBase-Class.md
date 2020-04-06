**PluginBase** class is a class that bridges the [OperationBase](https://github.com/khairuddinniam/Niam.XRM.Framework/wiki/OperationBase-Class) class to the IPlugin implementation. PluginBase becomes the trigger for the OperationBase class (Business Class).

Making PluginBase class also simple, you just need to inherit PluginBase and automatically the IntelliSense will ask you to override the constructor and HandleExecute method. [There is a part of the configuration that you can read here](https://github.com/khairuddinniam/Niam.XRM.Framework/wiki/Configuration).

## Sample of PluginBase Class

```csharp
using Demo.Entities;
using Demo.Plugins.Business;
using Microsoft.Xrm.Sdk;
using Niam.XRM.Framework.Data;
using Niam.XRM.Framework.Interfaces.Plugin;
using Niam.XRM.Framework.Interfaces.Plugin.Configurations;
using Niam.XRM.Framework.Plugin;

namespace Demo.Plugins
{
    public class PreTransactionCreate : PluginBase<cr506_transaction>, IPlugin
    {
        public PreTransactionCreate(string unsecure, string secure) : base(unsecure, secure)
        {
        }

        protected override void Configure(IPluginConfiguration<cr506_transaction> config)
        {
            config.ColumnSet = new ColumnSet<cr506_transaction>(
                e => e.cr506_customerid,
                e => e.cr506_transactiondate);
        }

        protected override void ExecuteCrmPlugin(IPluginContext<cr506_transaction> context)
        {
            new SetTransactionName(context).Execute();
        }
    }
}

```
