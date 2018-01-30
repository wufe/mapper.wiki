# Map action configuration

It represents a set of configuration for the single map action.

*e.g.*  
```typescript
const mappedDestination = mapper.map<S, D>(signature, source, destination, configuration =>
        configuration
                .shouldRequireExplicitlySetProperties(true)
    );
```

The configuration object supports [Mapper configuration](https://github.com/Wufe/mapper/wiki/Mapper-configuration) methods and preconditions.

***

## Preconditions

The precondition configuration accepts the method which syntax is:  
`withPrecondition(precondition: (source: Source, destination: Destination) => boolean)`.

*e.g.*  
```typescript
const mappedDestination = mapper.map<S, D>(signature, source, destination, configuration =>
        configuration
                .withPrecondition((src, dest) => src.a === 'a')
    );
```
