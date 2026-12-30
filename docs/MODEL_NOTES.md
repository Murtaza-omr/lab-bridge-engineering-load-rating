# LAB 64 — Model Notes / ملاحظات النماذج

المطور مرتضى / Developer Mortada · Developer: MURTAZA · MURTAZA ENGINEERING & TECHNOLOGY LABS

Educational only. Not bridge design, official load rating, inspection, or safety assessment.
تعليمي فقط. ليس تصميم جسر ولا تقييم حمولة رسمياً ولا فحصاً ولا تقييم سلامة.

## 1. Influence lines & moving loads
Simply supported span L, section x. Exact ordinates: η_M(a)=a(L−x)/L for a≤x, x(L−a)/L for a≥x; η_V(a)=−a/L for a<x, (L−a)/L for a≥x; left-reaction η_R(a)=(L−a)/L. Axle train scanned at 0.05 m steps in both travel directions; reported maxima are exact to that scan resolution. Envelope sampled at 61 sections. Equivalent UDL moment w·x(L−x)/2. Default truck (35/145/145 kN @ 4.3 m) is educational, not an official design vehicle; no lane load, multiple-presence, distribution factor, or impact unless you fold them into inputs.

## 2. Girder
Rectangles summed exactly: ȳ=ΣAy/ΣA, I=Σ(bh³/12+Ad²). Composite uses transformed slab width (slabW/n, n=Es/Ec) in steel units; top-fibre stress shown is the transformed-section (steel-equivalent) stress — concrete stress ≈ σ_top/n. σ=My/I, τ=V·Q_NA/(I·t_w) with Q_NA the first moment below the neutral axis. Deflections: 5wL⁴/(384EI), PL³/(48EI), E = Es for composite, Ec for rect/T. No buckling, shear lag, stud, cracking, creep, or construction stages. Span/depth is an educational ratio only.

## 3. Deck slab (simplified, labelled)
One-way strip moments M=c·P·s/E with editable simplified coefficients c+, c− — not the AASHTO empirical deck method and not yield-line. Punching: v_c=0.33√f′c MPa on perimeter b_o=2[(a+d)+(b+d)], capacity 0.75·v_c·b_o·d (shear φ, labelled) — simplified, no size/edge effects. Reinforcement from Whitney block: M_u=φA_s f_y(d−a/2), a=A_s f_y/(0.85f′c b), solved exactly (quadratic). Crack spacing s_max=min(380(280/f_s)−2.5c_c, 300(280/f_s)), f_s=0.6f_y — simplified labelled form.

## 4. Prestressed concrete (simplified, labelled)
Rectangular section, σ=−P/A ∓ Pe·c/I ± M·c/I (tension positive), transfer with P_i=P₀(1−ΔES/f_pi) (post-elastic-shortening) and dead moment, service with P_e and dead+live. Losses are simplified labelled formulas, not the AASHTO detailed/refined method: ΔES=(E_s/E_ci)f_cgp; ΔCR=0.85φ(E_s/E_ci)f_cgp; ΔSH=ε_sh·E_s; ΔRE=relax%·f_pi. P_e=P₀(1−loss/f_pi). Camber ≈ P_e eL²/(8E_ci I) − 5wL⁴/(384E_ci I) (straight tendon, constant e). No code stress limits, anchorage, friction/wobble, or time-stepping.

## 5. Bearings & expansion (simplified, labelled)
ΔL=α·L_exp·ΔT. Elastomeric shear strain γ=|ΔL|/t_e, τ=Gγ; rotation compression strain ≈θ(a/2)/t_e. Joint gap = α·L_exp·ΔT_range + tolerance. No stability, rollover, uplift, seismic, or temperature-gradient checks.

## 6. Load rating (simplified educational, labelled)
RF=(C−γ_DC·DC−γ_DW·DW)/(γ_L·LL(1+IM)) in LRFR style with user-supplied capacity, moments and factors; inventory/operating-style values differ only by γ_L. This is **not** an official rating: no condition/system factors, no vehicle library, no distribution factors, no posting procedure. RF<1 is shown as "educational posting" only.

## 7. Fatigue (simplified, labelled)
N=A/S_r^m with editable educational A (defaults converted from AASHTO-style category constants: B≈3.93×10¹², C≈1.442×10¹², D≈7.21×10¹¹, E≈3.61×10¹¹ MPa³, m=3). Miner damage D=Σn_i/N_i per year from the user spectrum; life≈1/D years. No constant-amplitude fatigue threshold, finite-life cut-off, redundancy, or fracture assessment.

## 8. Scour screening (simplified, labelled)
Approach velocity V=Q/(B·y₁), Fr=V/√(g·y₁). Pier scour y_s=2K₁K₂a^0.65·y₁^0.35·Fr^0.43 — the HEC-18 CSU form used as **screening only** with user K₁/K₂ with y_s capped at 2.4a; no bed-material, armoring, debris, pressure-flow, or time evolution. Contraction scour y₁[(B₁/B₂)^0.64−1] is a simplified labelled expression. Margin = foundation depth − total screening scour. Not scour design or foundation assessment.

## 9. Strict CSV
Header must be exactly `load_kN,deflection_mm` or `load_kN,deflection_mm,strain_micro`. Every data row must match a strict decimal grammar in every column; malformed rows are rejected with 1-based line numbers and nothing is silently coerced or dropped. Caps: 200 KB, 5000 rows. Ordinary least squares deflection vs load (and strain vs load if present), R², residual RMSE and max |residual|. The built-in sample is synthetic and labelled as such.

## Validation
Every numeric input is range-checked; invalid input shows a bilingual error in its section and affected KPIs show —. No NaN/Infinity is displayed (formatter guards non-finite values; divisions are guarded by input ranges).
