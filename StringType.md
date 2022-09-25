# StringType

```ts
/**
 * Type of options for {@link StringType}.
 */
interface StringTypeOptions {
    /**
     * @default null
     */
    pattern: RegExp | null;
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
 * Validator for strings.
 */
class StringType extends Type<StringTypeOptions> {

    /**
     * Default type options.
     */
    static defaultOptions: StringTypeOptions;

    /**
     * Constructor of {@link StringType}.
     */
    constructor(options?: Partial<StringTypeOptions>);

    /**
     * @override Type.validate
     */
    validate(value: unknown): void;

    /**
     * @override Type.clone
     */
    clone(): StringType;
}
```
