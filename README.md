# Web Scraper Projects

A collection of Python-based web scraping and automation tools for extracting, processing, and visualizing data from various websites.

## 📁 Projects

### [NVCC Spring 2026 Schedule Scraper](./nvcc-spring-2026/)

A tool to scrape and visualize course schedules from Northern Virginia Community College.

**Features:**

- Selenium-based dynamic content scraping
- CSV data export with Class Numbers for registration
- **GI Bill-aware schedule optimizer** (analyzes thousands of combinations)
- Conflict detection and campus preference scoring
- Interactive HTML calendar visualization
- Heavily commented code for educational purposes

[View Project →](./nvcc-spring-2026/)

---

## 🛠️ Technologies

- **Python 3.x**
- **Selenium WebDriver** - Browser automation
- **BeautifulSoup4** - HTML parsing
- **Regular Expressions** - Data extraction

## 📖 About

This repository serves as a portfolio of web scraping projects, demonstrating practical applications of automation, data extraction, and visualization techniques. Each project is designed to be educational, with detailed comments and architecture documentation.

## 🚀 Getting Started

Each project has its own README with specific setup instructions. Navigate to a project folder to learn more.

## 📝 License

Educational use and portfolio demonstration.

## Versioning

No aggregate version is currently declared for this collection. When a coherent milestone of the web-scraper collection is prepared and stable, it will be versioned with [Semantic Versioning](https://semver.org/spec/v2.0.0.html): the first prepared milestone is `0.1.0` and the first stable release is `1.0.0`. No manifest, `VERSION` file, or release is created today.

Compatibility is the documented contract of each delivered tool: its per-tool CLI options, configuration inputs, and exported data/file schemas. Individual subprojects may refine this contract for themselves. Before `1.0.0`, a `0.y.z` minor bump introduces new features or breaking changes and a patch bump delivers compatible fixes. From `1.0.0` onward, a major bump covers incompatible changes, a minor bump covers compatible features or deprecations, and a patch bump covers compatible fixes.
