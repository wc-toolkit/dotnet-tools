---
"@wc-toolkit/dotnet-tools": patch
---

Declare `@wc-toolkit/cem-generator` (`^1.0.0`) as an optional peer dependency, since `dotnetTypesGeneratorPlugin` is used with the generator's `plugins` option. The package doesn't import the generator, so this changes no runtime behavior.
