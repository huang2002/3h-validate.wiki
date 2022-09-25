# CustomType

```ts
/**
 * Type of options for {@link CustomType}.
 */
interface CustomTypeOptions {
    validate: (value: unknown) => void;
}

/**
 * Custom validator.
 */
class CustomType extends Type<CustomTypeOptions> {

    /**
     * Default type options.
     */
    static defaultOptions: {
        validate: () => never;
    };

    /**
     * Constructor of {@link CustomType}.
     */
    constructor(options?: Partial<CustomTypeOptions>);

    /**
     * @override Type.validate
     */
    validate(value: unknown): void;

    /**
     * @override Type.clone
     */
    clone(): CustomType;
}
```
