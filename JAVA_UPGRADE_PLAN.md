# Java 8 → Java 25 Upgrade Plan: Bytecode Viewer

**Application:** Bytecode Viewer (BCV) v2.13.2  
**Current Target:** Java 8 (source/target 1.8)  
**Target Version:** Java 25  
**Date:** 2026-05-12  

---

## 1. Dependency Compatibility

### Critical Updates Required

| Dependency | Current | Target | Reason |
|---|---|---|---|
| google-java-format | 1.7 | 1.25+ | Versions ≥1.8 require Java 11+; latest requires Java 17+ |
| jadx (core, dex-input, smali-input, java-convert) | 1.4.7 | 1.5+ | Versions ≥1.5 require Java 11+ |
| darklaf-core | 3.0.2 | 3.0.2 (keep) | Newer versions require Java 17+; current works on Java 25 |
| rsyntaxtextarea | 3.6.0 | 3.6.0 (keep) | 4.0 will require Java 11+; current is compatible |
| GraalVM js (commented out) | 21.2.0 | 24.x+ | Required to replace Nashorn; needs Java 17+ |

### Dependencies Already Compatible with Java 25

| Dependency | Version | Notes |
|---|---|---|
| ASM | 9.9.1 | Supports Java 25 bytecode |
| Guava | 33.5.0-jre | Java 8+ compatible |
| Gson | 2.13.2 | Java 8+ compatible |
| Commons IO/Lang3/Text/Compress/CLI/Codec | Latest | Java 8+ compatible |
| CFR | 0.152 | Java 8+ compatible |
| Procyon | 0.6.0 | Java 8+ compatible |
| SLF4J | 2.0.17 | Java 8+ compatible |
| JavaParser | 3.27.1 | Java 8+ compatible |
| Apktool | 2.12.1 | Java 8+ compatible |
| dex2jar | 2.4.34 | Java 8+ compatible |
| smali | 3.0.9 | Java 8+ compatible |

### Local/Custom Dependencies (Require Manual Verification)

| Dependency | Version | Risk |
|---|---|---|
| jd-gui | 1.6.6bcv | Custom fork; may use internal APIs |
| byteanalysis | 1.0bcv | Custom; needs bytecode-level testing |
| fernflower (ThexXTURBOXx) | e0d44f4 | JitPack build; verify Java 25 compat |
| webp-imageio (ThexXTURBOXx) | 901abbd | Native code; verify platform support |

---

## 2. Upgrade Sequencing

### Phase 1: Minimum Viable — Java 11 (Weeks 1–3)

1. **Update `pom.xml` compiler settings** to Java 11 (`<java.version>11</java.version>`)
2. **Fix `ClassPathLoader`** — Replace `URLClassLoader` reflection hack with Java 9+ compatible approach (use `Instrumentation` API or custom classloader)
3. **Replace Nashorn scripting** — Add GraalVM JS dependency for JavaScript plugin support, or switch to standalone script execution
4. **Update google-java-format** to latest Java 11-compatible version (≥1.8)
5. **Update jadx** to latest (≥1.5.0)
6. **Verify all CI matrix builds pass**

### Phase 2: Module System Compliance — Java 17 (Weeks 4–6)

7. **Add JVM flags** for module access (`--add-opens`) as transitional measure
8. **Refactor `setAccessible` calls** in `MiscUtils`, `AllatoriStringDecrypter`, `ZStringArrayDecrypter`
9. **Remove or replace `SecurityManager`** (`SecurityMan.java`) — deprecated since Java 17, removed in Java 24
10. **Update darklaf** if newer Java 17+ version is available and stable
11. **Add `module-info.java`** (optional, for future-proofing)

### Phase 3: Full Java 25 — (Weeks 7–9)

12. **Update `pom.xml`** to target Java 25
13. **Remove all `--add-opens` workarounds** — replace with proper API usage
14. **Adopt new language features** where beneficial (records, sealed classes, pattern matching)
15. **Update Maven plugins** to latest versions supporting Java 25
16. **Final integration testing** across all decompiler backends

---

## 3. Breaking Changes (Java 8 → Java 25)

### Removed APIs (Will Cause Compilation/Runtime Failures)

| Change | Java Version | Impact on BCV |
|---|---|---|
| **SecurityManager removed** | Java 24 (JEP 486) | `SecurityMan.java` — entire class must be replaced or removed. `BytecodeViewer.java:175` calls `System.setSecurityManager()` |
| **Nashorn removed** | Java 15 (JEP 372) | `JavascriptPluginLaunchStrategy.java` — uses `nashorn` engine by name |
| **URLClassLoader no longer system classloader** | Java 9 | `ClassPathLoader.java:38` — cast `ClassLoader.getSystemClassLoader()` to `URLClassLoader` throws `ClassCastException` |
| **Strong encapsulation** | Java 16+ (JEP 396) | `setAccessible(true)` on JDK internals fails without `--add-opens` |

### Deprecated/Changed Behavior

| Change | Java Version | Impact |
|---|---|---|
| `finalize()` deprecated for removal | Java 9+ | Audit for any finalizer usage |
| Applet API removed | Java 17 | No direct impact (desktop app) |
| `javax.xml.bind` (JAXB) removed | Java 11 | No direct usage found |
| Sealed classes, records | Java 17+ | No breakage; opportunity for improvement |
| String concatenation via `invokedynamic` | Java 9+ | Performance improvement, no code change needed |
| Default UTF-8 charset | Java 18 (JEP 400) | May affect file I/O if platform encoding was assumed |
| Thread.stop/suspend/resume throw UOE | Java 20+ | Audit thread management code |
| `com.sun.tools.javap` package relocation | Java 9+ | `JavapDisassembler.java:89` — loads `com.sun.tools.javap.Main` via reflection |

### Module System Impact

| File | Issue |
|---|---|
| `ClassPathLoader.java` | Reflects into `URLClassLoader.addURL()` — private method, blocked by module system |
| `MiscUtils.java:275-276` | `getDeclaredField("m")` + `setAccessible(true)` on environment map — blocked |
| `AllatoriStringDecrypter.java:261` | `setAccessible(true)` on decrypter method — may need `--add-opens` |
| `JavapDisassembler.java:86-89` | Loads `com.sun.tools.javap.Main` from `tools.jar` — tools.jar removed in Java 9 |

---

## 4. Migration Strategy

### SecurityManager Replacement

The `SecurityMan` class provides:
- **Exec sandboxing** (currently disabled via `DISABLE_EXEC_SANDBOX = true`)
- **Disk write sandboxing** (currently disabled via `DISABLE_DISK_WRITE_SANDBOX = true`)
- **System.exit blocking** (active)
- **Port listen blocking** (active)

**Recommended approach:**
- Since both sandboxes are already disabled, remove `SecurityMan` entirely
- Replace `System.exit` blocking with a shutdown hook or custom exit handler
- Replace port-listen blocking with application-level checks
- Consider using Java's `ProcessBuilder` restrictions or OS-level sandboxing for plugin execution

### Nashorn/ScriptEngine Replacement

**Option A (Recommended): GraalVM JavaScript**
```xml
<dependency>
    <groupId>org.graalvm.polyglot</groupId>
    <artifactId>polyglot</artifactId>
    <version>24.x</version>
</dependency>
<dependency>
    <groupId>org.graalvm.polyglot</groupId>
    <artifactId>js</artifactId>
    <version>24.x</version>
</dependency>
```
- Already commented out in pom.xml (older version)
- Supports `javax.script.ScriptEngine` compatibility mode
- Also provides Python and Ruby support (can unify all plugin strategies)

**Option B: Standalone script execution**
- Execute scripts via `ProcessBuilder` with external runtime
- Less integrated but simpler

### ClassPathLoader Fix

Replace the reflection-based `URLClassLoader.addURL()` hack:

```java
// Java 9+ approach using Instrumentation or custom ClassLoader
// Option 1: Use a custom URLClassLoader instance (not system classloader)
URLClassLoader customLoader = new URLClassLoader(new URL[]{url}, getClass().getClassLoader());

// Option 2: Use ServiceLoader or module path
```

### Reflection Access Migration

For `setAccessible` calls that operate on application code (not JDK internals):
- These will continue to work within the same module/unnamed module
- Only JDK internal access is blocked by default

For JDK internal access (`MiscUtils` environment map hack):
- Replace with proper API alternatives
- Use `ProcessBuilder.environment()` for environment manipulation

### JavapDisassembler Fix

`tools.jar` no longer exists in Java 9+. The `javap` tool is now a module:
- Use `ToolProvider.findFirst("javap")` (Java 9+)
- Or invoke `javap` as an external process via `ProcessBuilder`

---

## 5. Testing Strategy

### Critical Test Areas

#### P0 — Must Pass (Blocks Release)

| Area | What to Test | Risk |
|---|---|---|
| Application startup | App launches without `SecurityManager` crash | SecurityManager removed |
| Class loading | External JARs load correctly without `URLClassLoader` hack | Module system |
| All decompilers | CFR, Procyon, FernFlower, JADX, JD-GUI produce output | Dependency compat |
| JavaScript plugins | Plugin execution with GraalVM replacement | Nashorn removed |
| File I/O | Open/save JAR, APK, DEX, class files | UTF-8 default change |
| Javap disassembler | Disassembly output renders correctly | tools.jar removal |

#### P1 — High Priority

| Area | What to Test | Risk |
|---|---|---|
| Groovy/Ruby/Python plugins | ScriptEngine-based plugins execute | Engine availability |
| String decrypters | `AllatoriStringDecrypter`, `ZStringArrayDecrypter` | Reflection access |
| APKTool integration | APK decompilation/recompilation | Process execution |
| Hex viewer (bined) | Binary data display and editing | Dependency compat |
| Dark theme (darklaf) | UI renders correctly on Java 25 | Swing internals |
| Malware scanner | All scan modules function | SecurityManager references |

#### P2 — Regression Testing

| Area | What to Test |
|---|---|
| Search functionality | Text/hex/regex search across loaded classes |
| Export operations | Export as ZIP, JAR, decompiled source |
| Multi-file loading | Load multiple JARs simultaneously |
| Memory usage | No significant regression in heap usage |
| Native libraries | webp-imageio loads correctly on all platforms |

### Testing Approach

1. **Automated CI** — Update GitHub Actions matrix to build with Java 25 as primary target
2. **Manual smoke test** — Load a complex APK and JAR, verify all decompiler outputs
3. **Plugin regression** — Run all example plugins from `/plugins/` directory
4. **Platform testing** — Verify on Windows, macOS, Linux (native library concerns)
5. **Performance baseline** — Compare startup time and decompilation speed vs Java 8 build

### Recommended CI Matrix After Upgrade

```yaml
java: ['17', '21', '25']  # Drop 8 and 11 support
```

---

## 6. Risk Assessment

| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| SecurityManager removal breaks startup | **High** | **High** | Remove before targeting Java 24+ |
| Nashorn removal breaks JS plugins | **High** | **Medium** | GraalVM JS is a drop-in via ScriptEngine SPI |
| ClassPathLoader reflection fails | **High** | **Low** | Already broken on Java 9+; likely dead code path |
| darklaf Swing internals break | **Medium** | **Medium** | Test early; fallback to system L&F |
| webp-imageio native lib incompatible | **Low** | **Low** | Graceful fallback to no WebP support |
| Third-party decompilers produce wrong output | **Low** | **High** | ASM 9.9.1 supports Java 25; test each decompiler |

---

## 7. Estimated Timeline

| Phase | Duration | Milestone |
|---|---|---|
| Phase 1: Java 11 baseline | 3 weeks | All core features work on Java 11 |
| Phase 2: Java 17 compliance | 3 weeks | Module system issues resolved |
| Phase 3: Java 25 target | 2 weeks | Full Java 25 support, CI green |
| Stabilization & testing | 2 weeks | Release candidate |
| **Total** | **~10 weeks** | |

---

## 8. Open Questions

1. Should Java 8 support be maintained via multi-release JARs, or is a clean break acceptable?
2. Is the `SecurityMan` exec/write sandbox planned to be re-enabled, or can it be removed entirely?
3. Are Groovy/Ruby/Python plugins actively used, or can they be deprecated in favor of Java-only plugins?
4. Should the minimum supported Java version be 17 (current LTS) or 21 (latest LTS)?
