Hello to all potential contributors. You are requested to stick to the following set of guidelines for all contributions, for the sake of readability and coordination.

### Nomenclature

1. Name types, functions and properties in PascalCase.
2. Name local variables and parameters in camelCase.
3. Name fields and private members in _camelCase.
4. Name constants in UPPER_CASE.

See the following code block for example:
```C#
class SampleClass
{
    // Constants and fields
    public const WEBSITE_BASE_URL = "https://github.com/VinayGupta23/";
    private int _count;
        
    // Properties
    public string CustomPath { get; private set; }
    
    // Methods
    public void AddToBasePath(string relativePath)
    {
        CustomPath = WEBSITE_BASE_URL + relativePath;
    }
}
```
