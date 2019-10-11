***This page is a work in progress and is currently incomplete.***

---

The core of the equality rules package is the interface **`IGetsEqualityResult<T>`**; an instance of this interface can be used as a regular `IEqualityComparer<T>` if desired.  It may also be used with the method `GetEqualityResult`, which provides detailed about the result of the comparison, including how objects differ (if applicable).

## Building an `IGetsEqualityResult<T>`
The simplest way to get an equality tester is to use a builder: `EqualityBuilder<T>`.  The constructor for this class takes an optional service resolver, which would be used if you wish to [integrate with a dependency injection framework].

The underlying concept is that of *rules* for testing equality between instances of **T**.  Those rules are specified via methods exposed upon the builder object.  Each of these methods either adds an additional rule to the builder or builds & returns the equality tester object.

Each heading below indicates how a type of rule is added to the builder.  Each assumes that the variable `builder` has been created in the following manner.  Each method (except for `Build()`) returns the equality builder, allowing them to be 'chained' together in the style of *a fluent interface*.

```csharp
var builder = new EqualityBuilder<T>();
```

[integrate with a dependency injection framework]: IntegratingWithDependencyInjection

### Adding a rule to compare a single value
The simplest equality rule is that which compares a single value, taken from each of the two objects to be compared.  This value can come from a property, a field, or an arbitrary accessor (for example, executing a method from the object and comparing return values).  The most basic syntax for these is as follows:

```csharp
builder.ForProperty(x => x.TheProperty);
builder.ForField(x => x.TheField);
builder.For("Rule name", x => x.TheAccessor());
```

In the case of a property or field, the only mandatory parameter is an expression lambda identifying the member to compare.  For an arbitrary lambda, which does not need to be an expression (the last example, above), a **rule name** must be specified also.

All of these examples also accept an optional parameter which configures how the values (from the two input objects) are to be compared.   This is specified via a lambda in the following format:



