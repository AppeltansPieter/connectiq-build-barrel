# Connect IQ build barrel
This action builds a Monkey C barrel, a library of related code and resource information, such that it can easily be shared across Connect IQ projects.

## Inputs

| Name        | Required |Type      | Default  | Description        |
|-------------|----------|----------|----------|--------------------|
| sdkVersion  | [ ]      | `string` | `latest` | Connect IQ SDK version to use (e.g., 9.3.1, or latest) |
| jungleFile  | [x]      | `string` | `./monkey.jungle` | Path to the monkey.jungle file (relative to workspace) |
| outputPath  | [x]      | `string` | `./bin/Output.barrel` | Path where to store the barrel file (relative to workspace) |
| optimizationLevel | [] | `string` | `1` | Optimization level [0=none, 1=basic, 2=fast optimizations, 3=slow optimizations] [p=optimize performance, z=optimize code space] |
| release     | [ ]      | `boolean`| `false` | Strip debug information |
| typecheck   | [ ]      | `integer`| 2       | Type check [0=off, 1=gradual, 2=informative, 3=strict] |
| warn        | [ ]      | `boolean`| `true`  | Show compiler warnings |
| additionalArgs | [ ]   | `string` | `''`    | Addition flags passed to barrelbuild |

## Example usage

```yaml
- name: Build barrel
uses: 'appeltanspieter/connectiq-build-barrel@v1'
with:
    jungleFile: './monkey.jungle'
    outputPath: 'bin/BarrelName-VERSION.barrel'
```