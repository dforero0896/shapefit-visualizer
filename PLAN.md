# ShapeFit Visualization Enhancement Plan

## Overview
Add two new features to better visualize and understand ShapeFit parameters:
1. **Tangent visualization**: Show the tangent line at pivot k_p to visualize δm
2. **ShapeFit extraction tab**: Extract ShapeFit parameters from cosmological power spectra in real-time

## Phase 1: Tangent Visualization (δm visualization)

### Task 1.1: Add tangent toggle state
- [ ] Add `showTangent: boolean` state to App component
- [ ] Add toggle button in the UI (near the plot mode selector)

### Task 1.2: Compute tangent line data
- [ ] In `powerSpectrum.ts`, add function `computeTangentAtPivot()`:
  - Evaluate P_now(k) at k_p
  - Compute numerical derivative: d ln P_now / d ln k at k_p
  - This derivative equals δm (by definition)
  - Generate tangent line points in log-log space:
    ```
    ln P_tangent(k) = ln P(k_p) + δm * (ln k - ln k_p)
    ```
  - Convert back to linear space for plotting
- [ ] Return tangent data in `PowerSpectrumResult` interface

### Task 1.3: Render tangent line on plot
- [ ] Add tangent line to main power spectrum plot
- [ ] Use distinct style (dashed line, different color)
- [ ] Add label showing "δm = {value}"
- [ ] Ensure tangent line extends across visible k range

### Task 1.4: Test tangent visualization
- [ ] Verify tangent passes through P(k_p)
- [ ] Check that changing δm slider updates tangent slope
- [ ] Confirm tangent slope matches δm value
- [ ] Test with both linear and nonlinear spectra

---

## Phase 2: ShapeFit Parameter Extraction Tab

### Task 2.1: Create new tab structure
- [ ] Add tab navigation (e.g., "Template Mode" | "Extraction Mode")
- [ ] Create `ShapeFitExtractionPanel` component
- [ ] Keep existing ShapeFit sliders in "Template Mode"
- [ ] Show extracted parameters as read-only values in "Extraction Mode"

### Task 2.2: Implement parameter extraction functions
- [ ] In `powerSpectrum.ts`, add `extractShapeFitParams()`:
  - **Input**: cosmological P(k) curve, pivot k_p
  - **Output**: extracted ShapeFit parameters
  
  Extraction logic:
  - **δm**: Compute d ln P_now / d ln k at k_p (numerical derivative)
  - **δn**: Fit overall slope away from pivot (or use n_s - n_s_fid)
  - **δA**: P_now(k_p) / P_now_fid(k_p) (amplitude ratio at pivot)
  - **δc**: Second derivative d²ln P / d(ln k)² at k_p
  - **δε**: Shift in equality scale (from turnover position)
  - **δγ**: Wiggle amplitude from P(k)/P_now(k) oscillations

### Task 2.3: Add fiducial cosmology reference
- [ ] Store "fiducial" cosmological parameters (default Planck 2018)
- [ ] Compute fiducial P_fid(k) once
- [ ] Use as reference for extracting relative ShapeFit parameters

### Task 2.4: Real-time extraction display
- [ ] When cosmological parameters change:
  - Recompute P(k) with new cosmology
  - Extract ShapeFit parameters
  - Update display with extracted values
- [ ] Show comparison: "Extracted δm = X" vs "Template δm = Y"
- [ ] Display uncertainty estimates (optional, from numerical errors)

### Task 2.5: Add visualization of extraction process
- [ ] Show P_now(k) with extracted tangent line
- [ ] Highlight pivot point k_p
- [ ] Show wiggle factor W(k) = P(k)/P_now(k)
- [ ] Display extracted parameters in a table/card

### Task 2.6: Test extraction accuracy
- [ ] Test with known cosmological variations:
  - Change Ω_m → should affect δm, δε
  - Change n_s → should affect δn
  - Change σ₈ → should affect δA
- [ ] Verify extracted parameters match expected trends
- [ ] Compare with direct template application (round-trip test)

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
