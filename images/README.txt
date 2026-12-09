ATIH WEBSITE — IMAGE MANIFEST
=============================

148 image files, about 21 MB total. This file describes how images are
organised and named, and lists the ones no page references. It does not
enumerate every file: that list goes stale the moment an image is added or
renamed, which is exactly what happened to the previous version of this file.

FOLDERS
-------
images/brand/      8 files    Logos and site banner. logo-mark.png is the
                               transparent monogram used in the header on all
                               pages; logo.jpg + logo-132/264 are the full
                               brand sheet (wordmark, tagline) kept for print
                               and social. banner.jpg is the home intro image,
                               the OG share image and a hero slide.
images/services/  29 files    Service photography used by the home page freeze
                               sections, the services pages and the gallery.
images/projects/  27 files    Case-study imagery for Mkulima Alert, Tulia Tag,
                               Bunyala Agri-Climate, Decopolis, Clothbin and
                               Wardrobe, plus the four conference/award photos
                               that open the home page hero (kempinski-team,
                               repair-ai-award, team-office-group,
                               climate-action-fund). Those four have no size
                               variants: the hero sets them as background-image,
                               which cannot use srcset.
images/sdg/       17 files    Official UN SDG tiles (goals 1–17), square
                               240x240 WebP, each cropped to its colour block
                               and padded so the grid lines up. Used only by
                               the home page SDG section; the alt text carries
                               the goal name for screen readers.
images/team/      22 files    Team portraits and studio/group photos.
images/iot/       22 files    Sensor and field-deployment photos (gallery).
images/events/    22 files    Award, summit, presentation and tree-planting
                               photos (gallery).

Root level: images/kenyan-map-svg.png — the Kenya map in flag colours,
used only on index.html as the fixed page backdrop (see body.has-map-bg
in styles.css). Portrait, 388x480, no responsive variants needed.

NAMING CONVENTION (responsive variants)
---------------------------------------
Large images ship as a set that shares a base name:

    prototype-bench.jpg          base / largest (used as the last srcset entry)
    prototype-bench-480.jpg      480px wide
    prototype-bench-960.jpg      960px wide
    prototype-bench-1440.jpg     1440px wide

Pages reference the set with srcset + sizes, e.g.

    <img src="images/services/prototype-bench.jpg"
         srcset="images/services/prototype-bench-480.jpg 480w,
                 images/services/prototype-bench-960.jpg 960w,
                 images/services/prototype-bench-1440.jpg 1440w,
                 images/services/prototype-bench.jpg 1920w"
         sizes="(max-width: 560px) 100vw, (max-width: 1020px) 50vw, 33vw"
         loading="lazy" decoding="async" alt="...">

Not every image has the full set — smaller ones stop at 480/960, and the logo
sheet uses 132/264. When adding an image, generate the whole ladder so the browser
has a small file to pick on phones.

Carousel slides render at 3:2; crop to 1200x800 for best results. Missing files
are held as a ruled placeholder, and carousels collapse slides whose image
fails to load, so the site never shows a broken-image icon.

UNREFERENCED FILES
------------------
These exist on disk but no page references them. Use or delete:

    images/events/tree-planting.png          2.9 MB
    images/brand/banner.png                  1.9 MB
    images/services/digital-marketing.png    512 KB
    images/brand/website-preview.png         228 KB
    images/events/archive-early.jpg          128 KB
    images/services/marketing.jpg             68 KB
    images/events/austine-early.jpg           52 KB
    images/services/product-advisory.jpg      44 KB
    images/projects/agriculture-logo.jpg      32 KB
    images/brand/logo.jpg                     48 KB
    images/brand/logo-264.jpg                  9 KB
    images/brand/logo-132.jpg                  4 KB

The two PNGs and the marketing JPGs are oversized leftovers from an earlier
draft; deleting them removes roughly 5.7 MB from the repository. Note that
tree-planting.jpg and banner.jpg are used — only the .png copies are spare.

The logo sheet is the exception: it is deliberately kept even though no page
points at it. The header renders logo-mark.png, a monogram cropped from it.

REGENERATING THE UNREFERENCED LIST
----------------------------------
From the site root, after any image change:

    grep -ho 'src="[^"]*"\|srcset="[^"]*"' -r --include='*.html' . \
      | sed 's/^srcset="//;s/^src="//;s/"$//' | tr ',' '\n' | awk '{print $1}' \
      | grep -v '^http' | sed 's|.*/||' | sort -u > /tmp/used.txt
    find images -type f \( -name '*.jpg' -o -name '*.png' \) \
      | sed 's|.*/||' | sort -u | comm -23 - /tmp/used.txt
