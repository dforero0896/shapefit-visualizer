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
  - Evaluate the plotted curve at k_p (`pknow` linear / `pk_nl` nonlinear)
  - Compute its local log-slope `(d ln P / d ln k)|_{k_p}` numerically
  - Generate tangent line points in log-log space:
    ```
    ln P_tangent(k) = ln P_now(k_p) + (d ln P_now / d ln k)|_{k_p} * (ln k - ln k_p)
    ```
  - Convert back to linear space for plotting
- [x] Return tangent data in `PowerSpectrumResult` interface (tangent, tangent_nl)

### Task 1.3: Render tangent line on plot ✅
- [x] Add tangent line to main power spectrum plot
- [x] Use distinct style (purple dashed line: stroke="#A855F7", strokeDasharray="8 4")
- [x] Add label showing "Tangent (δm={value})"
- [x] Tangent line extends across visible k range

### Task 1.4: Test tangent visualization ✅
- [x] Verify tangent passes through the plotted curve at k_p
- [x] Check that changing δm slider tilts the tangent (template steepening at pivot)
- [x] Confirm tangent slope matches the local slope of the plotted spectrum
- [x] Works with both linear and nonlinear spectra

---

## Phase 2: ShapeFit Parameter Extraction Tab ✅ COMPLETED

### Task 2.1: Create new tab structure ✅
- [x] Add tab navigation ("Template Mode" | "Extraction Mode") at top of plot panel
- [x] Keep existing ShapeFit sliders in "Template Mode"
- [x] Show extracted parameters panel in "Extraction Mode"

### Task 2.2: Implement parameter extraction functions ✅
- [x] In `powerSpectrum.ts`, added `extractShapeFitParams()` following desilike's `ShapeFitTheory`:
  - **Input**: unmodified linear P(k) and P_now(k) of the current cosmology, fixed fiducial reference (`DEFAULT_COSMO`) spectra, cosmology parameters, pivot k_p, n_varied flag, redshift
  - **Output**: extracted ShapeFit parameters (δm, δn, δA, δc, δε, δγ, δf, q∥, q⊥)

  Extraction logic implemented (cosmology-only, ShapeFitTheory definitions):
  - **s = r_d/r_d,fid** from the EH98 analytic sound-horizon approximation
  - **δm**: local no-wiggle log-slope difference at k_p/s, `m − m_fid`; with `n_varied` the primordial P(k)·k tilt is divided out first
  - **δn**: `n_s − n_s,fid` (primordial spectral index difference, purely cosmological)
  - **δA**: `A_p/A_p,fid` with `A_p = P_now(k_p/s)/s³`
  - **δc**: local second log-derivative curvature difference at k_p/s
  - **δε**: tilt-free turnover shift plus `ln s`
  - **δγ**: `rms_phase_detrend` wiggle-depth estimator over phase x = k·r_d
  - **δf**: growth-rate × amplitude ratio using f(z) ≈ Ω_m(z)^0.55
  - **q∥, q⊥**: flat-ΛCDM D_H/r_d and D_M/r_d distance ratios

### Task 2.3: Add fiducial cosmology reference ✅
- [x] Compute fixed Planck 2018 reference (`DEFAULT_COSMO`, `DEFAULT_SHAPEFIT`) at the current redshift
- [x] Compare the current linear spectrum against that fixed fiducial reference (no longer the same cosmology)
- [x] Cosmological controls use Ω_cdm and Ω_b independently; all equations use total matter Ω_m = Ω_cdm + Ω_b

### Task 2.4: Real-time extraction display ✅
- [x] When cosmological parameters change:
  - Recompute unmodified linear spectra with the new cosmology
  - Extract ShapeFit parameters via extractShapeFitParams()
  - Update display with extracted values
- [x] Show comparison: "Extracted: X" vs "Template: Y" for each parameter
- [x] Display in 9 cards (δm, δn, δA, δc, δε, δγ, δf, q∥, q⊥) with emerald color scheme

### Task 2.5: Add visualization of extraction process ✅
- [x] Display extracted parameters in card grid layout
- [x] Show both extracted and template values for comparison
- [x] Add explanatory text about what each parameter means
- [x] Highlight pivot point k_p on main plot (already present)

### Task 2.6: Test extraction accuracy ✅
- [x] Build successful with no errors
- [x] Null cosmology + fiducial gives δm=δn=δc=δε=δγ=0, δA=δf=q∥=q⊥=1
- [x] Template slider modifications do not change extracted values (except n_varied switch)
- [x] Extracted values update in real-time as cosmology changes and follow physical trends
- [x] UI clearly distinguishes extracted vs template values

---

## Implementation Notes

### Mathematical Details

**ShapeFitTheory extraction** (desilike `ShapeFitTheory`, `s = r_d/r_d,fid`, `L = ln(k/k_p)`):
```typescript
// rd: EH98 analytic sound horizon
//   s = 44.5 ln(9.83/(Ω_m h²)) / sqrt(1 + 10 (Ω_b h²)^0.75) [Mpc]
//
// δm = m - m_fid
//   m = d ln P_now^eff / d ln k |_{k_p/s},   P_now^eff = P_now / (P_prim k) if n_varied
// δn = n_s - n_s,fid
// δA = A_p / A_p,fid,   A_p = P_now(k_p/s) / s³
// δc = d² ln P_now^eff / d (ln k)² |_{k_p/s} - fiducial curvature
// δε = ln[k_turn(P_now, n_s) / k_turn(P_now,fid, n_s,fid)] + ln s
//   k_turn: zero of the log-slope of P_now(k) k^{-(n_s-1)}
// δγ = rms_x(ln W - poly3[ln W]) / rms_x,fid - 1,  x = k r_d,  W = P/P_now
// δf = (f sqrt(A_p)) / (f sqrt(A_p))_fid,   f ≈ Ω_m(z)^0.55
// q∥ = (D_H/r_d)/(D_H/r_d)_fid,  q⊥ = (D_M/r_d)/(D_M/r_d)_fid
```
The forward template uses `tilt = exp[δm/a·tanh(aL) + δn·L + (δc/2)·L²]`, matching current desilike `ShapeFitSpectrum2Template`. This extraction intentionally does not invert the template: it is the cosmology-to-ShapeFit map, so template modifications are not recovered (purely cosmological parameters such as δn reflect the cosmology). `n_varied = True` when the template δn slider is non-zero, changing m to the shape-only slope.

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
- ✅ Tangent slope matches the local slope of the plotted curve
- ✅ Tangent passes through the plotted curve at k_p
- ✅ Updates in real-time with parameter changes

### Phase 2 (Extraction):
- ✅ Can switch between Template and Extraction modes
- ✅ Extracted parameters update in real-time
- ✅ Extracted parameters follow desilike ShapeFitTheory definitions
- ✅ Parameter trends make physical sense
- ✅ Template modifications do not leak into extracted cosmology parameters
- ✅ Clear UI showing both extracted and template values

---

## Future Enhancements (Optional)

- Add error bars on extracted parameters
- Show parameter correlations
- Export extracted parameters
- Compare with DESI best-fit values
- Use a Boltzmann no-wiggle spectrum (cosmoprimo/CLASS) instead of EH98+Syren for extraction
