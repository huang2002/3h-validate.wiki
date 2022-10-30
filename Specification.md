# Specification

```ts
/**
 * Type of versioned objects.
 */
interface VersionedData<T = unknown> {
    version: string;
    data: T;
}

/**
 * Type of specification updaters.
 */
type SpecificationUpdater<DataType, PreviousDataType> = (previousData: PreviousDataType) => DataType;

/**
 * Type of options for {@link Specification}.
 */
interface SpecificationOptions<DataType, PreviousDataType> {
    version: string;
    /**
     * @default null
     */
    validator: Type | null;
    /**
     * @default null
     */
    previousSpecification: Specification<PreviousDataType> | null;
    /**
     * @default null
     */
    updater: SpecificationUpdater<DataType, PreviousDataType> | null;
    /**
     * @default true
     */
    validateDuringTransform: boolean;
}

/**
 * Class for object specifications
 * which validate objects and manage version upgrades.
 */
class Specification<DataType = unknown, PreviousDataType = unknown> extends Type<SpecificationOptions<DataType, PreviousDataType>> {

    /**
     * Default type options.
     */
    static defaultOptions: SpecificationOptions<any, any>;

    /**
     * Constructor of {@link Specification}.
     */
    constructor(options: Partial<SpecificationOptions<DataType, PreviousDataType>>);

    /**
     * @override Type.validate
     */
    validate(versionedData: VersionedData<unknown>): void;

    /**
     * Transform the data from an older version.
     * (And validate each version if `validateDuringTransform` is `true`.)
     */
    transform(versionedData: VersionedData<unknown>): VersionedData<DataType>;

    /**
     * @override Type.clone
     */
    clone(): Specification<DataType, PreviousDataType>;
}
```
