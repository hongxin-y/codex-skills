# Personal Color Preferences

These are fixed personal color references supplied by the user. When a task needs a new palette and no stronger product-owned color system applies, start with all three exact schemes below. Preserve the exact hex values shown here. Do not replace them with approximate colors, automatic hue shifts or a generic default.

The schemes are visual preference tokens. Functional text, focus, status and contrast companions may be added when required. Keep the original preference tokens unchanged and document any companion or exception.

## Scheme A — Grey Moonlight Studio

Source image `Image_1795884011871_797.jpg`.

| Fixed token | Exact value |
| --- | --- |
| `moonlight-grey-01` | `#e2e2e9` |
| `moonlight-blue-01` | `#bad3ef` |
| `moonlight-grey-02` | `#c5c3cc` |
| `moonlight-lavender-01` | `#aeb1c9` |

Use the four colors exactly as a quiet grey, powder-blue and lavender-grey family. It fits calm, airy, editorial, reflective, wellness, reading and low-noise products.

## Scheme B — Pastel Vainny

Source image `Image_1795884010512_651.jpg`.

| Fixed token | Exact value |
| --- | --- |
| `vainny-pink-01` | `#F5AFBB` |
| `vainny-pink-02` | `#F3D7DA` |
| `vainny-cream-01` | `#F9EDEB` |
| `vainny-blue-01` | `#88B9E6` |
| `vainny-blue-02` | `#D0E1F1` |
| `vainny-mint-01` | `#E1EBEB` |

Use the six colors exactly as a pastel pink, cream, blue and mint family. It fits friendly, expressive, creative, community, lifestyle, education and discovery products. Choose one primary accent for a given task surface and keep the other fixed colors subordinate or categorical.

## Scheme C — White and Soft Blue

Source image `Image_1795884013592_910.jpg`.

| Fixed token | Exact value |
| --- | --- |
| `soft-blue-white-01` | `#fefeff` |
| `soft-blue-warm-01` | `#f1e5dc` |
| `soft-blue-01` | `#d1eaf8` |
| `soft-blue-02` | `#bbe2f7` |

Use the four colors exactly as a near-white, warm-neutral and soft-blue family. It fits bright, clean, gentle, content-led and mobile-friendly products.

## Selection and exception rules

1. Add Scheme A, B and C to the candidate comparison before proposing another palette.
2. Keep the selected scheme's fixed hex values exactly. Assign them to surfaces, accents, selection, grouping or decoration according to the Visual Grammar Contract.
3. Add separate functional companions when the fixed colors do not provide sufficient text, focus, status or non-text contrast. Do not overwrite the fixed values to force them into a semantic role.
4. Use a different palette only when an existing user-owned brand system, a mandatory platform system, a real status conflict, an unresolvable contrast or focus problem, or a task-specific comprehension risk makes all three materially unsuitable.
5. Record the exception, the failed check, the affected roles and the smallest compatible change. “Personal taste” or “designer preference” is not a sufficient reason to discard all three.

## Exactness and validation

- The values in this file are source tokens and must be copied exactly, including digits and channel values.
- Do not sample a screenshot again and substitute a nearby value.
- Do not generate a gradient or shade that replaces a fixed token. A derived shade may exist only as a separately named functional companion.
- Check ordinary text, large text, borders, controls, selected/pressed/disabled states and focus indicators against their actual surfaces.
- Keep success, warning, danger and info mappings independent from decorative pink, blue, beige, mint, grey and lavender.
- Preserve the same fixed tokens and semantic meanings across pages. Record any dark-theme remapping as a separate, deliberate mapping.

## Machine-readable fixed tokens

```css
:root {
  --personal-scheme-a-moonlight-grey-01: #e2e2e9;
  --personal-scheme-a-moonlight-blue-01: #bad3ef;
  --personal-scheme-a-moonlight-grey-02: #c5c3cc;
  --personal-scheme-a-moonlight-lavender-01: #aeb1c9;

  --personal-scheme-b-vainny-pink-01: #F5AFBB;
  --personal-scheme-b-vainny-pink-02: #F3D7DA;
  --personal-scheme-b-vainny-cream-01: #F9EDEB;
  --personal-scheme-b-vainny-blue-01: #88B9E6;
  --personal-scheme-b-vainny-blue-02: #D0E1F1;
  --personal-scheme-b-vainny-mint-01: #E1EBEB;

  --personal-scheme-c-soft-blue-white-01: #fefeff;
  --personal-scheme-c-soft-blue-warm-01: #f1e5dc;
  --personal-scheme-c-soft-blue-01: #d1eaf8;
  --personal-scheme-c-soft-blue-02: #bbe2f7;
}
```

