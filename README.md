&#x20;\<p align="center">
&#x20; \<img src="[https://img.shields.io/badge/aminbiography%20%7C%20AI%20Universe-Artificial%20Intelligence-skyblue?style=for-the-badge&labelColor=green](https://img.shields.io/badge/aminbiography%20%7C%20AI%20Universe-Artificial%20Intelligence-skyblue?style=for-the-badge\&labelColor=green)" alt="aminbiography | AI Universe">
&#x20; \<img src="[https://img.shields.io/badge/Development-Study--Based%20Development-purple?style=for-the-badge&labelColor=green](https://img.shields.io/badge/Development-Study--Based%20Development-purple?style=for-the-badge\&labelColor=green)" alt="Study-Based Development">
\</p>

\<p align="center">
&#x20; An interactive AI discovery platform bringing together artificial intelligence tools, machine-learning services, and developer APIs from multiple public catalogs, with dynamic search, filtering, and locally bundled fallback data.
\</p>

---

# AI Universe | Discover AI Tools

---

**Live URL:** [https://aminbiography.github.io/ai-universe/](https://aminbiography.github.io/ai-universe/)

---



\<p align="center">
&#x20; \<em>Visual background reference for the AI Universe project.\</em>
\</p>

---

## Project Overview

**AI Universe** is a browser-based AI discovery platform developed using HTML5, CSS3, Bootstrap 5, and JavaScript. The project brings together publicly available artificial intelligence tools, machine-learning services, and developer APIs within a unified web interface.

The application integrates multiple external data sources to present AI products and API providers in an organized, searchable catalog. Users can explore available resources, search by product names or capabilities, filter listings by resource type and free-tier availability, and access additional information about individual entries.

The platform retrieves data independently from two public catalogs: Flocci AI Tools and Public APIs. It also includes a locally bundled JSON fallback catalog to maintain basic application functionality when external sources are unavailable.

An additional HTML and JavaScript implementation demonstrates an earlier AI tools discovery experience using the Programming Hero AI Tools API.

Developed as part of a practical web development learning journey, this project focuses on JavaScript programming, asynchronous data retrieval, API integration, dynamic DOM manipulation, and interactive user interface development.

---

## Features & Functionality

### AI Tools Discovery

- Displays AI products and platforms from public AI tool catalogs.
- Presents tool names, descriptions, categories, and available capabilities.
- Identifies individual entries as AI tools or AI APIs.
- Provides direct links to external provider websites.
- Organizes AI resources within a responsive card-based interface.

### AI API Discovery

- Retrieves machine-learning API listings from the Public APIs catalog.
- Displays API names, descriptions, categories, and authentication information.
- Identifies available HTTPS and CORS support when provided by the source.
- Provides links to external API providers and their documentation.

### Live Product Search

- Includes an interactive search field in the application header.
- Searches dynamically across tool names, descriptions, categories, and capabilities.
- Updates displayed results based on search input.
- Provides an empty-state message when no matching results are found.

### Interactive Filtering

- Includes an All filter to display available resources.
- Provides an AI Tools filter for AI product listings.
- Provides an AI APIs filter for API listings.
- Includes a Free / Free Tier filter for entries identified as free or offering free-tier access.
- Updates the catalog dynamically when filters are selected.

### Sorting & Organization

- Supports alphabetical sorting by name (A–Z).
- Supports sorting by catalog source.
- Organizes entries into a responsive grid layout.
- Removes duplicate entries based on normalized tool names.

### Detailed Information Modal

- Provides an interactive Details button for individual listings.
- Displays descriptions, categories, pricing information, and data sources.
- Presents authentication information when available.
- Displays relevant capabilities and keywords.
- Provides direct links to official websites and additional source details.

### Dynamic Catalog Loading

- Fetches AI tool information from the Flocci AI Tools catalog.
- Retrieves machine-learning API listings from the Public APIs catalog.
- Processes multiple external data sources independently.
- Normalizes incoming JSON data into a consistent application structure.
- Handles unavailable external sources using Promise-based asynchronous operations.

### Local Fallback Data

- Includes a locally bundled JSON catalog.
- Provides alternative AI tool and API listings when external catalogs cannot be accessed.
- Maintains basic discovery functionality without depending entirely on remote sources.
- Displays catalog loading and availability status messages.

### Load More Functionality

- Initially displays nine catalog entries.
- Provides a Load More button to display additional results.
- Updates the visible listing count dynamically.
- Hides the button when all matching entries have been displayed.

### Additional AI Tools Implementation

- Includes an alternative AI discovery interface in `ph.html`.
- Integrates the Programming Hero AI Tools API.
- Dynamically generates AI tool cards using JavaScript.
- Retrieves individual AI tool information through a dedicated API endpoint.
- Demonstrates modal-based presentation of AI descriptions, pricing, features, integrations, and examples.

---

## Technologies & Tools

| Technology           | Application                                                 |
| -------------------- | ----------------------------------------------------------- |
| HTML5                | Web page structure and content                              |
| CSS3                 | Styling, visual effects, animations, and responsive layouts |
| JavaScript (ES6)     | Application functionality and interactive behavior          |
| Bootstrap 5          | Responsive layout, cards, components, and modal interfaces  |
| Bootstrap Icons      | Interface icons and visual indicators                       |
| Fetch API            | Retrieving data from external API endpoints                 |
| JSON                 | External catalog data and local fallback resources          |
| Async JavaScript     | Asynchronous data retrieval and processing                  |
| Promise.allSettled() | Independent handling of multiple external data sources      |
| DOM Manipulation     | Dynamic catalog rendering and interface updates             |
| GitHub Pages         | Application deployment                                      |

---

## Project Information

| Attribute                  | Details                                                                   |
| -------------------------- | ------------------------------------------------------------------------- |
| Project Name               | AI Universe                                                               |
| Project Type               | AI Tools & API Discovery Web Application                                  |
| Development Approach       | Study-Based Development                                                   |
| Primary Language           | JavaScript                                                                |
| Markup Language            | HTML5                                                                     |
| Styling                    | CSS3                                                                      |
| UI Framework               | Bootstrap 5                                                               |
| Main HTML File             | `index.html`                                                              |
| Main JavaScript File       | `script.js`                                                               |
| Additional HTML File       | `ph.html`                                                                 |
| Additional JavaScript File | `script-ph.js`                                                            |
| Local Data File            | `data/fallback-tools.json`                                                |
| External AI Tools Source   | Flocci AI Tools                                                           |
| External API Source        | Public APIs                                                               |
| Additional API Source      | Programming Hero AI Tools API                                             |
| Deployment Platform        | GitHub Pages                                                              |
| Repository                 | [aminbiography/ai-universe](https://github.com/aminbiography/ai-universe) |
| Maintained By              | Mohammad Aminul Islam                                                     |

---

## Data Sources & API Integration

The application combines information from multiple public data sources to provide a unified AI discovery experience.

| Data Source                                                                        | Application                                            |
| ---------------------------------------------------------------------------------- | ------------------------------------------------------ |
| [Flocci AI Tools](https://aitools.flocci.in/)                                      | AI products, platforms, categories, and capabilities   |
| [Public APIs](https://publicapis.lol/)                                             | Machine-learning API listings and provider information |
| [Programming Hero AI Tools API](https://openapi.programming-hero.com/api/ai/tools) | AI tool listings in the additional implementation      |
| Local JSON Catalog                                                                 | Fallback AI tools and API provider information         |

### Data Retrieval & Processing

The primary implementation uses JavaScript's Fetch API to retrieve JSON data from external sources.

The application processes the available responses independently, normalizes their structures, combines successful results, and removes duplicate entries before displaying them.

If one external catalog becomes unavailable, the application can continue using the other successful source. When both remote catalogs fail, it attempts to load the locally bundled fallback data.

**Important:** External API availability, pricing, authentication requirements, rate limits, and access policies depend on the respective providers and may change over time.

---

## Repository Structure

```text
ai-universe/
│
├── assets/
│   └── pcb-circuit-board.jpg
│
├── data/
│   └── fallback-tools.json
│
├── README.md
├── index.html
├── ph.html
├── script-ph.js
└── script.js
```

### File Descriptions

| File / Directory        | Description                                                                                |
| ----------------------- | ------------------------------------------------------------------------------------------ |
| `assets/`               | Stores visual assets used by the application                                               |
| `pcb-circuit-board.jpg` | AI-themed background image for the main interface                                          |
| `data/`                 | Contains locally stored JSON data                                                          |
| `fallback-tools.json`   | Provides fallback AI tools and API listings                                                |
| `README.md`             | Project documentation                                                                      |
| `index.html`            | Main AI Universe application interface                                                     |
| `ph.html`               | Additional AI discovery interface using the Programming Hero API                           |
| `script-ph.js`          | JavaScript functionality for the additional API implementation                             |
| `script.js`             | Main application logic, API integration, search, filtering, sorting, and dynamic rendering |

---

## Getting Started

Follow the instructions below to run the project on your local machine.

### Prerequisites

- A modern web browser
- Git
- Python 3 (for running a local development server)
- A code editor such as Visual Studio Code

### 1. Clone the Repository

```bash
git clone https://github.com/aminbiography/ai-universe.git
```

### 2. Navigate to the Project Directory

```bash
cd ai-universe
```

### 3. Start a Local Development Server

Because the application loads a local JSON fallback file, it should be served over HTTP rather than opened directly through the browser using the `file://` protocol.

Using Python:

```bash
python -m http.server 8000
```

### 4. Open the Application

Visit the following address in your browser:

```text
http://localhost:8000
```

The application will attempt to retrieve data from its configured public catalogs and use the bundled fallback data when both remote sources are unavailable.

---

## Learning Objectives

This project provides practical experience with:

- JavaScript programming and ES6 concepts.
- HTML5 document structure and CSS3 styling.
- Bootstrap-based responsive web development.
- Fetch API and external data integration.
- Working with JSON data structures.
- Asynchronous JavaScript programming.
- Promise handling with `Promise.allSettled()`.
- Dynamic DOM manipulation and content rendering.
- Search functionality and real-time filtering.
- Sorting and organizing dynamically retrieved data.
- Creating interactive cards and modal interfaces.
- Handling API errors and unavailable external resources.
- Implementing local JSON fallback mechanisms.
- Managing multiple data sources within a single application.
- Deploying static web applications using GitHub Pages.

---

## Important Notes & Limitations

### External API Availability

The application depends on publicly accessible external catalogs. Their availability, response structures, endpoints, and access policies may change.

### Free-Tier Information

The Free / Free Tier filter represents the pricing information or classification supplied by the catalog. It does not guarantee unlimited free usage or permanent free access.

### API Authentication

Some listed AI API providers require user registration, authentication, or API keys to access their services. The application provides discovery information and external links; it does not execute AI inference requests or store provider API keys.

### Fallback Catalog

The local fallback JSON file provides a limited collection of AI tools and API providers. It is intended to maintain basic discovery functionality when external catalogs are unavailable.

---

## Project Resources & References

| Resource                   | Link                                                              |                                                                                                                   |
| -------------------------- | ----------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| GitHub Repository          | [AI Universe](https://github.com/aminbiography/ai-universe)       |                                                                                                                   |
| Live Application           | [AI Universe                                                      | Discover AI Tools]\([https://aminbiography.github.io/ai-universe/](https://aminbiography.github.io/ai-universe/)) |
| Flocci AI Tools            | [AI Tools Directory](https://aitools.flocci.in/)                  |                                                                                                                   |
| Public APIs                | [Public API Directory](https://publicapis.lol/)                   |                                                                                                                   |
| Programming Hero API       | [AI Tools API](https://openapi.programming-hero.com/api/ai/tools) |                                                                                                                   |
| Bootstrap                  | [Bootstrap Documentation](https://getbootstrap.com/)              |                                                                                                                   |
| Bootstrap Icons            | [Bootstrap Icons](https://icons.getbootstrap.com/)                |                                                                                                                   |
| Main HTML File             | `index.html`                                                      |                                                                                                                   |
| Main JavaScript File       | `script.js`                                                       |                                                                                                                   |
| Additional HTML File       | `ph.html`                                                         |                                                                                                                   |
| Additional JavaScript File | `script-ph.js`                                                    |                                                                                                                   |
| Fallback Data              | `data/fallback-tools.json`                                        |                                                                                                                   |
| Visual Asset               | `assets/pcb-circuit-board.jpg`                                    |                                                                                                                   |

---

## Development & Future Opportunities

The project establishes a foundation for exploring additional AI discovery and API integration concepts, including:

- Expanded AI tools and platform catalogs.
- Additional AI model and API provider integrations.
- Advanced search and category-based filtering.
- More comprehensive AI tool comparison functionality.
- Enhanced pricing and subscription information.
- Provider-specific authentication and API documentation.
- Improved catalog synchronization and data validation.
- Additional AI resource classification and organization.
- Enhanced tool details and capability descriptions.
- More advanced discovery and recommendation features.
- Improved error handling and external API reliability.
- Further development of interactive AI discovery experiences.

---

## About the Project

**AI Universe** represents a practical application of JavaScript in modern web development, demonstrating how multiple public data sources can be integrated into a unified discovery platform.

By combining external AI catalogs, machine-learning API listings, dynamic search, interactive filtering, detailed information modals, and locally bundled fallback data, the project demonstrates how programming concepts can be translated into a functional AI resource discovery experience.

It is part of the **aminbiography** development portfolio, documenting projects, practical implementations, and continued exploration of web technologies and artificial intelligence.

---

## Contributing

Contributions, issues, and feature requests are welcome! Feel free to check the [Issues page](https://github.com/aminbiography/ai-universe/issues).

---

## Author

**Mohammad Aminul Islam**

- **GitHub:** [@aminbiography](https://github.com/aminbiography)

---

\<p align="center">   \<strong>Explore · Discover · Learn · Build\</strong> \</p>

---

\#AIUniverse #ArtificialIntelligence #AITools #AIAPIs #MachineLearning #JavaScript #ES6 #HTML5 #CSS3 #Bootstrap5 #FetchAPI #WebDevelopment #APIIntegration #aminbiography #MohammadAminulIslam
