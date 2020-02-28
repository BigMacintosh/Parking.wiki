Some of our classes have a lot of fields - not necessarily a bad thing. We do however need to keep them organised. Otherwise it becomes a nightmare to find what we are looking for.

It would be good if when we are adding of changing fields we could all stick to the same convention. When refactoring the code, the following convention to order fields was used:

1. Delegates
2. Public Fields
3. Protected Fields
4. Serialized Fields
5. Private Fields

For 2 -> 5 the order has been set such that we group fields with the same scope.