# MyArtSpace — Digital Art Gallery (Android)

An Android app that works as a pocket art gallery, built with **Kotlin** and **Jetpack Compose**. Users browse famous paintings one at a time and move between artworks with **Back** and **Next** buttons. Each artwork shows the painting, its title, the artist and the year.

## Featured Artworks
| Artwork | Artist |
|---|---|
| The Scream | Edvard Munch (1893) |
| Girl with a Pearl Earring | Johannes Vermeer (1665) |
| A Sunday Afternoon on the Island of La Grande Jatte | Georges Seurat (1884) |
| Self Portrait | Vincent van Gogh (1889) |
| Self-Portrait with Green Vest | Eugène Delacroix (1837) |
| The Shop Sign of Gersaint | Jean-Antoine Watteau (1720) |

## Features
- Framed artwork display with elevation and shadow
- Title, artist and year shown below each painting
- **Back / Next** navigation through the gallery
- State handled with Compose `remember` and `mutableStateOf`
- All text stored in string resources (`strings.xml`), ready for translation
- Material 3 design

## Tech Used
| Area | Technology |
|---|---|
| Language | Kotlin |
| UI | Jetpack Compose, Material 3 |
| Build | Gradle (Kotlin DSL), Android Studio |

## Project Structure
```
app/src/main/
├── java/my/edu/aiu/app/myartspace/
│   ├── MainActivity.kt   # ArtSpaceMain (state + navigation), ArtWithTitle (artwork card)
│   └── ui/theme/         # Colours, typography and theme
└── res/
    ├── drawable/         # Artwork images
    └── values/strings.xml
```

## How to Run
1. Clone the repository:
   ```bash
   git clone https://github.com/khinpwintyatimaung/MyArtSpace.git
   ```
2. Open the folder in **Android Studio** and let Gradle sync.
3. Run on an emulator or device with **Android 15 (API 35)** or later (the app's `minSdk` is 35).

## What I Learned
- Managing UI state in Jetpack Compose
- Building reusable composables with parameters
- Using image and string resources in Android

## Author
**Khin Pwint Yati Maung** — Computer Science student, Albukhary International University
