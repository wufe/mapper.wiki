# Operation configuration

The operation configuration lets you define a configuration for a single map, defining which properties should be mapped and how.  

The available methods are:

+ `mapFrom(selector: (source: Source) => any)`
+ `ignore()`
+ `mapAs(selector: (source: Source) => any, signature: MapSignature)`
+ `withProjection(projection: (source: Source, destination: Destination) => any)`
+ `immutably(value: boolean = true)`
+ `getParent<ParentSource, ParentDestination>() => IOperationConfiguration<ParentSource, ParentDestination>;

The available properties are:  

+ `depth: number`
+ `source: Source`
+ `destination: Destination`
+ `signature: Signature`

These properties can be used to access the source and destination objects directly.  