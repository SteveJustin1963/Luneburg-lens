The image shows a **Luneburg lens** (also spelled Luneburg or Lüneburg lens), a fascinating spherical device used primarily in microwave/radar applications. It's a type of **gradient-index lens** — meaning the material's refractive index (how much it bends electromagnetic waves) changes gradually from the center to the edge.

### How a Luneburg Lens Works
In the classic design (proposed by Rudolf Luneburg in 1944), the refractive index n varies radially according to:

n(r) = √[2 - (r/R)²]

- r = distance from the center
- R = radius of the sphere
- At the center (r = 0): n ≈ √2 ≈ 1.41 (highest density)
- At the surface (r = R): n = 1 (matches free space/air)

This profile has a remarkable property: incoming parallel rays (like a plane wave from a distant radar) from **any direction** get focused perfectly to a single point **on the opposite surface** of the sphere — with almost no aberrations.

If you place a small metal plate, cap, or reflector exactly at that focal point on the back side, the energy reflects back along the exact same path → the lens acts as a very efficient **retroreflector**. It bounces the radar signal straight back toward the source with high gain.

This makes the device appear extremely bright on radar — much larger radar cross-section (RCS) than its physical size would suggest (RCS scales roughly with the fourth power of the diameter in many cases).

### Why the Construction Looks Like That
The perfect continuous gradient is hard to manufacture, so real Luneburg lenses (especially DIY/homemade or experimental ones) are built as **layered approximations**:
- Multiple concentric shells/layers
- Each layer has a slightly different dielectric constant (permittivity)
- Outer layers → lower density/index (often foam-like)
- Inner layers → higher density/index

In your photo:
- The sphere is wrapped in a white mesh/net-like material (likely foam, plastic lattice, or low-density dielectric support/structure to hold layers).
- It's sitting inside what looks like a foam-lined box or test fixture (orange/blue foam probably for mounting or absorbing stray energy during testing).
- Wires might be for some feed/measurement setup, or perhaps unrelated to the lens itself.

This layered, discretized approach is common in homemade or low-cost versions (often 3D-printed lattices, stacked foam shells, or even polystyrene with holes/drilled patterns to simulate the gradient). More layers → closer to ideal performance.

### Common Uses
- **High-gain microwave antennas** — Place a small feed (antenna) on the surface → the lens collimates it into a directed beam (works in reverse of the focusing mode).
- **Radar calibration targets** — Creates known, strong RCS spheres for testing radar systems.
- **Stealth aircraft training** — F-35, F-22, B-2 etc. sometimes carry removable Luneburg lens reflectors during peacetime flights/training so friendly radars/controllers can see them normally (and to avoid accidentally revealing the real low-RCS signature to outsiders).
- **Decoys/drones** — Small drones or UAVs mount them to appear like much larger aircraft on enemy radar (electronic warfare trick).
- Experimental RF/antenna research.

In short: it's not a conventional lens like in eyeglasses or cameras — it's a clever spherical radar/microwave device that bends and focuses radio waves in a very efficient, omnidirectional way. The photo captures a typical experimental or DIY build of one. If this is from a specific video or project (e.g., drone-related or radar testing), feel free to share more context!

//

The classic **Luneburg lens** (the one most commonly referred to, with focal point exactly on the opposite surface) has the refractive index profile:

**n(r) = √[2 - (r/R)²]**

where:
- r is the radial distance from the center,
- R is the radius of the sphere,
- n(0) = √2 ≈ 1.414 at the center,
- n(R) = 1 at the surface (matching free space/air, so no reflection at the boundary).

This profile ensures that parallel incoming rays (plane wave) from any direction focus perfectly to a point on the diametrically opposite surface — and conversely, a point source on the surface produces a collimated (parallel) beam in the outgoing direction.

### Ray-Optics Derivation Overview
The full rigorous derivation starts from **Fermat's principle** (stationary optical path length) or the eikonal equation in geometric optics, leading to a nonlinear integral equation for n(r). Rudolf Luneburg solved this in 1944 for the specific case where one "focus" is at infinity (plane wave input) and the other is on the surface.

For the standard Luneburg lens, the key condition is that all incoming parallel rays (impact parameter b from 0 to R) must bend and meet at the same focal point after traversing the sphere.

A simplified, intuitive way to understand why n(r) = √[2 - (r/R)²] works uses **conservation of "angular momentum"** along rays (generalized Snell's law in radial symmetry) combined with the requirement for perfect focusing.

#### Key Steps in the Derivation
1. **Ray paths in spherical symmetry**  
   Rays lie in meridional planes through the center. Use polar coordinates (r, θ), where θ is the angle from some reference axis.  
   For a ray entering parallel to the axis (from infinity), the "impact parameter" is b = R sin α, where α is the entry angle at the surface.  
   Due to spherical symmetry, the quantity **n(r) · r · sin ψ** is conserved along the ray (generalized Snell's law or "angular momentum" L), where ψ is the angle between the ray tangent and the radial direction.  
   → **n(r) r sin ψ = constant = L** (along any ray).

2. **Bouger's formula / ray equation**  
   The ray path satisfies:

   **dθ/dr = (L / (n(r) r²)) / √[1 - (L / (n(r) r))²]**

   or equivalently (more commonly used form):

   **dθ = dr / (r √[(n(r) r / L)² - 1])**

   (sign depending on incoming/outgoing).

3. **Focusing condition for the classic case**  
   Incoming rays are parallel → L = b = constant for each ray (since at infinity, sin ψ_in = b / r → 0, but adjusted).  
   For perfect focusing at the opposite point (r = R, θ = π relative to entry), the total angular deflection for every ray must be exactly π radians (180° bend in direction, focusing to diametral point).  
   The integral of dθ over the entire path inside the lens must satisfy:

   **π = 2 ∫_{r_min}^R dr / (r √[(n(r) r / b)² - 1])**

   where r_min is the periapsis (closest approach to center) for that ray, found from n(r_min) r_min = b.

   This must hold for all b between 0 and R.

4. **Inverting the integral (Abel transform style)**  
   Luneburg showed this leads to a form solvable via an Abel-type integral inversion.  
   For the specific case of focal length = R (focus on surface), the integral simplifies dramatically, yielding the closed-form solution:

   **n(r) = √[2 - (r/R)²]**

   (normalized so n(R) = 1, and assuming surrounding medium n=1).

   Mathematically, after substitution and inversion, the profile emerges as the unique radial function satisfying the constant total deflection π for all impact parameters b ≤ R.

#### Why this specific form works (physical intuition)
- At the center (r=0), n=√2 → strongest bending.
- Rays near the center (small b) travel deeper, experience higher average n → more bending needed to turn 180°.
- Rays near the edge (b ≈ R) skim the surface, see mostly n≈1 → minimal bending, but still reach the focal point on the far side.
- The √(2 - x²) form exactly balances the path length and bending so **all rays arrive in phase** at the focal point (zero spherical aberration for this geometry).

For generalized Luneburg lenses (focus not on the surface, but at arbitrary distance), the solution becomes more complex — usually parametric or series expansions — but the classic case has this beautifully simple analytic expression.

If you'd like the step-by-step integral inversion math (with equations for the Abel transform), a numerical verification using code, or ray-tracing plots to illustrate, let me know!

//

Here is a **step-by-step mathematical derivation** of the classic Luneburg lens refractive index profile using the **Abel transform** (or more precisely, the inversion of an Abel-type integral equation that arises in ray optics for spherically symmetric media). This follows the standard approach from Luneburg's original work and subsequent clarifications (e.g., simplified derivations in papers like Sochacki's 1984 note or modern treatments using Abel inversion).

We normalize units so the lens radius **R = 1** (you can restore R later by replacing r → r/R). The refractive index **n(r)** is radial only, with **n(1) = 1** (matching free space).

### Step 1: Ray Path Conservation Law (Generalized Snell's Law)
For a ray in a spherically symmetric medium, the **impact parameter** (angular momentum analog) is conserved:

**n(r) · r · sin ψ = b**  (constant along the ray)

where:
- ψ = angle between the ray tangent and the local radial vector,
- b = impact parameter (0 ≤ b ≤ 1 for rays entering the lens).

At the surface (r = 1), the incoming ray is parallel (from infinity), so the entry angle α satisfies **b = sin α** (since ψ_entry = α at r = 1, n(1) = 1 → b = sin α).

### Step 2: Ray Trajectory Equation
The differential equation for the ray path (in polar coordinates, θ angle from the optic axis) is:

**dθ/dr = ± (b / r) / √[ (n(r) r / b)^2 - 1 ]**

The sign is + for incoming, - for outgoing (symmetric lens).

Because of symmetry, the total angular change from entry to exit (or to focus) is π radians for the classic case: every ray bends by exactly 180° in direction to focus at the opposite surface point.

The total deflection angle is π (independent of b).

### Step 3: Integral for Total Angle
Integrating along half the path (from turning point r_min to surface r = 1), the angle swept is π/2 (by symmetry, full path sweeps π).

The periapsis (turning point) r_min satisfies **n(r_min) r_min = b** (since sin ψ = 1 at closest approach → ψ = 90°).

The half-angle integral becomes:

**π/2 = ∫_{r_min}^{1} dr / (r √[ (n(r) r / b)^2 - 1 ])**

or equivalently (changing variable to make it Abel-like):

**π/2 = ∫_{r_min}^{1} (b dr) / (r √[ (n(r) r)^2 - b^2 ])**

This is the key equation: for **every** b ∈ [0,1], the integral must equal π/2.

### Step 4: Rewrite in Standard Abel Form
Define a new radial variable and function to match the classic Abel integral.

Common substitution (used by Luneburg and many texts): let **u = r^2** (or sometimes ξ = r^2), but the most direct Abel form uses:

Let **g(r) = n(r) r**  (the "reduced" refractive index parameter, conserved quantity g(r) sin ψ = b).

Then **g(r_min) = b**, and the integral is:

**π/2 = ∫_{r_min}^{1} dr / √[ g(r)^2 / r^2 - 1 ]**   wait — more cleanly:

From many derivations (e.g., Sochacki, Morgan, modern GRIN papers), the standard form after variable change is:

**π = 2 ∫_{r_min}^{1} dr / (r √[ (g(r)/b)^2 - 1 ])**   (full path)

But to get the Abel equation, differentiate both sides with respect to b (or use parameter l = b):

Change to variable **l = b** (l from 0 to 1), and r_min such that g(r_min) = l.

The integral equation becomes (after some algebra):

**π = 2 ∫_{l}^{g(1)} dl' / √(g(r)^2 - l'^2 )**   no — let's use the inverted form.

The standard way is to recognize it as an **Abel integral equation of the first kind**:

Define the "optical path angle function" or use the form:

Many sources write:

**Θ(b) = π**  (constant for classic case)

**Θ(b) = 2 ∫_{r_min}^1 dr / (r √[ (n(r) r / b)^2 - 1 ])**

To invert, change variable to **ρ = r^2**, or directly apply the Abel inversion formula.

### Step 5: Apply Abel Inversion
The Abel integral equation in standard form (after suitable change of variables) is often:

**f(l) = 2 ∫_l^1 (dg/dr) dr / √(g^2 - l^2)**   or similar.

A common exact form (from Luneburg and reflected in reflecting Luneburg papers, truncated Abel, etc.) is:

Let **N(ρ) = n(ρ) ρ**  (with ρ = r normalized).

Then the ray congruence condition becomes (for classic case, full 180° bend):

**π = 2 ∫_{ρ_min}^1 dρ / √( N(ρ)^2 - l^2 )**   where l = b, N(ρ_min) = l.

This is **almost** the standard Abel form, but missing a factor.

To make it exact Abel, differentiate both sides w.r.t. l (Leibniz rule under integral):

Differentiating under the integral sign:

dΘ/dl = 0 = d/dl [2 ∫_{ρ_min}^1 dρ / √(N^2 - l^2)] 

But since lower limit depends on l, it gives:

0 = 2 [ term from lower limit + integral term ]

The standard inversion for the form:

**F(l) = ∫_l^1 K(ρ) / √(ρ^2 - l^2) dρ**

has inverse:

**K(ρ) = (2/π) d/dρ ∫_ρ^1 (l dl) F'(l) / √(l^2 - ρ^2)**   or variants.

For the classic Luneburg, Luneburg showed by direct substitution or inversion that:

**N(ρ)^2 = 2 - ρ^2**

satisfies the integral exactly (you can plug in and verify the integral equals π/2 or π depending on convention).

### Step 6: Direct Inversion to Obtain n(r)
Following the Abel inversion procedure (as in reflecting Luneburg or generalized cases, but for classic):

Assume the form:

**π/2 = ∫_l^1 (d something) / √(x^2 - l^2) dx**

After variable change to x = N(ρ), or ρ = r, the inversion yields:

**n(r)^2 = 2 - r^2**

(or n(r) = √(2 - r^2) for R=1).

To see the steps more explicitly (simplified version from Sochacki-style derivations):

1. Start from **π = 2 ∫_l^1 dN / √(N^2 - l^2)**   (after changing to dN variable, since dN/dr dr term cancels in some normalizations).
2. This is exactly **π = 2 arcsin(N(1)/l) - 2 arcsin(1)** wait — no.
3. The integral ∫ dl' / √(N^2 - l'^2) = arcsin(l'/N) or similar.
4. Inverting the Abel equation **f(l) = ∫_l^1 g(ρ) / √(ρ^2 - l^2) dρ** gives **g(ρ) = (2/π) d/dρ ∫_ρ^1 l f'(l) / √(l^2 - ρ^2) dl**.
5. For f(l) = constant = π/2 (or adjusted), the derivative f'(l) = 0 leads to simple power-law or quadratic solution after boundary condition n(1)=1.

The result after carrying out the inversion (the math simplifies beautifully for this constant deflection case) is:

**n(r) = \sqrt{2 - \left(\frac{r}{R}\right)^2}**

This satisfies the integral condition for all impact parameters b, ensuring perfect focusing with no spherical aberration in this geometry.

If you'd like numerical verification (e.g., integrate the ray equation with this n(r) to confirm focus at r=R opposite side), plots via code, or the generalized case (focus at arbitrary distance), let me know!

//**Gradient-index (GRIN) lenses** are a class of optical elements where the refractive index **n** varies continuously (gradually) within the material, rather than being constant as in traditional homogeneous lenses. This gradient bends light rays smoothly inside the lens material itself, allowing focusing, collimation, or imaging without relying (or relying less) on curved surfaces.

In conventional lenses, light bends sharply only at the interfaces (Snell's law at air-glass boundaries), and the lens shape creates the power. In GRIN lenses:
- Rays follow curved paths inside due to the index gradient.
- Surfaces can be flat (plano-plano), simplifying alignment, mounting, and reducing aberrations in some cases.
- This enables compact, lightweight designs with good aberration correction.

### Types of GRIN Lenses
GRIN lenses are classified by the direction of the index gradient:

1. **Radial GRIN** (most common)  
   Index varies radially from the optical axis (cylindrical symmetry).  
   Typical profile (parabolic, for paraxial optics):  
   **n(r) = n₀ √[1 - A r²]**  (or approximated as **n(r) ≈ n₀ (1 - (A/2) r²)** for small gradients)  
   where:
   - n₀ = refractive index on axis (highest),
   - r = radial distance from axis,
   - A = gradient constant (controls focusing strength).

   This is the classic **SELFOC®** (Self-Focusing) rod lens profile, where rays follow sinusoidal paths.

   **Ray paths** in a radial GRIN lens (parabolic profile) are harmonic oscillators — sinusoidal or helical — with period independent of amplitude (entrance height/angle) in the paraxial limit.

   For a quarter-pitch (0.25P) lens: collimates light from a point on one flat face to parallel output.  
   Half-pitch (0.5P): inverts and images 1:1.  
   Full pitch (1P): reproduces the input image.

2. **Axial GRIN**  
   Index varies along the optical axis (z-direction): n(z).  
   Used to correct spherical aberration in combination with curved surfaces (e.g., mimicking aspheric behavior in simpler fabrication).

3. **Spherical GRIN** (radial in 3D, spherical symmetry)  
   Index varies with distance from center: n(r), where r is spherical radius.  
   Famous examples:
   - **Luneburg lens**: n(r) = √[2 - (r/R)²] (focuses parallel rays from any direction to the opposite surface point; ideal retroreflector or wide-angle antenna lens).
   - **Maxwell fish-eye lens**: n(r) = n₀ / [1 + (r/a)²] (perfect imaging of points inside to points on sphere).
   - **Eaton lens**: bends rays 90° (invisible cloak-like deflection in some bands).

   These use the **Abel integral** or similar inversion techniques (as we discussed earlier for Luneburg) to derive the exact n(r) for desired ray mapping.

### Mathematical Description (Paraxial Approximation for Radial GRIN)
In paraxial ray optics, the ray equation in a GRIN medium is derived from the eikonal or Hamilton's equations.

For radial GRIN, the paraxial ray height y(z) and angle θ(z) evolve as:

**dy/dz = θ**  
**dθ/dz = - (dn/dr / n) · (y / r) ≈ -A y**  (for parabolic n²(r) = n₀² (1 - A r²))

This gives simple harmonic motion:

**y(z) = y₀ cos(√A z) + (θ₀ / √A) sin(√A z)**  
**θ(z) = -y₀ √A sin(√A z) + θ₀ cos(√A z)**

The pitch length P = 2π / √A (full period of sine wave).  
Focal length for thin GRIN slice or quarter-pitch: f ≈ 1 / (n₀ √A · L), where L is length.

For dioptric power (1/f) of a radial GRIN rod (from RP-Photonics or similar derivations): equate the quadratic phase delay to that of a thin lens Δφ(r) = - (π r²)/(λ f), leading to:

**1/f = (n₀ √A / n_surround) · sin(√A L)**  (exact for finite length; approximate for short L).

### Fabrication Methods
- **Ion exchange** (e.g., Ag⁺ or Li⁺ in special glass): most common for commercial radial GRIN rods (non-toxic modern processes avoid old Tl⁺ methods).
- **Diffusion** (e.g., slow dipping or controlled heating).
- **Layered/polymer stacking** (nanolayer extrusion, 3D printing, inkjet with GRIN "inks").
- **Laser writing** or additive manufacturing for arbitrary 3D GRIN.

### Applications
- **Fiber optics**: Collimators/couplers (GRIN lens fused to fiber end for beam expansion or coupling).
- **Endoscopy & medical imaging**: Tiny rod lenses (0.3–2 mm diameter) for minimally invasive probes; used in calcium imaging, optogenetics.
- **Laser diode collimation/focusing**: Low aberrations on-axis.
- **Copiers/scanners**: Arrays of small GRIN lenses for flat-bed imaging.
- **Microwave/RF antennas**: Luneburg lenses for high-gain, wide-angle scanning (e.g., radar, 5G, satellite).
- **Biomimetic optics**: Mimic fish/cephalopod eyes for aberration correction or compact zoom systems.
- **Advanced**: Transformation optics (flat Luneburg), solar concentrators, gravitational lensing analogs in lab.

GRIN optics enable flatter, smaller, lighter systems with aberration advantages over traditional lenses, though chromatic dispersion can be higher unless compensated. The Luneburg case we discussed earlier is a special spherical GRIN example with perfect omnidirectional focusing.

If you'd like ray-tracing examples, specific profiles (e.g., code to plot rays in parabolic GRIN), or details on a particular type/application, let me know!

//


