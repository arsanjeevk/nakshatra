# Nakshatra Astronomy Club website

A static HTML, CSS, and JavaScript redesign of the publicly accessible Nakshatra Astronomy Club IITH site. Open `index.html` in a browser, or serve this directory with `python3 -m http.server 8000`.

## Pages

| Local page | Original source |
| --- | --- |
| `index.html` | https://sites.google.com/phy.iith.ac.in/nakshatraclubiith/home |
| `objects-of-interest.html` | https://sites.google.com/phy.iith.ac.in/nakshatraclubiith/objects-of-interests |
| `events.html` | https://sites.google.com/phy.iith.ac.in/nakshatraclubiith/events |
| `activities-around.html` | https://sites.google.com/phy.iith.ac.in/nakshatraclubiith/activities-around |
| `ado.html` | https://sites.google.com/phy.iith.ac.in/nakshatraclubiith/ado |
| `members-area.html` | https://sites.google.com/phy.iith.ac.in/nakshatraclubiith/members-area |
| `gallery.html` | https://sites.google.com/phy.iith.ac.in/nakshatraclubiith/gallery |

All seven original navigation sections are represented. The homepage preserves the club's Department of Physics connection, outreach purpose, talks, observation sessions, student activities, and 14-inch telescope. Objects of Interest covers all six topics on the source page. Events identifies the December 2023 workshop and 2022 sky calendar as historical. Activities Around contains the original Webb and Chandrayaan-3 features as archive items. ADO covers the observatory's history and source-described plans. Members Area includes the five groups and publicly listed team members. Gallery uses the accessible original images.

## Content and source notes

- The club's original artwork and photographs in `assets/` were downloaded from the publicly accessible original Google Sites pages. The news clipping and telescope product image were available in the original Gallery. The original Gallery also names a Moon image, but that image was not present in the accessible page assets; this site does not invent a replacement club photograph.
- The homepage invitation background is an original generated comet scene (`assets/comet-lunar-horizon.webp`).
- The join form, telescope visit form, contact document, Facebook, YouTube, and IIT Hyderabad location links point to the destinations on the original site. They open externally; this site does not pretend to collect submissions.
- The source lists an October 2026–June 2027 observing schedule as “Coming Soon.” No event dates have been invented.
- The ADO source says operations will resume in October 2026. Confirm its current status with the club before treating that as operational.
- The source lists people and observatory specifications that may have changed. Check the original site or contact the club before publishing updated claims.
- The original Home and Activities Around pages contain YouTube embeds. Their video IDs were recovered from the page source and linked directly in the redesign.

## Implementation

No build step or dependencies are required. `script.js` stores navigation, content, and official links centrally. `style.css` provides responsive layouts, focus states, and reduced-motion support. The homepage hero uses the user-supplied Milky Way image with separate desktop and mobile crops. The gallery dialog supports keyboard arrows and Escape.

The homepage hero uses the [Milky Way image supplied by the user](https://share.google/uJWDlqaTymD0oBefm), originally linked from Magnific.

### Typography and visual direction

The visual direction follows [SpaceX's website](https://www.spacex.com/): full-screen photographic panels, all-caps headings and navigation, black and white contrast, and outlined actions. The locally hosted D-DIN typeface is distributed under the SIL Open Font License; its license is in `assets/fonts/OFL-1.1.txt` and the font source is https://github.com/amcchord/datto-d-din. `main.css` applies the visual system across all seven pages while retaining Nakshatra's own identity, content, links, and imagery.

The ADO page hero uses a [NASA photograph of the Milky Way above Earth's horizon](https://www.nasa.gov/image-article/milky-way-extends-above-earths-horizon/) from the International Space Station. Other astronomical photography and credits are noted above.

### Photography used across the site

The Members Area hero and homepage observation feature use the original Nakshatra stargazing photograph (`assets/home-1.jpg`). The homepage student feature uses the original sky chart (`assets/home-2.gif`). A generated starfield (`assets/mission-starfield.webp`) fills the homepage activities section, with dark edge gradients to blend into nearby sections.

The original Andromeda image remains as a subdued footer background on every page.

| Section | Image source |
| --- | --- |
| Home activities | Original Nakshatra photograph and sky chart (`assets/home-1.jpg`, `assets/home-2.gif`) |
| Home invitation | Original generated comet above a lunar horizon (`assets/comet-lunar-horizon.webp`) |
| Objects of Interest | [Sombrero Galaxy, NASA/Hubble](https://images.nasa.gov/details/GSFC_20171208_Archive_e001172) |
| Events | [Meteor shower, NASA](https://images.nasa.gov/details/NHQ202508030001) |
| Activities Around | [Pillars of Creation, NASA/ESA/CSA/STScI](https://science.nasa.gov/asset/webb/pillars-of-creation-nircam-and-miri-composite-image/) |
| Gallery | [Lunar eclipse, NASA](https://images.nasa.gov/details/KSC-00pp0096) |

The six Objects of Interest photographs are from NASA's image library: [lunar eclipse](https://images.nasa.gov/details/KSC-03pd3082), [Jupiter–Saturn conjunction](https://images.nasa.gov/details/NHQ202012220003), [lunar transit](https://images.nasa.gov/details/GSFC_20171208_Archive_e000885), [Helix Nebula](https://images.nasa.gov/details/PIA18164), [spiral galaxy](https://images.nasa.gov/details/GSFC_20171208_Archive_e000687), and [Perseid meteor shower](https://images.nasa.gov/details/NHQ202108110005). Images are stored locally as optimized WebP files.
