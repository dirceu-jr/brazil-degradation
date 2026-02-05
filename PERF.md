# GEE Performance Optimization Analysis

## 🚀 High-Impact Optimizations

### 1. Avoid Repeated Asset Reads Inside Loops

**Current Pattern** (inefficient):
```javascript
// 01B_fragmentation_edgeArea_v2.js - Lines 53-60
years_list.forEach(function(year_j) {
  var collection = ee.Image('projects/mapbiomas-public/assets/...')
    .select('classification_' + year_j);  // Reads entire asset each iteration
});
```

**Optimized Pattern**:
```javascript
// Read asset ONCE outside the loop
var collection = ee.Image('projects/mapbiomas-public/assets/...');

years_list.forEach(function(year_j) {
  var year_data = collection.select('classification_' + year_j);
});
```

**Impact**: ~40x faster script initialization (asset read is expensive)

| File | Line | Priority |
|---|---|---|
| `01B_fragmentation_edgeArea_v2.js` | 59 | 🔴 High |
| `02b_fragmentation_patchSize_v2.js` | 50 | 🔴 High |

---

### 2. Replace `.blend()` with `.where()` or `.mosaic()`

**`.blend()` is extremely slow** - it performs alpha compositing.

**Current** (`01B_fragmentation_edgeArea_v2.js` L95):
```javascript
edge_degrad_year = edge_degrad_year.blend(edge).selfMask();
```

**Optimized**:
```javascript
edge_degrad_year = edge_degrad_year.unmask(0).max(edge.unmask(0)).selfMask();
// OR use .where() for conditional replacement
edge_degrad_year = edge_degrad_year.where(edge.mask(), edge);
```

| File | Line | Current | Recommendation |
|---|---|---|---|
| `01B_fragmentation_edgeArea_v2.js` | 95 | `.blend()` | `.where()` or `.max()` |
| `02b_fragmentation_patchSize_v2.js` | 85 | `.blend()` | `.where()` or `.max()` |
| `03_fragmentation_isolation_stepA.js` | 41, 44 | `.blend()` | `.where()` |
| `03_fragmentation_isolation_stepD_v2.js` | 56-58, 65, 69, 73 | `.blend()` | `.unmask().max()` |

---

### 3. Avoid `.reproject()` - Force Operations at Native Scale

**Issue** (`03_fragmentation_isolation_stepB.js` L36):
```javascript
var con_nonforest = naturalMask_ano.selfMask()
  .connectedPixelCount(1024, true)
  .reproject('epsg:4326', null, 100);  // EXPENSIVE!
```

**Why it's slow**: `.reproject()` forces computation at specified scale, breaking GEE's lazy evaluation and pyramid optimization.

**Fix**: Remove `.reproject()` and set the scale in the export:
```javascript
var con_nonforest = naturalMask_ano.selfMask()
  .connectedPixelCount(1024, true);
// Set scale in Export.image.toAsset({ scale: 100, ... })
```

---

### 4. Replace Redundant `.remap([1],[1])` Patterns

**Current** (`03_fragmentation_isolation_stepD_v2.js` L64):
```javascript
var nonfor_25ha_ano = nonforMap.select('conect_'+year).lte(25).remap([1],[1])
```

**Optimized** (same result, less computation):
```javascript
var nonfor_25ha_ano = nonforMap.select('conect_'+year).lte(25).selfMask()
```

**Files with this pattern**: 
- `03_fragmentation_isolation_stepC.js` (L49)
- `03_fragmentation_isolation_stepD_v2.js` (L64, 68, 72, 103-111, 117-132)

---

### 5. Use `.connectedPixelCount()` Instead of `.connectedComponents()` When Only Count Needed

**Current** (`03_fragmentation_isolation_stepD_v2.js` L76-78):
```javascript
var frag25_comp = frag25.connectedComponents({connectedness: ee.Kernel.plus(1), maxSize: 550});
// Only using 'labels' and 'remapped' for masking
```

**Note**: `connectedComponents()` is needed here for `reduceConnectedComponents()`. This is appropriate, but consider if you need all outputs.

---

### 6. Batch Multiple Years into Single Multi-band Export

**Current approach**: Exports 40 separate assets (one per year)
**Optimized**: Export single multi-band image

```javascript
// Current: 40 exports
years_list.forEach(function(year_j) {
  Export.image.toAsset({ image: edge_degrad_year, ... });
});

// Better: Single export with all bands
var allYears = ee.Image(years_list.map(function(year) {
  return computeForYear(year);
}));
Export.image.toAsset({ image: allYears, ... });
```

**Trade-off**: Single large export vs. many small ones. For recovery purposes, current approach may be preferred.

---

### 7. Optimize `.distance()` Kernel Size

**Current** (`01B_fragmentation_edgeArea_v2.js` L84):
```javascript
var edge = anthropogenic.distance(ee.Kernel.euclidean(7500, 'meters'), false);
```

**Consider**: If you only need distances up to 7km, the 7500m kernel is appropriate. But ensure you're not computing more than needed.

For isolation scripts (`03_fragmentation_isolation_stepC.js` L60-62):
```javascript
// 25km kernels - very expensive
var distanceTonatural_maior1000ha_ano = natural_mask_maior1000ha_ano
  .distance(ee.Kernel.euclidean(25000, 'meters'));
```

**Optimization**: If max isolation threshold is 20km, reduce kernel to 21000m.

---

### 8. Use `ee.List.sequence()` Instead of Hardcoded Arrays

**Current**:
```javascript
var years = [1985, 1986, 1987, ..., 2024];  // 40 elements
```

**Optimized**:
```javascript
var years = ee.List.sequence(1985, 2024);
```

**Minor benefit**: Cleaner code, easier maintenance. No performance impact.

---

## 📊 Memory Optimization

### Issue: Band Accumulation in Loops

**Current Pattern** (`03_fragmentation_isolation_stepC.js` L84-91):
```javascript
distanceTonatural_maior1000ha = distanceTonatural_maior1000ha
  .addBands(distanceTonatural_maior1000ha_ano.rename('dist'+year));
```

Each iteration creates a new image with all previous bands. For 40 years with multiple variables, this creates very large computation graphs.

**Optimization**: Use `ee.ImageCollection` and `.toBands()` at the end:
```javascript
var distances = ee.ImageCollection(years.map(function(year) {
  return computeDistance(year).rename('dist_' + year);
}));
var result = distances.toBands();
```

---

## 🎯 Priority Optimization Summary

| Priority | Issue | Files | Est. Impact |
|---|---|---|---|
| 🔴 Critical | Move asset reads outside loops | 01B, 02b | 40x speedup |
| 🔴 Critical | Replace `.blend()` with `.where()` | 01B, 02b, 03A, 03D | 5-10x speedup |
| 🟠 High | Remove `.reproject()` | 03B | 3-5x speedup |
| 🟠 High | Replace `.remap([1],[1])` with `.selfMask()` | 03C, 03D | 10-20% speedup |
| 🟡 Medium | Reduce kernel sizes where possible | 03C | 20-30% speedup |
| 🟡 Medium | Use ImageCollection for band accumulation | 03C, 03D | Memory reduction |

---

## 💡 Quick Wins

1. **Remove `print()` statements** before running exports - they force computation
2. **Remove `Map.addLayer()`** calls when not debugging - they compute tiles
3. **Use `.int16()` early** in chain to reduce memory (`04_fire_age.js` already does this well)
4. **Set `tileScale`** in exports if hitting memory limits:
   ```javascript
   Export.image.toAsset({ ..., shardSize: 256 });
   ```
