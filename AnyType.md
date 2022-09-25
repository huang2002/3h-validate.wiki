# AnyType

```ts
/**
 * Always-pass validator.
 */
class AnyType extends Type<{}> {

    /**
     * Default type options.
     */
    static defaultOptions: {};

    /**
     * Constructor of {@link AnyType}.
     */
    constructor();

    /**
     * @override Type.validate
     */
    validate(value: unknown): void;

    /**
     * @override Type.clone
     */
    clone(): AnyType;
}
```
