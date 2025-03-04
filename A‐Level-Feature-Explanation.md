## Combined Checks with Composite Pattern
Our design utilizes the composite pattern to great effect when creating checks. There are two types of concrete checks: pattern checks and internal checks, both of which are explained below. Additionally there are two types of composite checks: and checks and or checks. The composite checks can be used to combine multiple concrete checks or composite checks to add additional functionality. There is also a not check that allows for the checking of the inverse of a check.

## Pattern Checks
Pattern checks are the backbone of checks that recognize a particular pattern of classes. A pattern check is initialized with a specific ClassGraph which represents the classes and relations that create that pattern. The ClassGraph is then used to match real classes we are analyzing to the pattern. For example, a ClassGraph representing the Adapter pattern would include three classes: interface A, concrete class B, and concrete class C. It would also include the relations B implements A and B has a C. A pattern check with this ClassGraph would recognize classes that match the pattern with class B as the adapter.

## Internal Checks
Internal checks are used for any check that needs to recognize details about a class, its fields, or its methods. It has two abstract methods: importantField() and importantMethod() which identify fields and methods important to that internal check and add them to lists for that internal check. Then the check uses an abstract evaluation to determine if a class passes or fails that check depending on the identified fields and methods. For example, a check for data classes would identify important methods as those that are not getters, setter, constructors, or toString(). If a class has no important methods, then it is a data class.

## Composite Checks
Most checks are a type of composite check which combines many other checks by running them and aggregating the result.