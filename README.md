# ISKCON Temple Website

A modern, responsive website for ISKCON (International Society for Krishna Consciousness) built with React.js and Tailwind CSS. The site serves as a comprehensive digital platform for the temple — covering information about the organization, its programs, festivals, donations, and community services.

## Features

- **Home Page** — Hero slider, news section, YouTube content slider, quick donate widget, and festival highlights
- **About ISKCON** — History, philosophy, mission, and founder (Srila Prabhupada) pages
- **Temple Services** — Arti schedule, Saturday Satsang, and Sunday Feast details
- **Programs & Courses** — Bhakti Shastri, Bhakti Vriksha, Youth Seminar, Gita For You, Gopala Fun School, Counselling, and Corporate Programmes
- **Donation & Seva** — Nitya Seva, Gau Seva, Quick Donate, Life Membership, and Food for Life
- **Festivals** — Festival listings with individual donation forms
- **Samskaras** — Kirtan booking and Yagna booking
- **Special Events** — Sri Lanka Ramayana Yatra, Vaikunta Ekadashi
- **Policies & Legal** — Privacy policy, terms & conditions, return/refund, shipping & delivery, and guidelines
- **How to Reach** — Interactive map integration (Leaflet / Google Maps)

## Tech Stack

| Category | Technologies |
|---|---|
| **Framework** | React 18, React Router v6 |
| **Styling** | Tailwind CSS 3, Bootstrap 5, Styled Components, custom CSS |
| **UI Components** | React Bootstrap, React Slick carousel, Slick Carousel |
| **Icons** | React Icons, Font Awesome |
| **Maps** | Leaflet, React Leaflet, Google Maps API |
| **Build Tool** | Create React App (react-scripts 5) |

## Getting Started

### Prerequisites

- Node.js (v16 or later recommended)
- npm or yarn

### Installation

```bash
# Clone the repository
git clone https://github.com/<your-username>/iskcon-website.git
cd iskcon-website

# Install dependencies
npm install

# Start the development server
npm start
```

The app will open at [http://localhost:3000](http://localhost:3000).

### Available Scripts

| Command | Description |
|---|---|
| `npm start` | Run the development server |
| `npm run build` | Create an optimized production build in `build/` |
| `npm test` | Launch the test runner |
| `npm run lint` | Lint the codebase with ESLint |

## Project Structure

```
src/
├── index.js              # App entry point & route definitions
├── index.css             # Global styles
├── tailwind.css          # Tailwind CSS entry
├── Components/
│   ├── Header/           # Site-wide navigation header
│   ├── Footer/           # Footer with policy & legal pages
│   ├── HomeSlider/       # Hero carousel on the home page
│   ├── NewsSlider/       # News/updates carousel
│   ├── YtSlider/         # YouTube video slider
│   ├── Courses/          # Courses listing component
│   ├── Fastival/         # Festival listing & donation forms
│   ├── Quick Donate/     # Quick donation widget
│   └── utils/            # Shared utilities (slugify, etc.)
└── Pages/
    ├── Home/             # Landing page
    ├── About/            # About ISKCON
    ├── Founder/          # Srila Prabhupada
    ├── Philosophy/       # ISKCON philosophy
    ├── Mission/          # Mission & vision
    ├── MoreAbout/        # Additional info
    ├── Donate/           # Donation page
    ├── NityaSeva/        # Nitya Seva donations
    ├── GauSeva/          # Gau Seva donations
    ├── FoodForLife/      # Food for Life program
    ├── Temple/           # Arti, Satsang, Sunday Feast
    ├── OurProgram/       # Bhakti Shastri, Bhakti Vriksha, etc.
    ├── BhaktiShastri/    # Bhakti Shastri course
    ├── BhaktiVriksh/     # Bhakti Vriksha program
    ├── LifeTimeMembership/
    ├── SriLanka/         # Sri Lanka Ramayana Yatra
    ├── samskara/         # Kirtan & Yagna booking
    ├── Vaikunta Ekadashi/
    └── How to Reach/     # Map & directions
```

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/your-feature`)
3. Commit your changes (`git commit -m "Add your feature"`)
4. Push to the branch (`git push origin feature/your-feature`)
5. Open a Pull Request

## License

This project is private and maintained for ISKCON temple use.
