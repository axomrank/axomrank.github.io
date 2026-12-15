# Working on the AxomRank home page

- This repository serves https://axomrank.com/ (the GitHub user site). It holds only the public home page and the redirect page.
- **Never add the AxomRank app's code here.** The app is private (`axomrank/axomrank-app`) and deploys to Cloudflare Pages.
- Keep `index.html` as plain HTML with one inline style block built from the design system tokens. No frameworks, build step or tracking scripts.
- Every number on the page must match its source repository (app course counts, the 2,398 questions in assam-exam-pyq, and so on). Do not invent features, results or testimonials.
- `404.html` handles old URLs. When a public repository is renamed, add the old name to the `moved` map.
- Commit as the `axomrank` account.

## Home page design

- index.html follows the AxomRank design system (axomrank-brand-assets/design-system): maroon #80151A, ivory #F7F2EC, Noto Sans / Noto Sans Bengali, the Rang Ghar wordmark and the gold winged insignia.
- It is a storefront: the app is the central product; mock tests, PYQs, ebooks, books, the blog and publicity sit around it. Each product shows its real status in words (Available now / Being drawn / Being written / Sample chapter ready / In closed testing). Change a chip only when the product's state changes.
- Mobile first: 90% of visitors are on phones. Base CSS is the phone layout; min-width 640px and 960px add tablet and desktop.
- Illustrations in assets/img come from axomrank-brand-assets/illustrations/collection-v1 and are AI-generated; keep the label on the page.
