# types

```ts
/**
 * Type factories.
 */
namespace types {
    const any: () => AnyType;
    const boolean: () => BooleanType;
    const number: (options?: Partial<NumberTypeOptions>) => NumberType;
    const string: (options?: Partial<StringTypeOptions>) => StringType;
    const none: (options?: Partial<NoneTypeOptions>) => NoneType;
    const custom: (options?: Partial<CustomTypeOptions>) => CustomType;
    const array: (options?: Partial<ArrayTypeOptions>) => ArrayType;
    const dict: (options?: Partial<DictTypeOptions>) => DictType;
    const union: (options?: Partial<UnionTypeOptions>) => UnionType;
}
```
