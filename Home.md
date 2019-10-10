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

### Adding a rule to compare a property value
```csharp
builder.ForProperty(x => x.MyProperty, c => c.UsingComparer<PropertyComparer>(), "RuleName");
```

This adds a single 

