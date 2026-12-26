# Fieldnotes North

Independent fictional travel/adventure website concept for Abdul Razzaq. Designed as a responsive, image-rich portfolio project. No real travel services, bookings, payments, or data collection; itineraries and prices are illustrative sample content.

## Run locally

Open index.html directly, or run `python -m http.server 8000` in this directory and browse http://localhost:8000. No framework, build step, account, API key, or runtime dependencies are needed.

## Features

- Five independent controls in the trip finder (duration, experience, budget, saved-only, sort); six demo routes with actual matching photographs.
- Accessible gallery/itinerary dialog with keyboard arrow navigation and Escape; saves and removal of trips persist in browser localStorage.
- Responsive editorial landing, three photo hero slides, field journal galleries, demo trip planner with local estimate and downloadable text itinerary.
- Mobile navigation, reduced-motion CSS, no autoplay, all photos and fonts are local.

## Image credits

All photos are genuine Wikimedia Commons photographs of the indicated locations, licensed under Creative Commons Attribution-ShareAlike. Resized/re-encoded to WebP and displayed with responsive crops; photo adaptations remain under their original licenses. The image licenses are independent of site code. Photographer credit, original source, and license are also linked from the production website footer.

| Local asset | Original photograph | Photographer | License |
|---|---|---|---|
| `assets/attabad-panorama.webp` | [Attabad Lake Panorama, Hunza Valley.jpg](https://commons.wikimedia.org/wiki/File:Attabad_Lake_Panorama,_Hunza_Valley.jpg) | Hamza.sana21 | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0) |
| `assets/attabad.webp` | [Attabad lake in Hunza Valley.jpg](https://commons.wikimedia.org/wiki/File:Attabad_lake_in_Hunza_Valley.jpg) | Ek | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0) |
| `assets/attabad-close.webp` | [Attabadlake Hunza Valley.jpg](https://commons.wikimedia.org/wiki/File:Attabadlake_Hunza_Valley.jpg) | Waqasali1995 | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0) |
| `assets/fairy.webp` | [Fairy Meadows, the land of Fairies.jpg](https://commons.wikimedia.org/wiki/File:Fairy_Meadows,_the_land_of_Fairies.jpg) | Fassifarooq | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0) |
| `assets/nanga.webp` | [NangaParbat from fairy meadows.JPG](https://commons.wikimedia.org/wiki/File:NangaParbat_from_fairy_meadows.JPG) | NAK | [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0) |
| `assets/nanga-sun.webp` | [Nanga Parbat,Fairy Meadows.jpg](https://commons.wikimedia.org/wiki/File:Nanga_Parbat,Fairy_Meadows.jpg) | Fizashakoor | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0) |
| `assets/passu.webp` | [Passu Cones, Pakistan.jpg](https://commons.wikimedia.org/wiki/File:Passu_Cones,_Pakistan.jpg) | Musab243 | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0) |
| `assets/passu-road.webp` | [The mighty Passu cones from KKH , Gilgit Baltistan.jpg](https://commons.wikimedia.org/wiki/File:The_mighty_Passu_cones_from_KKH_,_Gilgit_Baltistan.jpg) | Mimalkera | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0) |
| `assets/kachura.webp` | [Kachora Lake Skardu Gilgit Baltistan Pakistan.jpg](https://commons.wikimedia.org/wiki/File:Kachora_Lake_Skardu_Gilgit_Baltistan_Pakistan.jpg) | Azmat akbar | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0) |
| `assets/hunza.webp` | [Karimabad Hunza, Gilgit-Baltistan.jpg](https://commons.wikimedia.org/wiki/File:Karimabad_Hunza,_Gilgit-Baltistan.jpg) | Fassi Farooq | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0) |
| `assets/deosai.webp` | [Sheosar Lake-Deosai Plains.jpg](https://commons.wikimedia.org/wiki/File:Sheosar_Lake-Deosai_Plains.jpg) | sarah bashir | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0) |

## Fonts

DM Sans and Playfair Display (Google Fonts, SIL Open Font License 1.1). Self-hosted Latin WOFF2 subset files. Original license files are included in assets.

## Deployment

Deploy this directory as a static website. Site does not require environment variables. Keep image and font credits in place. No real bookings or customer data are handled.

The included Netlify configuration publishes this directory and sets a restrictive CSP (local assets only, no external requests, embedded frames, or real form submissions), secure MIME/referrer/frame headers, and disabled device permissions. The CSP blocks third-party framing; preview the public address directly if necessary.

## Validation

- HTML IDs, all local asset references and fragment/label targets, WebP decode and JS syntax checked successfully.
- Node DOM-mock tests passed for six initial cards, combined duration/experience/budget filters, empty state/reset, sorting, local favorites, modal/galleries, and planner estimate/reset.
- Real browser testing remains the responsibility of the integrated preview/deployment process; mocked DOM tests do not guarantee all browser behavior.
