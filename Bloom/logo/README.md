# Bloom + Happy Baby Doc — logo files

An evolution of the existing mark, not a replacement. The drawn line flower, the two
intertwining stems, the leaf and the green all carry over. Magenta moves to clay, the
stroke weights are unified, and the black bracket is gone.

All files are vector SVG with the wordmarks converted to outlines, so **no font is
required**. Each carries only a `viewBox` (no `width`/`height`) so it scales from CSS,
plus a `<title>` and `aria-label` for screen readers.

## Bloom
| File | Use |
|---|---|
| `bloom-logo-horizontal.svg` | **Default.** Site header, letterhead, signage. |
| `bloom-logo-horizontal-cream.svg` | On Evergreen `#1F3A2E`. |
| `bloom-logo-horizontal-mono.svg` | One-colour print, stamps, engraving. |
| `bloom-logo-stacked.svg` | Cards, social profiles, vertical spaces. |
| `bloom-mark.svg` / `-cream` / `-mono` | Mark alone, **32px and above**. |
| `bloom-icon-small.svg` | Bloom head only. Below 32px. |
| `bloom-favicon.svg` | App icon, 32px and above. |
| `bloom-favicon-16.svg` | **Browser favicon.** Use this in the tab. |

## Happy Baby Doc
| File | Use |
|---|---|
| `happybaby-logo-horizontal.svg` / `-cream` | Lockups. |
| `happybaby-mark.svg` / `-cream` | Mark alone. |
| `happybaby-favicon.svg` / `-16` | Icons. |

## Minimum sizes
- Horizontal lockup — **170px wide**
- Stacked lockup — **120px wide**
- Full mark — **32px tall**
- Bloom head — **16px**

Line art gives out before solid art does. Below 32px switch to the bloom head
(`bloom-icon-small.svg` / `bloom-favicon-16.svg`) rather than shrinking the full mark.

Clear space: one bloom-width on all four sides.

## Colours
Clay `#B25E33` · Moss `#3D6B52` · Evergreen `#1F3A2E` · Cream `#FBF9F5`
Blush `#EBD3C7` · Sage `#8AA893` · Rose `#B25B49` · Petal `#F6E3DA` · Ink `#1B2A22`

**The magenta `#DF1F90` is retired.** Not on Happy Baby Doc, not as a variant.

## Next.js
```tsx
// app/layout.tsx
export const metadata = { icons: { icon: '/brand/bloom-favicon-16.svg' } }

// components/Logo.tsx
import Image from 'next/image'
import logo from '@/public/brand/bloom-logo-horizontal.svg'
export default function Logo() {
  return <Image src={logo} priority
    alt="Bloom Chiropractic — Dr. Linda Matz" className="h-12 w-auto" />
}
```
