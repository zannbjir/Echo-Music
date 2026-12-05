# Mans Features — Licensing and Clean-Room Notes

**Status:** Planning only. Phase 0 documentation. This document is not legal advice.

This document records the licensing constraints for Mans Island and Mans Poster. It exists so implementation does not copy unlicensed code, assets, or branding.

---

## 1. Clean-room requirement

The public reference Gist used during research is **unlicensed**. An unlicensed work does not grant permission to copy, modify, or redistribute its code or assets.

Therefore:

- Do not copy source code from the Gist.
- Do not copy its assets, layouts, drawables, fonts, or screenshots.
- Do not copy its exact visual composition pixel-for-pixel.
- Do not translate its code line-by-line into Kotlin or Compose.
- Use it only as high-level product inspiration after independent review.

Mans Island and Mans Poster must be implemented from the verified local Echo Music codebase and the approved architecture in this repository.

---

## 2. What may be reused

Only code and assets already present in this repository may be reused, subject to the repository's own licensing:

- Existing Wrapped data models and view models.
- Existing Wrapped themes.
- Existing share/export helpers.
- Existing Coil, Palette, Media3, Compose, Room, Hilt, and other Gradle dependencies.
- Existing fonts already bundled in the app.
- Existing Echo Music branding assets.

No third-party code may be pasted into the project without a compatible license and attribution review.

---

## 3. Forbidden branding and assets

Mans Island and Mans Poster must not include:

- Auvalys branding.
- ZNX branding.
- Apple emoji sprites or Apple-owned emoji artwork.
- Third-party poster templates copied from an unlicensed source.
- Any logo or trademark not owned by the project or properly licensed.

Use the system emoji font or plain text instead of bundled Apple emoji images.

Use Echo Music / Mans Music branding only.

---

## 4. Fonts

V1 uses only fonts already present in the repository:

- `bbh_bartle_regular.ttf`
- `google_sans_flex.ttf`
- `outfit.ttf`
- `plus_jakarta_sans.ttf`
- `sans_flex.ttf`

Rules:

- No runtime font download.
- No font fetched from a remote server.
- No new font file is added in Phase 0.
- Before adding any new font later, verify its license and include the required license text and attribution.
- Do not assume a font is freely redistributable just because it is available online.

If a future phase adds Poppins, Montserrat, or another font, that change requires a separate license review and an explicit dependency decision. It is not part of v1.

---

## 5. Emoji and international text

- Use the platform emoji font.
- Do not ship Apple emoji image assets.
- Do not render emoji by downloading sprites at runtime.
- Test Arabic, CJK, and mixed-direction text with the bundled fonts and platform fallback.
- Do not strip or alter text solely to avoid font issues.

---

## 6. Third-party libraries

No new Gradle dependency is planned for v1.

If a future phase proposes a new library:

- State the technical reason.
- Check the license.
- Check whether the existing stack already solves the problem.
- Record the decision before adding it.
- Preserve the repository's existing license and notice files.

---

## 7. Generated output

Posters are generated locally on the device.

- No user artwork or statistics are uploaded by the poster feature.
- No cloud rendering service is used.
- Exported files are written to the user's chosen storage or shared through Android's share sheet.
- Do not add analytics or tracking to the export path without a separate privacy review.

---

## 8. Reference links and attribution

If documentation links to an external reference, link to it rather than copying its contents.

Do not add an attribution that implies endorsement by an external author or project.

The clean-room note should remain in the repository so future contributors understand why the Gist cannot be copied.

---

## 9. Review checklist

- [ ] No code copied from the unlicensed Gist.
- [ ] No assets copied from the unlicensed Gist.
- [ ] No Auvalys or ZNX branding.
- [ ] No Apple emoji sprites.
- [ ] No runtime font download.
- [ ] No new font without a license review.
- [ ] No new dependency without a recorded technical and license review.
- [ ] Echo Music branding only.
- [ ] Existing license and notice files preserved.
