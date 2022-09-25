# NumberType

```ts
/**
 * Type of options for {@link NumberType}.
 */
interface NumberTypeOptions {
    /**
     * @default true
     */
    acceptNaN: boolean;
    /**
     * @default false
     */
    integersOnly: boolean;
    /**
     * @default -Infinity
     */
    min: number;
    /**
     * @default Infinity
     */
    max: number;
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
 * Validator for numbers.
 */
class NumberType extends Type<NumberTypeOptions> {

    /**
     * Default type options.
     */
    static defaultOptions: NumberTypeOptions;

    /**
     * Constructor of {@link NumberType}.
     */
    constructor(options?: Partial<NumberTypeOptions>);

    /**
     * @override Type.validate
     */
    validate(value: unknown): void;

    /**
     * @override Type.clone
     */
    clone(): NumberType;
}
```
