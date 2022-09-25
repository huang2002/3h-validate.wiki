# NoneType

```ts
/**
 * Type of options for {@link NoneType}.
 */
interface NoneTypeOptions {
    /**
     * @default true
     */
    acceptNull: boolean;
    /**
     * @default true
     */
    acceptUndefined: boolean;
}

/**
 * Validator for `null` and/or `undefined`.
 */
class NoneType extends Type<NoneTypeOptions> {

    /**
     * Default type options.
     */
    static defaultOptions: NoneTypeOptions;

    /**
     * Constructor of {@link NoneType}.
     */
    constructor(options?: Partial<NoneTypeOptions>);

    /**
     * @override Type.validate
     */
    validate(value: unknown): void;

    /**
     * @override Type.clone
     */
    clone(): NoneType;
}
```
