# 4x4 Drivetrain, Axle Gear & OEM Transmission Specs Dataset

Verified OEM drivetrain reference tables covering **17 4x4 platforms**, **23 transmissions**, **19 axle assemblies**, **29 engines**, and **9 transfer cases** with normalized gear ratios and RPM torque bands.

> **Interactive Simulator:** Open **[GearBand 4x4](https://gear.cleartoolhub.com)** to compare 4.10 vs 4.56 vs 4.88 overdrive RPM bands on 33-38 inch tires with 3% loaded tire squat.

## Files

| File | Records | Description |
| --- | ---: | --- |
| `data/vehicles.{json,csv}` | 17 | Stock ratios, factory tire diameters, and supported configurations |
| `data/transmissions.{json,csv}` | 23 | Individual forward and reverse OEM gear ratios |
| `data/axles.{json,csv}` | 19 | Front/rear axle models, carrier breaks, and aftermarket ratio catalogs |
| `data/engines.{json,csv}` | 29 | Displacement, peak torque RPM, overdrive sweet-spot bands, and redline |
| `data/transfer-cases.{json,csv}` | 9 | High/low range ratios and shift mechanisms |

## Sample Preview (Vehicles)

| Vehicle | Years | Stock Ratio | Stock Tire (in) |
| --- | --- | --- | --- |
| Jeep Wrangler JL | 2018-2026 | 4.1 | 32.8 |
| Jeep Wrangler JK | 2007-2018 | 3.73 | 32.1 |
| Jeep Gladiator JT | 2020-2026 | 4.1 | 32.8 |
| Ford Bronco 6G | 2021-2026 | 4.46 | 32.8 |
| Ford F-150 (10R80) | 2018-2026 | 3.55 | 32.1 |
| Ford Ranger Next-Gen (US/AU) | 2022-2026 | 3.73 | 31.6 |
| Toyota Tacoma 3G | 2016-2023 | 3.909 | 30.6 |
| Toyota Tacoma 4G | 2024-2026 | 3.583 | 32.6 |

## Validation

```bash
npm test
```

## Links & License

- **Live Simulator:** [https://gear.cleartoolhub.com](https://gear.cleartoolhub.com)
- **Studio Hub:** [https://cleartoolhub.com](https://cleartoolhub.com)
- **License:** `CC-BY-4.0` (data) / `MIT` (validation script)
