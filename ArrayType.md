# ArrayType

```ts
/**
 * Type of options for {@link ArrayType}.
 */
interface ArrayTypeOptions {
    /**
     * Provide a single validator for all elements,
     * or an array of validators
     * that validate each element separately.
     * @default new AnyType()
     */
    pattern: Type | Type[];
    /**
     * @default 0
     */
    minLength: number;
    /**
     * @default Infinity
     */
    maxLength: number;
    /**
     * @default true
     */
    includeMin: boolean;
    /**
     * @default true
     */
    includeMax: boolean;
}

/**
 * Validator for arrays.
 */
class ArrayType extends Type<ArrayTypeOptions> {

    /**
     * Default type options.
     */
    static defaultOptions: ArrayTypeOptions;

    /**
     * Constructor of {@link ArrayType}.
     */
    constructor(options?: Partial<ArrayTypeOptions>);

    /**
     * @override Type.validate
     */
    validate(value: unknown): void;

    /**
     * @override Type.clone
     */
    clone(): ArrayType;
}
```
