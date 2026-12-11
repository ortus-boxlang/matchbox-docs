---
title: JVM Differences
description: How MatchBox modules compare with BoxLang modules on the JVM.
icon: phosphor-duotone:arrows-left-right
---

MatchBox follows BoxLang's module system: the same package layout, `ModuleConfig.bx`, settings, BIFs, components and interceptors. The difference is the backend. JVM modules can use Java; MatchBox modules use BoxLang and Rust.

## At a glance

| Feature | BoxLang (JVM) | MatchBox |
| --- | --- | --- |
| `box.json`, `ModuleConfig.bx`, settings | Yes | Yes |
| `configure()`, `onLoad()`, `onUnload()` | Yes | Yes |
| BoxLang BIFs, `@BoxBIF`, `@BoxMember` | Yes | Yes |
| Components | Yes | Yes |
| Interceptors and custom points | Yes | Yes, global pool only |
| Mappings and packaged classes | Yes | Yes |
| Nested modules, `this.modules` | Yes | Yes, literal overrides |
| Java BIFs and classes from `libs/*.jar` | Yes | No: use a [native plugin](native/index.md) |
| Native Rust plugins | No | Yes |
| `java:` classes | The real Java classes | [Class providers](capabilities/class-providers.md) |
| Services, schedulers, cache providers, JDBC drivers | Yes | No |
| Hot reload, `boxModuleReload()` | Yes | No: it throws |
| Compiled single-file modules | JAR in `modules/` | `.bxb` bundle, built with `--build-module` (0.14.0) |
| Module files read at run time | Classpath resources in the JAR | `resources/` folder, read with `resourceRead( "path@module" )` (0.14.0) |

## What is the same

A pure BoxLang module that sticks to BoxLang code usually runs on both without changes. Settings overrides use the same `modules.<name>.settings` keys in `boxlang.json`.

## What is different

### Discovery happens up front

MatchBox discovers modules before the program starts, and native binaries embed them. Because of that:

- `this.enabled`, `this.dependencies` and `this.modules` must be literal values.
- There is no hot reload. Native libraries stay loaded for the life of the process.

### Compiled bundles are MatchBox only

BoxLang loads a module from a folder or a JAR. MatchBox loads a folder, or a `.bxb` bundle: compiled MatchBox bytecode, sourceless, tied to the MatchBox version that built it. A bundle does not run on the JVM, so publish the normal module zip for BoxLang and the bundle as an extra MatchBox download. Module names are one flat registry in both, so two bundles with the same module name cannot be loaded together. See [Shipping a Module](shipping-modules.md).

### Services are a subset

The injected `boxRuntime`, `interceptorService`, `componentService` and `functionService` cover the common module tasks listed on the [Module Descriptor](module-descriptor.md#services) page. Other methods throw an error instead of quietly returning nothing. Cache, datasource, scheduler and async services are not injected.

### Events are a subset

MatchBox announces module load and unload events, function invoke events and your custom points. Application, request, template and other JVM event families are not announced.

### Some reflection is missing

`getFunctionList()` and `getComponentList()` throw. Use `functionService.hasGlobalFunction()` and `componentService.getComponentNames()` instead.

### Component flags

`ignoreEnableOutputOnly=true` and `autoEvaluateBodyExpressions=true` depend on JVM output rules and are rejected. Source-backed CFML custom tags are not supported.

### Java

There is no JVM. Java classes come from [class providers](capabilities/class-providers.md), or from the optional JNI bridge in builds that include it.

## Porting a JVM module

1. **Start with the BoxLang parts.** BIFs, components, interceptors and settings written in BoxLang usually work as they are.
2. **List the Java parts.** Each Java BIF or class needs a MatchBox backend.
3. **Write the backend.** Use BoxLang where it is fast enough, and a [native plugin](native/index.md) where it is not.
4. **Keep one API.** Use the same names and arguments, and test both with one script. See [Dual Modules](dual-modules.md).
5. **Fail clearly.** Where a feature cannot exist on MatchBox, throw a clear error.
