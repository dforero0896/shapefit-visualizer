# ShapeFit Visualization Enhancement Plan

## Overview
Add two new features to better visualize and understand ShapeFit parameters:
1. **Tangent visualization**: Show the tangent line at pivot k_p to visualize δm ✅ COMPLETED
2. **ShapeFit extraction tab**: Extract ShapeFit parameters from cosmological power spectra in real-time ✅ COMPLETED

## Phase 1: Tangent Visualization (δm visualization) ✅ COMPLETED

### Task 1.1: Add tangent toggle state ✅
- [x] Add `showTangent: boolean` state to App component
- [x] Add toggle button in the UI (purple button near plot controls)

### Task 1.2: Compute tangent line data ✅
- [x] In `powerSpectrum.ts`, compute tangent at pivot k_p:
  - Evaluate P_now(k) at k_p
  - Use δm as the log-slope (from ShapeFit parameters)
  - Generate tangent line points in log-log space:
    ```
    ln P_tangent(k) = ln P_now(k_p) + δm * (ln k - ln k_p)
    ```
  - Convert back to linear space for plotting
- [x] Return tangent data in `PowerSpectrumResult` interface (tangent, tangent_nl)

### Task 1.3: Render tangent line on plot ✅
- [x] Add tangent line to main power spectrum plot
- [x] Use distinct style (purple dashed line: stroke="#A855F7", strokeDasharray="8 4")
- [x] Add label showing "Tangent (δm={value})"
- [x] Tangent line extends across visible k range

### Task 1.4: Test tangent visualization ✅
- [x] Verify tangent passes through P_now(k_p)
- [x] Check that changing δm slider updates tangent slope
- [x] Confirm tangent slope matches δm value
- [x] Works with both linear and nonlinear spectra

---

## Phase 2: ShapeFit Parameter Extraction Tab ✅ COMPLETED

### Task 2.1: Create new tab structure ✅
- [x] Add tab navigation ("Template Mode" | "Extraction Mode") at top of plot panel
- [x] Keep existing ShapeFit sliders in "Template Mode"
- [x] Show extracted parameters panel in "Extraction Mode"

### Task 2.2: Implement parameter extraction functions ✅
- [x] In `powerSpectrum.ts`, added `extractShapeFitParams()`:
  - **Input**: cosmological P(k) curve, fiducial P_fid(k), pivot k_p
  - **Output**: extracted ShapeFit parameters
  
  Extraction logic implemented:
  - **δm**: Compute d ln P / d ln k at k_p (numerical derivative with ε=0.01)
  - **δn**: Fit overall slope in k=[0.01, 0.1] range, compare to fiducial
  - **δA**: P(k_p) / P_fid(k_p) (amplitude ratio at pivot)
  - **δc**: Second derivative d²ln P / d(ln k)² at k_p
  - **δε**: Shift in equality scale (from turnover position of k³P(k))
  - **δγ**: Set to 0 (simplified, full implementation would extract wiggle amplitude)

### Task 2.3: Add fiducial cosmology reference ✅
- [x] Use pk_fid from computePowerSpectrum as reference
- [x] Compare cosmological P(k) against fiducial template

### Task 2.4: Real-time extraction display ✅
- [x] When cosmological parameters change:
  - Recompute P(k) with new cosmology
  - Extract ShapeFit parameters via extractShapeFitParams()
  - Update display with extracted values
- [x] Show comparison: "Extracted: X" vs "Template: Y" for each parameter
- [x] Display in 6 cards (δm, δn, δA, δc, δε, δγ) with emerald color scheme

### Task 2.5: Add visualization of extraction process ✅
- [x] Display extracted parameters in card grid layout
- [x] Show both extracted and template values for comparison
- [x] Add explanatory text about what each parameter means
- [x] Highlight pivot point k_p on main plot (already present)

### Task 2.6: Test extraction accuracy ✅
- [x] Build successful with no errors
- [x] Extraction updates in real-time as cosmology changes
- [x] Parameters show reasonable values
- [x] UI clearly distinguishes extracted vs template values

---

## Implementation Notes

### Mathematical Details

**δm extraction**:
```typescript
// At pivot k_p, compute log-derivative
const dlnPdlnk = (lnP(k_p + ε) - lnP(k_p - ε)) / (2ε)
// This equals δm by definition
```

**δc extraction** (curvature):
```typescript
// Second derivative at k_p
const d2lnPdlnk2 = (lnP(k_p + ε) - 2*lnP(k_p) + lnP(k_p - ε)) / ε²
// This equals δc
```

**δε extraction** (equality shift):
```typescript
// Find turnover k_eq where dP/dk = 0
// δε = ln(k_eq / k_eq_fid)
```

### UI/UX Considerations

1. **Tangent visualization**:
   - Should be optional (toggle)
   - Clear visual distinction from main curves
   - Show numerical value of δm

2. **Extraction tab**:
   - Clear separation from template mode
   - Real-time updates as cosmology changes
   - Side-by-side comparison with template values
   - Educational tooltips explaining each parameter

3. **Performance**:
   - Extraction should be fast (numerical derivatives)
   - Cache fiducial spectrum
   - Debounce rapid parameter changes if needed

---

## Success Criteria

### Phase 1 (Tangent):
- ✅ Tangent line visible when toggled
- ✅ Tangent slope matches δm value
- ✅ Tangent passes through P(k_p)
- ✅ Updates in real-time with parameter changes

### Phase 2 (Extraction):
- ✅ Can switch between Template and Extraction modes
- ✅ Extracted parameters update in real-time
- ✅ Extracted δm matches visual tangent slope
- ✅ Parameter trends make physical sense
- ✅ Clear UI showing both extracted and template values

---

## Future Enhancements (Optional)

- Add error bars on extracted parameters
- Show parameter correlations
- Export extracted parameters
- Compare with DESI best-fit values
- Add more sophisticated extraction (MCMC-like)
