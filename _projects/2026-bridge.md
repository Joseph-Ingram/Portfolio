---
layout: project
title: Pedestrian Bridge
description: Statics and Mechanics of Solids Project
technologies:
  - Structural engineering
featured: true
image: assets/images/Pratt_Truss.jpg
imagealt: Pratt truss bridge design front elevation
---

## Project Overview

This project involves designing a lightweight, symmetrical pedestrian truss bridge to span a narrow gorge. The engineering objective is to propose a planar, pin-jointed truss configuration, along with appropriate materials and member cross-sections that aim to minimize total structural weight while safely supporting pedestrian loads and the bridge's own self-weight.

### Key Design Specifications

| Parameter | Value |
| --- | --- |
| Bridge span | 12.0 m |
| Bridge width | 2.0 m, split symmetrically between two longitudinal trusses |
| Truss height | 2.0–3.0 m |
| Vertical load | 30 kN uniformly distributed pedestrian load, plus self-weight |
| Minimum factor of safety | 2.0 |
| Maximum allowable deflection | 25 mm |
| Supports | Pin and roller supports; rigid, symmetrical, straight-member construction |

### Design Selection

I will use a six-panel Pratt truss because it is simple and efficiently carries gravity loads. The cross-beams contribute self-weight and prevent out-of-plane buckling, and are assumed to distribute the pedestrian load equally between the two side trusses.

## Side View

![Side view and elevation of the Pratt truss bridge]({{ "/assets/images/Side_View.jpeg" | relative_url }})

Shows the 12.0 m span (six 2.0 m panels, 2.0 m height) on a pin support at A and a roller at G. Interior diagonals slope toward midspan (D) to remain in tension under pedestrian loading.

## Lower Section

![Lower section of the Pratt truss bridge]({{ "/assets/images/Lower_View.jpeg" | relative_url }})

Isolates the bottom members (A–G, A'–G') in tension and seven floor beams (AA'–GG') that support the pedestrian load.

## Upper Section

![Upper section of the Pratt truss bridge]({{ "/assets/images/Upper_View.jpeg" | relative_url }})

Isolates the top members (H–L, H'–L') in compression and five lateral struts (HH'–LL') that brace the top members against out-of-plane buckling.

### Material and Cross-Section

I will use 6061-T6 aluminum for its high strength-to-weight ratio and ease of access. All 54 members have a 60 × 60 × 3 mm hollow cross section.

| Property | Value |
| --- | --- |
| Young's modulus, $E$ | 68.9 GPa |
| Yield strength, $\sigma_y$ | 276 MPa |
| Density, $\rho$ | 2,700 kg/m³ |
| Outer/inner width, $b_o/b_i$ | 60 mm / 54 mm |
| Cross-sectional area, $A$ | $684\text{ mm}^2 = 6.84 \times 10^{-4}\text{ m}^2$ |
| Moment of inertia, $I$ | $3.714 \times 10^5\text{ mm}^4 = 3.714 \times 10^{-7}\text{ m}^4$ |
| Mass per meter | 1.847 kg/m |

For a 12.0 m span with six 2.0 m panels and a 2.0 m truss height, each diagonal is 2.828 m long with a 45° angle.

## 1. Geometry and Section Properties

- Span, $L$: 12.0 m
- Truss height, $h$: 2.0 m
- Panel length: 2.0 m
- Diagonal length: $\sqrt{2.0^2 + 2.0^2} = 2.828\text{ m}$
- Diagonal component factor: $\cos 45° = \sin 45° = 0.7071$

## 2. Self-Weight and Load Distribution

### Material Self-Weight

From the $60 \times 60 \times 3.0\text{ mm}$ hollow square section ($A = 6.84 \times 10^{-4}\text{ m}^2$) and the density of 6061-T6 aluminum ($\rho = 2,700\text{ kg/m}^3$), the mass per unit length is:

$$m' = \rho A = (2,700\text{ kg/m}^3)(6.84 \times 10^{-4}\text{ m}^2) = 1.847\text{ kg/m}$$

* **Longitudinal Truss Self-Weight (1 truss):**
  * Total member length: $12.0\text{ m (bottom)} + 8.0\text{ m (top)} + 10.0\text{ m (verticals)} + 6(2.828\text{ m}) \text{ (diagonals)} = 46.971\text{ m}$
  * Mass: $46.971\text{ m} \times 1.847\text{ kg/m} = 86.75\text{ kg}$
  * Weight: $W_{\text{truss}} = 86.75\text{ kg} \times 9.81\text{ m/s}^2 = \mathbf{0.851\text{ kN}}$

* **Cross-Beam Self-Weight (per truss):**
  * Total length of all 12 cross-beams: $12 \times 2.0\text{ m} = 24.0\text{ m}$ ($12.0\text{ m}$ supported by each truss)
  * Mass per truss: $12.0\text{ m} \times 1.847\text{ kg/m} = 22.16\text{ kg}$
  * Weight per truss: $W_{\text{beams}} = 22.16\text{ kg} \times 9.81\text{ m/s}^2 = \mathbf{0.217\text{ kN}}$

### Pedestrian Load Distribution

The $30\text{ kN}$ uniformly distributed pedestrian load is carried by the deck and transferred to the seven lower floor beams ($AA'$–$GG'$). Because the load is symmetric across the $2.0\text{ m}$ bridge width, each floor beam delivers half of its load to the left truss and half to the right truss at the joints:

* **Total distributed live load along the $12.0\text{ m}$ span:**
  $$w_{\text{live}} = \frac{30\text{ kN}}{12\text{ m}} = 2.5\text{ kN/m}$$

* **Distributed live load per longitudinal truss:**
  $$w_{\text{live,truss}} = \frac{2.5\text{ kN/m}}{2} = 1.25\text{ kN/m}$$

Using the $2.0\text{ m}$ panel lengths to calculate the live load at each joint:

* **Equivalent interior nodal live load ($B, C, D, E, F$):**
  $$P_{\text{interior, live}} = 1.25\text{ kN/m} \times 2.0\text{ m} = 2.5\text{ kN}$$

* **Equivalent end nodal live load ($A, G$):**
  $$P_{\text{end, live}} = 1.25\text{ kN/m} \times 1.0\text{ m} = 1.25\text{ kN}$$

### Total Design Loads

Adding the truss and cross-beam self-weight gives the final design loads carried by each truss:

$$P_{\text{total}} = P_{\text{live}} + W_{\text{truss}} + W_{\text{beams}}$$

| Load component | Per truss |
| --- | ---: |
| Pedestrian live load | 15.000 kN |
| Truss self-weight | 0.851 kN |
| Cross-beam self-weight | 0.217 kN |
| **Total load** | **16.068 kN** |

With self-weight included, the final interior nodal loads are $\mathbf{16.068 / 6 = 2.678\text{ kN}}$, the end nodal loads are $\mathbf{1.339\text{ kN}}$, and each support reaction is $\mathbf{8.034\text{ kN}}$ upward.

## 3. Member Forces (Method of Joints)

Sign convention: positive means tension and negative means compression.

* **Joint A $(0,0)$:**
  * $\sum F_y = 0$: $8.034 - 1.339 + 0.7071 F_{AH} = 0 \implies F_{AH} = \mathbf{-9.468\text{ kN}}$
  * $\sum F_x = 0$: $F_{AB} + (-9.468)(0.7071) = 0 \implies F_{AB} = \mathbf{+6.695\text{ kN}}$

* **Joint B $(2,0)$:**
  * $\sum F_x = 0$: $F_{BC} - 6.695 = 0 \implies F_{BC} = \mathbf{+6.695\text{ kN}}$
  * $\sum F_y = 0$: $F_{BH} - 2.678 = 0 \implies F_{BH} = \mathbf{+2.678\text{ kN}}$

* **Joint H $(2,2)$:**
  * $\sum F_y = 0$: $-(-9.468)(0.7071) - 2.678 - 0.7071 F_{HC} = 0 \implies F_{HC} = \mathbf{+5.681\text{ kN}}$
  * $\sum F_x = 0$: $-(-9.468)(0.7071) + F_{HI} + (5.681)(0.7071) = 0 \implies F_{HI} = \mathbf{-10.712\text{ kN}}$

* **Joint C $(4,0)$:**
  * $\sum F_y = 0$: $F_{CI} + (5.681)(0.7071) - 2.678 = 0 \implies F_{CI} = \mathbf{-1.339\text{ kN}}$
  * $\sum F_x = 0$: $F_{CD} - 6.695 - (5.681)(0.7071) = 0 \implies F_{CD} = \mathbf{+10.712\text{ kN}}$

* **Joint I $(4,2)$:**
  * $\sum F_y = 0$: $-(-1.339) - 0.7071 F_{ID} = 0 \implies F_{ID} = \mathbf{+1.894\text{ kN}}$
  * $\sum F_x = 0$: $F_{IJ} - (-10.712) + (1.894)(0.7071) = 0 \implies F_{IJ} = \mathbf{-12.051\text{ kN}}$

* **Joint J $(6,2)$:**
  * $\sum F_y = 0$: $-F_{DJ} = 0 \implies F_{DJ} = \mathbf{0\text{ kN}}$
  * $\sum F_x = 0$: $F_{JK} - (-12.051) = 0 \implies F_{JK} = \mathbf{-12.051\text{ kN}}$

The right half is a reflection of the left half due to symmetry.

## 4. Stress and Yielding Verification

Maximum tension occurs in members $CD$ and $DE$: $F = 10.712\text{ kN}$.

### Maximum Tension (CD, DE)

$$\sigma_T = \frac{10,712\text{ N}}{6.84 \times 10^{-4}\text{ m}^2} = 15.66\text{ MPa}$$

$$\text{FS}_{\text{yield}} = \frac{276\text{ MPa}}{15.66\text{ MPa}} = \mathbf{17.6} \ge 2.0 $$

### Maximum Compression (IJ, JK)

$$\sigma_C = \frac{12,051\text{ N}}{6.84 \times 10^{-4}\text{ m}^2} = 17.62\text{ MPa}$$

$$\text{FS}_{\text{yield}} = \frac{276\text{ MPa}}{17.62\text{ MPa}} = \mathbf{15.7} \ge 2.0 $$

## 5. Euler Buckling Verification

For pinned-end columns, $K = 1.0$.

### Top Horizontal Member (IJ, JK), $L = 2.0\text{ m}$

$$P_{\text{cr}} = \frac{\pi^2 EI}{L^2} = 63.14\text{ kN}$$

$$\text{FS}_{\text{buckling}} = \frac{63.14}{12.051} = \mathbf{5.24} \ge 2.0 $$

### End Posts (AH, LG), $L = 2.8284\text{ m}$

$$P_{\text{cr}} = \frac{\pi^2 EI}{L^2} = 31.57\text{ kN}$$

$$\text{FS}_{\text{buckling}} = \frac{31.57}{9.468} = \mathbf{3.33} \ge 2.0 $$

## 6. Midspan Deflection Verification

Using the virtual-work (unit-load) method with a $1\text{ kN}$ downward virtual load applied at midspan joint $D$ ($R_A = R_G = 0.5\text{ kN}$ upward):

$$\Delta_D = \sum_{i=1}^{n} \frac{N_i n_i L_i}{A_i E_i}$$

Because every member has the same cross-section ($A = 6.84 \times 10^{-4}\text{ m}^2$) and material ($E = 68.9\text{ GPa}$), this simplifies to:

$$\Delta_D = \frac{\sum N_i n_i L_i}{EA}$$

where:
- $N_i$ = actual axial force in member $i$ under combined live load and self-weight ($\text{kN}$)
- $n_i$ = virtual axial force in member $i$ from a $1\text{ kN}$ load at midspan $D$
- $L_i$ = member length ($\text{m}$)
- $A_i$ = cross-sectional area ($\text{m}^2$)
- $E_i$ = Young's modulus ($\text{Pa}$)

Axial stiffness:

$$EA = (68.9 \times 10^9)(6.84 \times 10^{-4}) = 47,128\text{ kN}$$

| Member Group | Members | $L_i$ ($\text{m}$) | $N_i$ ($\text{kN}$) | $n_i$ | $N_i n_i L_i$ (each, $\text{kN}\cdot\text{m}$) | Subtotal ($\text{kN}\cdot\text{m}$) |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Lower horizontal member (outer) | $AB, FG$ | $2.000$ | $+6.695$ | $+0.500$ | $+6.695$ | $+13.390$ |
| Lower horizontal member (mid-outer) | $BC, EF$ | $2.000$ | $+6.695$ | $+0.500$ | $+6.695$ | $+13.390$ |
| Lower horizontal member (inner) | $CD, DE$ | $2.000$ | $+10.712$ | $+1.000$ | $+21.424$ | $+42.848$ |
| Top horizontal member (outer) | $HI, KL$ | $2.000$ | $-10.712$ | $-1.000$ | $+21.424$ | $+42.848$ |
| Top horizontal member (inner) | $IJ, JK$ | $2.000$ | $-12.051$ | $-1.500$ | $+36.153$ | $+72.306$ |
| Vertical (outer) | $BH, FL$ | $2.000$ | $+2.678$ | $0.000$ | $0.000$ | $0.000$ |
| Vertical (inner) | $CI, EK$ | $2.000$ | $-1.339$ | $-0.500$ | $+1.339$ | $+2.678$ |
| Vertical (center) | $DJ$ | $2.000$ | $0.000$ | $0.000$ | $0.000$ | $0.000$ |
| Diagonal (end) | $AH, LG$ | $2.828$ | $-9.468$ | $-0.7071$ | $+18.936$ | $+37.872$ |
| Diagonal (mid) | $HC, LE$ | $2.828$ | $+5.681$ | $+0.7071$ | $+11.362$ | $+22.724$ |
| Diagonal (inner) | $ID, KD$ | $2.828$ | $+1.894$ | $+0.7071$ | $+3.788$ | $+7.576$ |
| **Total** | **21 members** | | | | | **255.63 kN·m** |

$$\sum N_i n_i L_i = 255.63\text{ kN}\cdot\text{m}$$

$$\Delta_D = \frac{255.63}{47,128} = 0.005424\text{ m} = \mathbf{5.42\text{ mm}} \ll 25\text{ mm}$$

## 7. Total Structural Frame Mass

| Component | Calculation | Mass |
| --- | --- | ---: |
| Two longitudinal trusses | $2 \times 86.75\text{ kg}$ | 173.50 kg |
| Twelve cross-beams | $24.0\text{ m} \times 1.847\text{ kg/m}$ | 44.33 kg |
| **Total frame** |  | **217.83 kg** |

## Future Optimizations

Using a single uniform 60 × 60 × 3.0 mm cross-section simplifies fabrication and keeps the calculations straightforward, but it leaves lightly loaded tension and vertical members oversized. Because the same section is used throughout, yield safety factors reach 15.7 to 17.6 and midspan deflection is 5.42 mm against a 25 mm limit, meaning frame mass could be reduced further by tailoring cross-sections to individual member loads. Minimizing weight at all costs would mean sizing every single member to its exact minimum threshold, which would be impractical to source and build. A much more practical middle ground is to have a few different cross-section sizes, such as three different sizes for low-, medium-, and high-stress members.

## Real-World Considerations

If this bridge were built in real life, several additional factors would need to be addressed, including applicable building codes; the added weight of decking, railings, fasteners, and any additional hardware; and thermal expansion and contraction.

The cross beams would also require separate bending, shear, and deflection verification. The upper beams would require verification against out-of-plane instability.

Additionally, the idealized Euler buckling calculations assume perfectly straight members with ideal pinned connections. Actual aluminum members may experience local buckling, geometric imperfections, and non-ideal connections, among other real-world considerations.