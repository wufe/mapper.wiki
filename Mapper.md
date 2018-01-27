# Mapper - Main class

Main class of the library.  
It is usually used as a singleton, with an initial configuration.  

The methods of the class are:  

+ `withConfiguration(mapperConfiguration: TMapperConfigurationSetter)`  
    for the *mapperConfiguration* refer to the [Mapper configuration](https://github.com/Wufe/mapper/wiki/Mapper-configuration) page.
+ `createMap<Source, Destination>(signature: MapSignature, destination: { new(): Destination})`
+ `map<Source, Destination>(signature: MapSignature, source: Source, destination?: Destination, mapActionConfiguration?: TMapConfigurationSetter)`  
    for the *mapActionConfiguration* refer to [Map Configuration]https://github.com/Wufe/mapper/wiki/Map-configuration() page
+ `mapMany<Source, Destination>(signature: MapSignature, source: Source[], destination?: Destination[], mapActionConfiguration?: TMapConfigurationSetter)`  

### Signature

For initiliazing a map or executing a map function a signature is required.  
It is an object that represents the source class type and the destination class type.  

Its shape is:  
```typescript
type MapSignature = {
    source: symbol;
    destination: symbol;
};
```

So, for each couple of source-destination types, a signature is required.

***

## Configuration

The `withConfiguration` method lets you define a configuration for the mapper.  
Read more in the [Mapper configuration](https://github.com/Wufe/mapper/wiki/Mapper-configuration) documentation page.  

***

## Create map

A map is a ruleset of properties that need to be mapped into the destination object.  

The syntax of the method is:  

`createMap<Source, Destination>(signature: MapSignature, destinationEntity: { new(): Destination }): IMap<Source, Destination>`

It requires a [signature](#signature) and the destination class itself.

*e.g.*
```typescript
class Source {}
class Destination {}
createMap<Source, Destination>(signature: sourceDestinationSignature, Destination);
```

It **returns a map object** which can be configured to set properties that will be mapped.  

Read more in the [Map configuration](https://github.com/Wufe/mapper/wiki/Map-configuration) documentation page.