# Wrapper
Wrapper is an object that holds main target entity for the plugin step. The Wrapper properties is combination between Context.Input["Target"] and properties that retrieved from database/Entity Pre-Image. All of the changes from screen and plugin will update this object and of course you can rely on this object.

## Get Method

Get is a method that helps you to get value from this object.

### Late Bound Get

You must give a return value for when using late bound Get method. For example:

``` csharp
var parentRef = Get<EntityReference>("new_parentid");
var amount = Get<Money>("new_amount");
var transactionDate = Get<DateTime>("new_transactiondate");
```

### Early Bound Get

In early bound Get method, you must define the attribute that you need to get using Lambda Expression.

``` csharp
EntityReference parentRef = Get(e => e.new_parentid);
Money amount = Get(e => e.new_amount);
DateTime? transactionDate = Get(e => e.new_transactiondate);
```
## Set Method

Set is a method that helps you to change value from an attribute. (**Only works in Pre-Operation stage. For Post-Operation, you must update manually using Service.Update method**).

### Late Bound Set

In late bound Set method, you must define the string attribute name and the value.

``` csharp
Set("new_name", "Hello world");
Set("new_transactiondate", DateTime.UtcNow);
Set("new_amount", new Money(1000m));
Set("new_parentid", new EntityReference("new_entity1", parentRef.Id));
```

### Early Bound Set

In early bound Set method, you must define the attribute using lambda expression and the value.

``` csharp
Set(e=>e.new_name, "hello world");
Set(e=>e.new_transactiondate, DateTime.UtcNow);
Set(e => e.new_amount, new Money(1000m));
Set(e=>e.new_parentid, new EntityReference(Entities.new_entity1.EntityLogicalName, parentId));
```
