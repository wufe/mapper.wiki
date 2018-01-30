# Map

The map is the class that lets you define how the object should be mapped, specifying which properties should be mapped and how.  

Property definitions can be declared after calling `createMap`.

*e.g.*  
```typescript
mapper.createMap<Source, Destination>(sourceDestinationSignature, Source)
    .forMember('a', opt =>
        opt.mapFrom(source => source.aaaa)
            .immutably()
    );
```

The available methods are:

+ `withConfiguration(mapConfiguration: TMapConfigurationSetter<S, D>)`   refer to [Map configuration](https://github.com/Wufe/mapper/wiki/Map-configuration)
+ `forMember(selector: keyof Destination, operation: TOperationConfigurationSetter<S, D>)`  
refer to [Operation configuration](https://github.com/Wufe/mapper/wiki/Operation-configuration)
+ `forSourceMember(selector: keyof Source, operation: TSourceOperationConfigurationSetter)`  
refer to [Operation configuration - Source operation](https://github.com/Wufe/mapper/wiki/Operation-configuration#Source-configuration)
+ `map(source: S | Array<S>, destination?: D | Array<D>) => D | Array<D>`