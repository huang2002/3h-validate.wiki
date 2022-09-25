# DictType

```ts
/**
 * Type of options for {@link DictType}.
 */
interface DictTypeOptions {
    /**
     * Provide a single validator for all values,
     * or a dict of validators
     * that validate each value separately.
     * @default new AnyType()
     */
    pattern: Type | Record<string, Type>;
    /**
     * Whether extra entries are acceptable
     * whose keys are not in `pattern`.
     * (This option only takes effect
     * when `pattern` is a dict.)
     * @default false
     */
    extensible: boolean;
    /**
     * @default 0
     */
    minSize: number;
    /**
     * @default Infinity
     */
    maxSize: number;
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
 * Validator for dicts.
 */
class DictType extends Type<DictTypeOptions> {

    /**
     * Default type options.
     */
    static defaultOptions: DictTypeOptions;

    /**
     * Constructor of {@link DictType}.
     */
    constructor(options?: Partial<DictTypeOptions>);

    /**
     * @override Type.validate
     */
    validate(value: unknown): void;

    /**
     * @override Type.clone
     */
    clone(): DictType;
}
```
