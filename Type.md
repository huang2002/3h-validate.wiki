# Type

```ts
/**
 * Base class for type validators.
 */
declare abstract class Type<OptionsType extends {} = {}> {

    /**
     * Constructor of {@link Type}.
     */
    constructor(options: OptionsType);

    /**
     * Type options.
     */
    options: OptionsType;

    /**
     * Returns nothing when the given value is valid,
     * but throws errors if it is not.
     */
    abstract validate(value: unknown): void;

    /**
     * Tells whether the given value is valid.
     * (Using {@link validate} internally.)
     */
    test(value: unknown): boolean;
}
```
