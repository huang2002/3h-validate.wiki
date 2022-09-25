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
    validator?: Type | null;
    /**
     * @default null
     */
    previousSpecification?: Specification<PreviousDataType> | null;
    /**
     * @default null
     */
    updater?: SpecificationUpdater<DataType, PreviousDataType> | null;
    /**
     * @default true
     */
    validateDuringTransform?: boolean;
}

/**
 * Class for object specifications
 * which validate objects and manage version upgrades.
 */
class Specification<DataType = unknown, PreviousDataType = unknown> {

    /**
     * Constructor of {@link Specification}.
     */
    constructor(options: SpecificationOptions<DataType, PreviousDataType>);

    /**
     * The version of this specification.
     */
    version: string;

    /**
     * The validator of this version.
     */
    validator: Type | null;

    /**
     * The previous version.
     */
    previousSpecification: Specification<PreviousDataType> | null;

    /**
     * The function that transforms data of the previous version
     * into that of this version.
     */
    updater: SpecificationUpdater<DataType, PreviousDataType> | null;

    /**
     * Whether to validate data during transform.
     */
    validateDuringTransform: boolean;

    /**
     * Validate the versioned data.
     */
    validate(versionedData: VersionedData<unknown>): void;

    /**
     * Tells whether the versioned data is valid
     * according to this specification.
     */
    test(versionedData: VersionedData<unknown>): boolean;

    /**
     * Transform the data from an older version.
     * (And validate each version if `validateDuringTransform` is `true`.)
     */
    transform(versionedData: VersionedData<unknown>): VersionedData<DataType>;
}
```
