# BooleanType

```ts
/**
 * Validator for booleans.
 */
class BooleanType extends Type<{}> {

    /**
     * Default type options.
     */
    static defaultOptions: {};

    /**
     * Constructor of {@link BooleanType}.
     */
    constructor();

    /**
     * @override Type.validate
     */
    validate(value: unknown): void;

    /**
     * @override Type.clone
     */
    clone(): BooleanType;
}
```
