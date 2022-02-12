# Naming
|        Type        | Access Level       | Static | Convention, notes                                                      |
|:------------------:|:------------------:|:------:|------------------------------------------------------------------------|
| Class, struct      | Any                |        | `PascalCase`                                                           |
| Enum               | Any                |        | `PascalCase`, not plural                                               |
| Template Parameter |                    |        | `T`, `U`, `V`, ...<br/> `TPascalCase`                                  |
| Interface          | Any                |        | `IPascalCase`                                                          |
| Method             | Any                | Any    | `PascalCase` <br> Prefix if boolean (eg. `HasName`, `IsCat`, etc.)     |
| Delegate           | Any                | Any    | `PascalCase`                                                           |
| Event              | Any                | Any    | `PascalCaseEvent`                                                      |
| Field, property    | Public             | Any    | `camelCase`                                                            |
| Field, property    | Private, Protected | Any    | `_camelCase`, `camelCase`                                              |
| Constant, readonly | Any                | Any    | `PascalCase`                                                           |
| Local Variable     |                    | Any    | `camelCase`                                                            |
| Parameter          |                    | Any    | `camelCase`                                                            |

# Modifiers

1. Modifier order should follow this order (takeaway: access modifier comes first, so use `public override Fun(...)` and not `override public Fun(...)`
   1. Accessibility (public, private, protected, internal, etc.)
   1. Async
   1. Abstract or extern
   1. Static or virtual/override/new

# File Layout
Based on this article, slightly modified
1. Only 1 class per file
1. Things should be in order of accessibility (eg. public first, then protected, then private)
1. Do **not** couple types with their associated variable, rather center all the types in one space
1. Order
   - Types (classes, structs, enums, interfaces)
   - Serializable fields
   - Static (including const) Fields/properties
   - Nonserializable fields/properties
   - Delegates, Events
   - Constructors
   - Lifecycle functions (Start, Update, etc.)
   - Destructor
   - Operator overloads
   - Methods
1. Use `#region name` and `#endregion` to organize sections in bigger files.

# Comments
1. Comment all nontrivial methods, fields, classes, and properties with documentation comments (either /// or /** */). If you have Visual Studio, it should create the XML automatically when you make a triple slash.

# Unity conventions

1. Use `TextMeshPro`, not `Text`

# Other Conventions

## Override

1. **Always** call the base class when overriding unless you have a specific reason not to, even if the base class's function is empty. If it is intention, use the `new` keyword.

## `=>` Functions
Note: use of `=>` is always optional but it is recommended in certain cases, and you may read code with it. 

1. For readonly properties containing a single expression, use `Type property => propertyValue`.
1. For a setter/getter containing a single expression, use `Type property { get => propertyValue, set => value}` (note that the `value` is a keyword in C#)
1. For a function containing only one expression, you can use `=>`. Do not use it for longer functions. 