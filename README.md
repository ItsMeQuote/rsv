<div align="center">
  <h1>RSV Stage Versioning</h1>
  <p>Versioning that gives the developer a choice.</p>
</div>

---

## What is RSV?

**RSV Stage Versioning** (*RSV*, a recursive acronym) is an independent, universal versioning system designed to provide developers with flexibility and control over how their projects are versioned.

RSV uses four numerical components, each representing a different aspect of a project's development and changes.

The system also supports optional named identifiers for additional release classification.

## Version Format

The standard RSV version format consists of four numerical components:

```text
vSTAGE.INCOMPATIBLE.FEATURE.PATCH
```

Each component has a specific purpose.

| Component | Description |
|---|---|
| `STAGE` | Represents the project's development stage. |
| `INCOMPATIBLE` | Represents backward-incompatible changes. |
| `FEATURE` | Represents significant backward-compatible additions and improvements. |
| `PATCH` | Represents minor backward-compatible changes and fixes. |

### `STAGE`

Represents the current development stage of a project.

The developer determines the meaning of each stage and decides when the project is ready to advance.

A project must start at either `0` or `1`. Stage values must be increased sequentially and cannot be skipped.

When the stage is increased, all subsequent components are reset to `0`.

For example:

1. `v0.5.10.2`
2. `v1.0.0.0`
3. `v2.0.0.0`

RSV does not impose universal definitions for individual stage values. Their meaning is determined by the developer.

### `INCOMPATIBLE`

Represents backward-incompatible changes.

This component is increased whenever a change breaks compatibility with existing material.

Examples include:

- Removing existing functionality.
- Changing existing interfaces in an incompatible way.
- Introducing incompatible changes to existing data formats.

When this component is increased, all subsequent components are reset to `0`.

Example:

1. `v1.2.4.7`
2. `v1.3.0.0`

### `FEATURE`

Represents significant backward-compatible additions and improvements.

This component is increased when substantial new functionality or capabilities are introduced without breaking compatibility.

The developer determines whether an addition is significant enough to warrant increasing this component.

When this component is increased, `PATCH` is reset to `0`.

Example:

1. `v1.2.3.4`
2. `v1.2.4.0`

### `PATCH`

Represents minor backward-compatible changes.

Typical examples include:

- Bug fixes.
- Minor improvements.
- Small functionality additions.
- Minor interface adjustments.

This component is increased without resetting the other numerical components.

Example:

1. `v1.2.3.4`
2. `v1.2.3.5`

## Extended Version Format

RSV supports an optional extension for named release identifiers.

The extended format is:

```text
vSTAGE.INCOMPATIBLE.FEATURE.PATCH-NAME.NUMBER
```

Where:

- `NAME` is a developer-defined identifier.
- `NUMBER` is a numerical identifier representing the position of a release within that named sequence.

Examples of possible identifiers include:

- `alpha`
- `beta`
- `gamma`
- `delta`
- `rc`
- `experimental`
- `nightly`
- `potato`

Example versions:

- `v1.0.0.0-alpha.1`
- `v1.0.0.0-alpha.2`
- `v1.0.0.0-beta.1`
- `v1.0.0.0-rc.1`
- `v1.0.0.0-gamma.3`

Named identifiers are optional and can be used whenever additional release classification is needed.

The numerical identifier is mandatory whenever a named identifier is used.

The developer is free to change the named identifier without necessarily changing its numerical identifier.

RSV does not impose a predefined vocabulary for named identifiers.

## Version Incrementing

RSV follows a hierarchical incrementing structure.

When a numerical component is increased, all subsequent numerical components are reset to `0`.

| Changed component | Result |
|---|---|
| `STAGE` | Reset `INCOMPATIBLE`, `FEATURE` and `PATCH`. |
| `INCOMPATIBLE` | Reset `FEATURE` and `PATCH`. |
| `FEATURE` | Reset `PATCH`. |
| `PATCH` | No subsequent numerical components to reset. |

### Example

Starting version:

- `v0.0.0.0`

A minor change:

- `v0.0.0.1`

A significant compatible addition:

- `v0.0.1.0`

An incompatible change:

- `v0.1.0.0`

A stage transition:

- `v1.0.0.0`

## Design Principles

RSV is built around several principles:

- **Flexibility:** Developers have control over how their projects are versioned.
- **Universality:** RSV is designed for different types of projects and use cases.
- **Clarity:** Each numerical component has a distinct purpose.
- **Independence:** RSV defines its own versioning structure and conventions.
- **Extensibility:** Optional named identifiers provide additional classification possibilities.

## License

RSV Stage Versioning is licensed under the **Creative Commons Attribution-ShareAlike 4.0 International License (CC BY-SA 4.0)**.

See [LICENSE.txt](LICENSE.txt) for the full license text.

For more information, visit the [official Creative Commons license page](https://creativecommons.org/licenses/by-sa/4.0/).
