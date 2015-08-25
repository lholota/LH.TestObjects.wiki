# API Documentation

d slghsdog hsoghoishgf

## Comparator


    var comparator = new Comparator<TComparedType>();
    comparator.Log.ToConsole();
    comparator.Log.ToCustomOutput(Action<ComparisonContext>);
    
    // Property selection
    comparator.Property<TProp>(Predicate = null);
    comparator.PropertiesOfType<TProp>(Predicate = null);
    comparator.PropertiesMatching(Predicate); // Returns general operations only
    
    // Property actions
    comparator.Property<TProp>().Ignore();
    comparator.Property<TProp>().CustomCompare(Func<ComparisonContext<TProp>, bool>);
    comparator.Property<TProp>().TypeSpecificOptionMethod();