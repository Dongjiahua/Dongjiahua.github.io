# Jiahua Dong — Academic Homepage

Personal academic website: https://dongjiahua.github.io/

A responsive, accessible static site built with HTML and CSS. No build tools are required. Additional publications sit in a native collapsible block, so the page needs no JavaScript. `.nojekyll` disables the previous Jekyll theme.

## Editing

- `index.html`: biography, publications (with a collapsible block of additional publications), experience, education, and contact information.
- `styles.css`: responsive layout, typography, photo framing, and colors.
- `assets/`: research figures and institutional marks. Paper figures come from the corresponding authors' project/code repositories.

Preview locally using `python -m http.server 8765 --bind 127.0.0.1` from this directory.

## Publication websites

Existing project sites are deployed independently from their own repositories:

- `/CVESC/` → `Dongjiahua/CVESC`
- `/VICA-NeRF/` → `Dongjiahua/VICA-NeRF`

The homepage links to these project paths. Do not add folders with those names to this repository or change their deployment settings when updating the homepage. To add another project website, enable GitHub Pages on its project repository and link its published URL here.

## Content

Biography, education, and experience are based on the author's CV. Publication titles, authors, venues, and links are checked against public paper records. The homepage includes publicly available research. SCas4D uses TMLR 2025 as stated in its accepted paper; SimC3D uses its published arXiv title.

## Icons and organization marks

The contact icons are from [Font Awesome Free 6.7.2](https://github.com/FortAwesome/Font-Awesome/tree/6.7.2/svgs), by Fonticons, Inc. The inline SVGs inherit link color and are decorative. See [license](assets/fontawesome/LICENSE.txt) and [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

Institutional marks identify research and education affiliations. Sources include [Toyota Research Institute](https://commons.wikimedia.org/wiki/File:Toyota_Research_Institute_Logo_Square.png), [Google](https://www.gstatic.com/images/branding/productlogos/googleg/v6/24px.svg), [NCSA](https://commons.wikimedia.org/wiki/File:Logo_of_the_National_Center_for_Supercomputing_Applications.svg), [Shanghai AI Laboratory](https://www.shlab.org.cn/static/asset/img/share-logo.png), [SenseTime](https://oss.sensetime.com/strapi/uploads/logo_835f19fe4e.png), [Illinois](https://commons.wikimedia.org/wiki/File:Illinois_Fighting_Illini_logo.svg), and [Zhejiang University](https://en.wikipedia.org/wiki/File:Zhejiang_University_Logo.svg).
