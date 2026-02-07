# Pages-API v5 Migration Plan

## Status: NEEDS PORT

Current: Geode 4.9.0 / GD 2.2074
Target: Geode 5.0.0-alpha.1 / GD 2.2081

## Dependencies

| Dependency | v5 Index | Version |
|-----------|----------|---------|
| `geode.node-ids` | YES | 1.22.0-beta.1 |

## Changes Required

### 1. mod.json — Version bumps
- `geode`: `4.9.0` → `5.0.0-alpha.1`
- `gd.win/android/mac/ios`: `2.2074` → `2.2081`
- `dependencies.geode.node-ids.version`: `>=v1.18.0` → `>=v1.22.0`

### 2. src/PageMenu.cpp — Fix `ignoreInvisibleChildren` (line 144)
**Problem**: `Layout::ignoreInvisibleChildren()` moved to `AxisLayout` in v5.
```cpp
// Old (line 144):
if (Layout* layout = getLayout()) {
    layout->ignoreInvisibleChildren(true);
}
// New:
if (AxisLayout* layout = typeinfo_cast<AxisLayout*>(getLayout())) {
    layout->ignoreInvisibleChildren(true);
}
```

### 3. No other code changes needed
After investigation, these APIs are still available in v5:
- `CallFuncExt::create()` — still in `Geode/utils/cocos.hpp`
- `schedule_selector()` — still in `CCObject.h`
- `menu_selector()` — still in `CCObject.h`
- `m_fields.self()` — still the standard Modify field access pattern

## Build & Test Plan
1. Apply changes above
2. Build with `geode build`
3. Commit and push to `v5-compat` branch on `netsecprogrammer/Pages-API`
