# UnionType

```ts
/**
 * Type of options for {@link UnionType}.
 */
interface UnionTypeOptions {
    /**
     * The union validator accepts only values
     * that passes at least one of these validators.
     * @default []
     */
    validators: Type[];
}

/**
 * Validator for unions.
 */
class UnionType extends Type<UnionTypeOptions> {

    /**
     * Default type options.
     */
    static defaultOptions: UnionTypeOptions;

    /**
     * Constructor of {@link UnionType}.
     */
    constructor(options?: Partial<UnionTypeOptions>);

    /**
     * @override Type.validate
     */
    validate(value: unknown): void;

    /**
     * @override Type.clone
     */
    clone(): UnionType;
}
```
