---
title: "AutoFlex Data Conversion"
wiki_page_id: "autoflex"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [internal/framework/flex/autoflex_expand.go](internal/framework/flex/autoflex_expand.go)
- [internal/framework/flex/autoflex_flatten.go](internal/framework/flex/autoflex_flatten.go)
- [internal/framework/flex/autoflex_test.go](internal/framework/flex/autoflex_test.go)
- [internal/framework/flex/autoflex_golden_test.go](internal/framework/flex/autoflex_golden_test.go)
- [AGENTS.md](AGENTS.md)
</details>

# AutoFlex Data Conversion

AutoFlex is a data conversion system within the Terraform AWS Provider. It automates the transformation of data between Terraform Plugin Framework types and AWS SDK for Go v2 API structures. The system handles "Expanding" (Terraform to AWS) and "Flattening" (AWS to Terraform) operations by walking data structures and matching fields based on name and type compatibility.

Sources: [internal/framework/flex/autoflex_expand.go:37-43](internal/framework/flex/autoflex_expand.go#L37-L43), [internal/framework/flex/autoflex_flatten.go:42-48](internal/framework/flex/autoflex_flatten.go#L42-L48), [AGENTS.md:104-108](AGENTS.md#L104-L108)

## System Architecture

AutoFlex operates as a recursive walker that navigates complex nested structures. It uses Go reflection to identify exported fields and matches them between source and target objects. The system supports primitive types, aggregate types like lists and maps, and custom conversion logic via interfaces.

### Core Conversion Directions

| Operation | Direction | Logic Path |
| :--- | :--- | :--- |
| **Expand** | Terraform → AWS | Converts Plugin Framework `attr.Value` types to AWS SDK Go types. |
| **Flatten** | AWS → Terraform | Converts AWS SDK Go types to Plugin Framework `attr.Value` types. |

Sources: [internal/framework/flex/autoflex_expand.go:27](internal/framework/flex/autoflex_expand.go#L27), [internal/framework/flex/autoflex_flatten.go:24](internal/framework/flex/autoflex_flatten.go#L24)

### Data Flow Logic

The following diagram represents the high-level logic flow for an AutoFlex conversion operation:

```mermaid
flowchart TD
    Start[Request Conversion] --> Init[Initialize Expander/Flattener]
    Init --> Values[Extract Reflect Values]
    Values --> TypeCheck{Check Type}
    TypeCheck -- Struct --> Walk[Walk Exported Fields]
    TypeCheck -- Collection --> MapColl[Map List/Set/Map Elements]
    TypeCheck -- Primitive --> Convert[Apply Type Conversion]
    Walk --> Match{Field Match?}
    Match -- Yes --> Convert
    Match -- No --> Skip[Skip Field]
    Convert --> InterfaceCheck{Custom Interface?}
    InterfaceCheck -- Yes --> Custom[Call Expand/Flatten Interface]
    InterfaceCheck -- No --> Standard[Standard Reflection Move]
    Custom --> End[Append Diagnostics]
    Standard --> End
    Skip --> End
```

The system uses `autoFlexValues` to prepare objects for reflection and recursively calls conversion functions based on the data kind.

Sources: [internal/framework/flex/autoflex_expand.go:88-106](internal/framework/flex/autoflex_expand.go#L88-L106), [internal/framework/flex/autoflex_flatten.go:73-95](internal/framework/flex/autoflex_flatten.go#L73-L95)

## Expand Operations (TF to AWS)

The `Expand` function takes a Terraform object and populates an AWS SDK structure. It specifically handles the conversion of `basetypes` (like `StringValuable`, `Int64Valuable`) into standard Go types or pointers used by the AWS SDK.

### Key Expansion Functions
- `expandStruct`: Recursively traverses exported fields of a struct.
- `expandList`/`expandSet`: Maps Terraform collections to Go slices.
- `expandObject`: Converts Terraform objects to Go structs.
- `expandXMLWrapper`: Handles specific AWS patterns where a list is wrapped in a struct containing a `Quantity` field.

Sources: [internal/framework/flex/autoflex_expand.go:174-211](internal/framework/flex/autoflex_expand.go#L174-L211), [internal/framework/flex/autoflex_expand.go:616-644](internal/framework/flex/autoflex_expand.go#L616-L644)

### XML Wrapper Support
AutoFlex detects "XML wrapper" patterns common in AWS APIs, where a structure contains a slice of items and a pointer to an integer representing the quantity.

```mermaid
graph TD
    TF_List[Terraform List/Set] --> AutoFlex[AutoFlex Expand]
    AutoFlex --> AWS_Struct[AWS Wrapper Struct]
    subgraph AWS_Struct
        Items[Items Slice]
        Qty[Quantity *int32]
    end
    TF_List -- Elements --> Items
    TF_List -- Length --> Qty
```

Sources: [internal/framework/flex/autoflex_expand.go:835-865](internal/framework/flex/autoflex_expand.go#L835-L865)

## Flatten Operations (AWS to TF)

The `Flatten` function performs the inverse operation, populating Terraform state models from AWS API responses. It handles nullability by checking for nil pointers and empty collections.

### Key Flattening Logic
- **Null Handling**: If a source AWS pointer is `nil`, AutoFlex sets the target Terraform attribute to `Null`.
- **Legacy Mode**: Supports a `legacy` tag option that converts nil/zero values to empty strings or false instead of `Null` to maintain backwards compatibility with older resources.
- **Interface Support**: If a target type implements the `Flattener` interface, AutoFlex delegates the conversion logic to that type's `Flatten` method.

Sources: [internal/framework/flex/autoflex_flatten.go:173-200](internal/framework/flex/autoflex_flatten.go#L173-L200), [internal/framework/flex/autoflex_flatten.go:582-612](internal/framework/flex/autoflex_flatten.go#L582-L612)

## Custom Conversion Interfaces

AutoFlex allows developers to bypass default reflection logic by implementing specific interfaces on their data types.

### Expand Interfaces
| Interface | Method | Description |
| :--- | :--- | :--- |
| `Expander` | `Expand(ctx) (any, diag)` | Custom logic for standard expansion. |
| `TypedExpander` | `ExpandTo(ctx, targetType) (any, diag)` | Logic that varies based on the target AWS type. |

Sources: [internal/framework/flex/autoflex_expand.go:29-35](internal/framework/flex/autoflex_expand.go#L29-L35)

### Flatten Interface
| Interface | Method | Description |
| :--- | :--- | :--- |
| `Flattener` | `Flatten(ctx, v) diag` | Custom logic to populate a TF object from AWS data. |

Sources: [internal/framework/flex/autoflex_flatten.go:26-28](internal/framework/flex/autoflex_flatten.go#L26-L28)

## Options and Tags

AutoFlex behavior can be modified using `AutoFlexOptions` and struct tags.

- **Ignored Fields**: Fields listed in `DefaultIgnoredFieldNames` (like tags) are skipped unless explicitly handled.
- **`autoflex` Struct Tags**:
  - `-`: Ignore the field.
  - `noexpand`: Skip during Expand.
  - `noflatten`: Skip during Flatten.
  - `omitempty`: Treat empty collections/strings as Null.
  - `xmlwrapper=FieldName`: Identifies the field as an XML wrapper for the specified AWS field name.

Sources: [internal/framework/flex/autoflex_expand.go:61-68](internal/framework/flex/autoflex_expand.go#L61-L68), [internal/framework/flex/autoflex_expand.go:656-670](internal/framework/flex/autoflex_expand.go#L656-L670), [internal/framework/flex/autoflex_flatten.go:735-750](internal/framework/flex/autoflex_flatten.go#L735-L750)

## Conclusion

AutoFlex reduces boilerplate code in Terraform resources by automating standard data mapping. It provides a flexible framework that handles complex AWS API patterns like XML wrappers while allowing for manual overrides via custom interfaces and struct tags.

Sources: [internal/framework/flex/autoflex_expand.go:37-52](internal/framework/flex/autoflex_expand.go#L37-L52), [internal/framework/flex/autoflex_flatten.go:34-52](internal/framework/flex/autoflex_flatten.go#L34-L52)
