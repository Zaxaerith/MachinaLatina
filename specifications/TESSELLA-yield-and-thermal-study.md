# TESSELLA & MEMORIA — Wafer Yield, 3D Thermal Constraints and Whole-Job Accounting

> Phase LXXIII · DRAFT / NOT CANON · 2026-12-22. Parametric silicon economics and energy-latency modeling. All defect densities, areas, and job times are illustrative analytical models, not fabrication disclosures or hardware benchmarks.

## 1. Wafer Yield Economics: Why `TESSELLA` Disaggregation Happens

Assume a 300 mm wafer with a 3 mm edge exclusion (usable radius $R = 147\text{ mm}$). Gross dies per wafer (DPW) are approximated by:

$$\mathrm{DPW}(A) = \left\lfloor \frac{\pi R^2}{A} - \frac{\pi (2R)}{\sqrt{2A}} \right\rfloor$$

Die yield is evaluated using both Poisson ($Y_P = e^{-D_0 A_{\text{cm}^2}}$) and Murphy ($Y_M = \left(\frac{1 - e^{-D_0 A_{\text{cm}^2}}}{D_0 A_{\text{cm}^2}}\right)^2$) models across defect densities $D_0 \in \{0.05, 0.10, 0.20, 0.30\}\text{ /cm}^2$.

Compare three designs delivering equal logical compute silicon ($600\text{ mm}^2$ functional logic), where chiplet designs pay explicit die-to-die (`TESSELLA I1`) PHY area overhead:
- **Monolithic (`1 × 600 mm²`):** 0% D2D PHY overhead; DPW = 86.
- **4-Chiplet (`4 × 160 mm²` = 640 mm² total):** +6.67% D2D PHY overhead; DPW = 372.
- **8-Chiplet (`8 × 85 mm²` = 680 mm² total):** +13.33% D2D PHY overhead; DPW = 727.

| Defect Density $D_0$ | Monolithic Murphy Yield | Monolithic Good Systems / Wafer | 4-Chiplet Murphy Yield | 4-Chiplet Good Systems / Wafer | 8-Chiplet Murphy Yield | 8-Chiplet Good Systems / Wafer |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 0.05 /cm² | 74.6% | 64.2 | 92.4% | 85.9 | 95.9% | 87.1 |
| 0.10 /cm² | 56.5% | 48.6 | 85.4% | 79.4 | 91.9% | 83.5 |
| 0.20 /cm² | 33.9% | 29.2 | 73.2% | 68.1 | 84.6% | 76.9 |
| 0.30 /cm² | 21.5% | 18.5 | 63.1% | 58.7 | 77.9% | 70.8 |

*Critical counter-balance:* Good silicon systems per wafer is **not** final shipped cost. A 4-chiplet or 8-chiplet `TESSELLA` system must additionally pay for Known-Good-Die (KGD) wafer probing, `INTERPOSITVS` interposer silicon area and yield, micro-bump / hybrid bonding yield, package substrate complexity, and D2D latency/energy. Over-splitting into tiny chiplets eventually loses to bonding defects and PHY area inflation.

## 2. 2.5D vs. 3D Stacking (`COLVMNAE`) and Thermal Power Density

1. **2.5D Side-by-Side (`INTERPOSITVS`):** Places high-heat compute dies (`Nova Magna`, `ELAPHROS E64`, `PRISMA MATRICES`) adjacent to `MEMORIA STRATIFICATA` (HBM-class DRAM stacks). Each high-power die retains direct contact with the heat spreader.
2. **3D Vertical Stacking (`COLVMNAE`):** Stacking SRAM cache or low-power memory directly atop logic via dense vertical TSVs minimizes wire length and read energy, but stacking high-power compute directly beneath temperature-sensitive DRAM creates severe thermal resistance bottlenecks (DRAM refresh rate rises sharply with temperature, reducing effective bandwidth and reliability).
3. **Co-Packaged Optics Thermal Sensitivity:** Ring-resonator optical modulators in `LVMEN` drift with temperature; placing a `LVMEN` optical engine next to a hot `PRISMA` accelerator requires thermal isolation trenches or active heater tuning, adding continuous static power.

## 3. Whole-Job Accounting (Extending Phase XLI `LVMEN-system-study.md`)

Comparing an illustrative matrix workload across three candidate hardware profiles reinforces why raw core speed is misleading:

| Execution Path | Setup & Move | E/O & O/E Conversion | Compute Core | Independent Verification | Total Synthetic Job Time | Numerical Contract |
| --- | ---: | ---: | ---: | ---: | ---: | --- |
| Electronic `MATRICES R1` (local `TESSELLA` package) | 1.2 ms | 0.0 ms | 8.8 ms | 0.0 ms (ordered digital) | **10.0 ms** | Exact ordered `M16`/`F32` |
| `LVMEN Photonic R1` (full digital reference audit) | 3.0 ms | 2.0 ms | 0.2 ms | 8.0 ms | **13.2 ms** | Bounded approximate + full audit |
| Later Qualified Optical Profile (sampled audit, NOT R1) | 3.0 ms | 2.0 ms | 0.2 ms | 1.0 ms | **6.2 ms** | Separate statistical contract required |

All times remain synthetic analytical illustrations consistent with Phase XLI. Exact `MATRICES R1` or `Sextaria F48/F64` scientific jobs must never be silently routed to approximate photonic hardware.
