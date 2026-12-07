# Contribution Guidelines

Thank you for helping improve **Awesome Cardiac CT**! Please follow the guidelines below.

## Scope

Accepted:

- Coronary CT angiography (CCTA) and coronary artery analysis (primary focus)
- Cardiac anatomy and cardiovascular imaging biomarkers in CT (chambers, myocardium, valves, aorta, EAT/PAT)
- Chest CT and non-contrast CT resources **only when they are useful for cardiac analysis**

Not accepted:

- Lung cancer, pulmonary nodules, COVID-19, and general lung disease
- Modalities other than CT (MRI, echocardiography, invasive angiography), unless the work is primarily CT-based

## How to add a resource

1. Search the list first to avoid duplicates.
2. Add the entry to the **correct section and table**. Papers are sorted **newest first**.
3. Use the **original paper title** and the **full dataset name with its abbreviation**.
4. Give separate links for the paper (DOI preferred), code, dataset, and weights.
5. Use the symbols from the legend in the README: ✅ ❌ ⚠️ —
6. Take all numbers (cases, metrics) from the **original source**, not from other lists. State which test set the metrics were reported on.
7. Mark **Weights** as ✅ only if the weights can actually be downloaded.
8. One pull request per resource is preferred. Use a clear title, e.g. `Add ImageCAS dataset`.

## Entry templates

**Dataset**

```markdown
| [Name (ABBR)](link) | 2024 | 1000 | Coronary mask | NIfTI | ✅ | [Paper](doi) | [Data](link) |
```

**Paper**

```markdown
| [Original Paper Title](doi) | MICCAI | 2024 | ImageCAS | [✅](code-link) | [✅](weights-link) | ❌ | Dice 0.85 (ImageCAS test) |
```

**Pretrained model**

```markdown
| [Model](link) | Coronary segmentation | CCTA volume | Coronary mask | 1000 | [✅](link) | [Paper](doi) |
```

## Broken links and corrections

If you find a broken link or wrong information, please open an issue or a pull request with the correct source.

## License

By contributing, you agree that your contributions are released under [CC0 1.0 Universal](LICENSE).
