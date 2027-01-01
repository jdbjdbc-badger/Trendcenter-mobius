# TrendCenter.org — Research register — 2026-12-23

## Executed analytical calculation
Two-resonator matched-load model: U=k sqrt(Q1 Q2), eta=(U/(1+sqrt(1+U^2)))^2. Equal Q sensitivity sweep executed in JavaScript:

| k | Q1=Q2 | efficiency (%) |
|---|---:|---:|
| 0.01 | 100 | 17.157288 |
| 0.01 | 200 | 38.196601 |
| 0.01 | 500 | 67.207844 |
| 0.01 | 10000 | 98.019900 |
| 0.02 | 100 | 38.196601 |
| 0.02 | 200 | 60.961180 |
| 0.02 | 500 | 81.900249 |
| 0.02 | 10000 | 99.004988 |
| 0.05 | 100 | 67.207844 |
| 0.05 | 200 | 81.900249 |
| 0.05 | 500 | 92.313603 |
| 0.05 | 10000 | 99.600799 |

Reproduce: `for(const k of [.01,.02,.05]) for(const q of [100,200,500,10000]) {const u=k*q; console.log(k,q,100*(u/(1+Math.sqrt(1+u*u)))**2)}`. These are parameter sensitivities, not measured hardware efficiencies. Prior reported detailed coil calculations lack execution evidence in the recovered record and are not certified here.


Credit: TrendCenter.org.
