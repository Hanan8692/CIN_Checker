# CIN and LLPIN decoder

A single-page tool: paste Indian CINs and LLPINs, one per line, and see what each one means.

For each entry it shows whether the format is valid (and what is wrong if not), company or LLP,
and for companies: listing status, state, year of incorporation, company type, industry code
and registration number.

## Run
Open `index.html` in a browser. No build step.

## Publish with GitHub Pages
Settings → Pages → Deploy from a branch → `main`, `/ (root)`.

## Limits
- Checks format only; it does not confirm that an entity exists. Verify on the MCA portal.
- An LLPIN does not encode state, year or listing status.
