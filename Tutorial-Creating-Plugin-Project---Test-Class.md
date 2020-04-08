# Introduction

This tutorial will show you step by step how to make Test Driven Development Project using Niam.XRM.Framework and Niam.XRM.Framework.TestHelper nuget package.

# Setup Solution and Projects
1. Create a Solution (.sln) Project with the name Demo.Plugins.Crm. ![Create Solution](https://drive.google.com/uc?export=download&id=1LpMYI55H5KvU96a8Xdy8oFjkFdwJOWJehttps://drive.google.com/uc?export=download&id=1LpMYI55H5KvU96a8Xdy8oFjkFdwJOWJe)
1. In the Demo.Plugins.Crm, right click, Add > New Project > Class Library (.NET Framework version 4.6.2) > Name Demo.Plugins > Ok.![Create Plugin Project](https://drive.google.com/uc?export=download&id=1LPvJMH0mjSHhZ9f15X7FVg7uo9WGw4NQ)
1. In Demo.Plugins Project, right-click > Manage NuGet Packages > Browse and search for Niam.XRM.Framework > Install. It will help to add the dependencies as well.![Adding Niam.XRM.Framework Nuget Package](https://drive.google.com/uc?export=download&id=1iXGeyHB67oMkIl-HoJigjw24nr9vn0_p)
1. In Demo.Plugins Project, right-click > Properties > Choose Signing at the sidebar > Check Sign the assembly > At the lookup select <New..> > Put Key file name as "key" > Uncheck Protect my key file with a password > Ok. (Plugin dll required to be signed in the CRM)
1. Download the entities.zip, extract the file [https://drive.google.com/file/d/1NgbjmDDROct16uzvjOsavMQAJGE_SvI7/view?usp=sharing](Entities.cs) and put in the root of Demo.Plugins folder > Add that file inside the Project.\
![Adding Entities](https://drive.google.com/uc?export=download&id=1Hw3Y18pm5HNnseP5jMYnRLOlzlF2YKqt)
1. In solution Demo.Plugins.Crm, right-click, add new project > Select Test in the sidebar > Choose Unit Test Project (.NET Framework) > Name it Demo.Plugins.Tests > Ok.![Creating Test Project](https://drive.google.com/uc?export=download&id=1rQw_ONAN8YKkLtV3xRAouKQ23dqSs5xH)
1. In Demo.Plugins.Tests project, right-click > Manage NuGet Packages > Browse and search for Niam.XRM.Framework.TestHelper > Install.
1. In Demo.Plugins.Tests Reference, right-click > Add Reference > Select Project at the sidebar > Choose Demo.Plugins > Ok. ![Add Demo.Plugins in the reference](https://drive.google.com/uc?export=download&id=1zBBN_eF7CDeX9bF4oPJYUUhSU5zG2iP-)

Until this step, we already finish setup all the dependencies for the project. Next you will learn how to make a simple Business Logic (OperationBase) and Test Class and Method for it.

# Creating Business Logic and Test The Logic

1. On Demo.Plugins, make a new folder name Business > In the Business folder, right-click > Add new class > Name it SetTransactionName > Add.
1. In SetTransactionName class, inherit from OperationBase (Niam.XRM.Framework.Plugin). Intellisense will automatically ask you to implement 2 things: constructor and HandleExecute method:
```csharp
using System;
using Demo.Entities;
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
            throw new NotImplementedException();
        }
    }
}
```
3. Now we focus on the test class, same with the Demo.Plugins, we go to the Demo.Plugins.Tests > Add Business Folder > Create new class name SetTransactionNameTests.cs and the code like in the bottom:
```csharp
using System;
using Demo.Entities;
using Demo.Plugins.Business;
using Microsoft.VisualStudio.TestTools.UnitTesting;
using Niam.XRM.Framework;
using Niam.XRM.Framework.TestHelper;

namespace Demo.Plugins.Tests.Business
{
    [TestClass]
    public class SetTransactionNameTests
    {
        [TestMethod]
        public void SetTransationName_Contact_ShouldValid()
        {
            var contact = new Contact {Id = Guid.NewGuid()}
                .Set(e => e.FullName, "Temmy Wahyu Raharjo");

            var target = new cr506_transaction {Id = Guid.NewGuid()}
                .Set(e => e.cr506_customerid, contact.ToEntityReference())
                .Set(e => e.cr506_transactiondate, new DateTime(2020, 01, 01));

            var test = new TestEvent<cr506_transaction>(contact);
            test.CreateEventCommand<SetTransactionName>(target);

            var name = target.Get(e => e.cr506_name);
            Assert.AreEqual("Temmy Wahyu Raharjo - 01 January 2020", name);
        }

        [TestMethod]
        public void SetTransationName_Account_ShouldValid()
        {
            var account = new Account {Id = Guid.NewGuid()}
                .Set(e => e.Name, "Temmy Wahyu Raharjo");

            var target = new cr506_transaction {Id = Guid.NewGuid()}
                .Set(e => e.cr506_customerid, account.ToEntityReference())
                .Set(e => e.cr506_transactiondate, new DateTime(2020, 01, 01));

            var test = new TestEvent<cr506_transaction>(account);
            test.CreateEventCommand<SetTransactionName>(target);

            var name = target.Get(e => e.cr506_name);
            Assert.AreEqual("Temmy Wahyu Raharjo - 01 January 2020", name);
        }
    }
}
```
4. After the test class ready, we can try to run the tests. In the Test Explorer you will find these 2 tests:
![Failed Tests](https://drive.google.com/uc?export=download&id=1MONt-GAhEzDF3NU9xMpaNCWPIUuEZDax)
5. Changed the SetTransactionName.cs like below code:
```csharp
using System;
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
6. Run again the tests and you will find all the test success:
![Success Tests](https://drive.google.com/uc?export=download&id=1-k8vgKfP9GagdqNGaPMHYWGwQnfQX8xE)
\
\
# Put It In Together
Now the last part that missing is only creating the PluginBase class. 
In the Demo.Plugins project > right-click > add new class PreTransactionCreate.cs. This is how we call our OperationBase in the plugin:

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

# Deployment
To deploy this plugin, you need to merge the Niam.Xrm.Framework.dll into your plugin. You can merge these dlls using [https://github.com/dotnet/ILMerge](ILMerge) or [https://github.com/gluck/il-repack](ILRepack).
