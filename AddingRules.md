The equality rules library creates equality comparers composed of one or more comparison rules. This page describes how to add those rules to a builder object, before getting the comparer itself.

All of these examples below assume a variable named `builder`, [initialised as described on the page for creating a builder]. Adding rules to the builder is accomplished via *a fluent interface*. Each method executed upon the builder returns that same builder object, having modified it (typically, by adding one or more rules). This allows rules to be added declaratively by 'chaining' method calls together.

[initialised as described on the page for creating a builder]: EqualityBuilder

## Adding a simple comparison rule
The simplest comparison rule is that which compares a value, derived or retrieved from the objects being compared. The library provides built-in ways to get values from public/gettable fields & properties, as well as arbitrary functions, such as method calls.  The equality builder can create an equality comparer from many such rules.

Simple rules are added via one of the following three methods (only mandatory parameters are shown).  These will add a rule to compare the value of a property, field or arbitrary function execution using the default equality comparer.  If the values are equal then the rule passes, if they are not then it fails.

```csharp
builder.ForProperty(x => x.TheProperty);
builder.ForField(x => x.TheField);
builder.For("Rule name", x => x.TheAccessor());
```

In the case of a property or field, the only mandatory parameter is an expression lambda identifying the member to compare.  Where the value to be compared by the rule is derived using arbitrary logic (the last example, above), then a **rule name** must also be specified.

### Comparison using a `PropertyInfo` or `FieldInfo`
The `ForProperty` and `ForField` methods described above also provide overloads which accept a `PropertyInfo` or `FieldInfo` instance respectively.  These allow for dynamic addition of properties/fields to compare, albeit at two costs:

* There is a small performance penalty, using reflection to access the values
* If you wish to specify a custom equality comparer for the values (see below), this must be an `IEqualityComparer<object>`.  We cannot use generic type inference to detect the type of the value.

### Specifying how values are compared
All of the methods described above permit an optional parameter which is used to specify how the values derived/retrieved from the objects should be compared. This is accomplished by indicating an appropriate `IEqualityComparer<T>` which is used to compare the retrieved values.

These examples demonstrate the possible usages. They use `ForProperty`, but the syntax is the same across all of the methods above.

```csharp
// Specifying an equality comparer type via a generic type parameter
builder.ForProperty(x => x.TheProperty, c => c.UsingComparer<MyComparerType>());

// Specifying an equality comparer type with a System.Type
builder.ForProperty(x => x.TheProperty, c => c.UsingComparer(typeof(MyComparerType)));

// Providing an equality comparer instance explicitly; assumes that
// 'myComparer' is an instance of IEqualityComparer<T>, suitable for
// comparing values from 'TheProperty'
builder.ForProperty(x => x.TheProperty, c => c.UsingComparer(myComparer));
```

If you wish to compare *a collection of values* (something which implements `IEnumerable<T>`) then you might want to look into [the separate collection comparers project].  That project provides `IEqualityComparer<T>` implementations which are suitable for testing collections for set, bag and list equality.

[the separate collection comparers project]: https://github.com/csf-dev/CSF.CollectionComparers

### Explicitly ignoring a value
The optional property described above, used to indicate a comparer, has one other usage, and that is a method named `Ignore()`. This is used to indicate that the value should not be used for the purposes of testing equality.

This is particularly useful when combined with the 'all other properties' and/or 'all other fields' methods below, to explicitly exclude one or more properties/fields from the comparison.

Here is a brief usage example:

```csharp
builder.ForProperty(x => x.TheProperty, c => c.Ignore());
```

## Automatically comparing all properties/fields on an object
The previous examples have shown how to write rules which set up the comparison of objects via specific, named/identified properties & fields. Sometimes it is useful or desired to test objects for equality across 'all of their properties' and/or 'all of their fields', without needing to list them out.

There are two other rule-adding methods available for this:

```csharp
builder.ForAllOtherProperties();
builder.ForAllOtherFields();
```

These add rules for all properties/fields (accordingly) which are not explicitly mentioned by any other rules.  Note that the order in which property/field rules are added to the builder is *irrelevant* for the purpose of detecting properties/fields which are mentioned by other rules.  The following two examples are equivalent and will produce the same result, the `IgnoredProperty` will be ignored, whether it is marked as such before or after "all other properties" are selected for comparison.

```csharp
var comparer = new EqualityBuilder<SampleClass>()
    .ForProperty(x => x.IgnoredPropery, c => c.Ignore())
    .ForAllOtherProperties()
    .Build();

var comparer = new EqualityBuilder<SampleClass>()
    .ForAllOtherProperties()
    .ForProperty(x => x.IgnoredPropery, c => c.Ignore())
    .Build();
```