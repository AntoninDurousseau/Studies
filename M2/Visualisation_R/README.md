# Data Visualization with R (Visualisation_R)

## Overview

Practical exercises in creating professional, publication-quality data visualizations using R. This course emphasizes the grammar of graphics principles through ggplot2, modern data transformation with dplyr and tidyverse, and real-world applications including interactive dashboards with Shiny.

**Academic Level:** Master 2  
**Primary Technology:** R (ggplot2, dplyr, tidyverse, Shiny)  
**Development Environment:** RStudio

---

## 📂 Directory Structure & Contents

### **tp1/** - Introduction to ggplot2 and Grammar of Graphics

Foundational course in data visualization principles and ggplot2 implementation.

#### Files

**Course Materials:**
- **`3-td_ggplot2---enonce.html`** - Exercise instructions (compiled HTML)
  - Problem statements and learning objectives
  - Expected outputs and evaluation criteria
  - Code templates for exercises
  - Instructions in French with English comments

- **`3-td_ggplot2 - enonce.Rmd`** - R Markdown source (editable)
  - Reusable R Markdown template
  - Can be rendered to HTML, PDF, or Word
  - Includes both code and narrative sections

**Project & Environment:**
- **`tp1.Rproj`** - RStudio project file
  - Automatically sets working directory
  - Preserves environment settings
  - Enables reproducible workflows

**Styling:**
- **`style.css`** - Custom HTML styling
  - Controls appearance of rendered HTML output
  - Customizable color scheme and fonts
  - Professional formatting

**Reference Material:**
- **`manchot.png`** - Example visualization
  - Reference penguin dataset visualization
  - Demonstrates ggplot2 output quality
  - Used as inspiration for exercises

**Data:**
- **`data/datafreMPTL.RData`** - Dataset (excluded from git)
  - R data object containing exercise dataset
  - Pre-cleaned data ready for analysis
  - Multiple variables for visualization practice

---

### **tp2/** - Advanced Graphics and Spatial Visualization

Advanced visualization techniques with real-world geographic and categorical data.

#### Files

**Course Materials:**
- **`4-td_graphiques---enonce.html`** - Advanced exercise instructions
  - Complex visualization scenarios
  - Multi-layer plot construction
  - Integration of multiple data sources
  - Spatial analysis techniques

- **`4-td_graphiques - enonce.Rmd`** - R Markdown source (editable)
  - Advanced code examples
  - Reusable code templates
  - Rendering to multiple formats

**Project & Environment:**
- **`tp2.Rproj`** - RStudio project file
  - Project-specific settings
  - Working directory configuration

**Styling:**
- **`style.css`** - HTML styling configuration

**Data Directory - `data/` (excluded from git):**
- **`accidentsVelo.csv`** - Bicycle accident statistics
  - Real French road accident data
  - Geographic coordinates (latitude, longitude)
  - Multiple columns: date, severity, location, conditions
  - Time-series and spatial data combined
  - Used for choropleth and geographic visualization

- **`departements-francais.xlsx`** - French administrative regions
  - Departement (French administrative division) boundaries
  - Geographic identifiers and names
  - Merged with accident data for regional visualization
  - Enables choropleth maps by region

- **`accidents-velos-schema.json`** - Data schema definition
  - Formal schema specification
  - Field names, types, and constraints
  - Data validation reference

- **`accidents-velos-tableschema.json`** - Table schema specification
  - Table-specific metadata
  - Column definitions and formats
  - Used by data validation tools

- **`description-des-bases-de-donnees-annuelles-2021.pdf`** - Database documentation
  - Official database documentation (French)
  - Description of all fields and variables
  - Data collection methodology
  - Reference for understanding data quality

---

### **tp3/** - Interactive Visualizations and Shiny Applications

Building interactive web-based dashboards and applications with Shiny framework.

#### Files

**Course Materials:**
- **`5-exemple_markdown.html`** - R Markdown example output
  - Rendered HTML from R Markdown
  - Demonstrates interactive HTML capabilities
  - Example of knitted R Markdown document

- **`5-exemple_markdown.Rmd`** - R Markdown source (editable)
  - Template for interactive documents
  - Markdown with embedded R code
  - Can include Shiny components

**Project & Environment:**
- **`tp3.Rproj`** - RStudio project file

**Styling:**
- **`style.css`** - Styling configuration

**Shiny Applications:**

#### **sh-first_app/app.R** - Basic Shiny Application
Foundational Shiny application demonstrating core concepts.

**Purpose:**
- Introduction to Shiny framework
- Basic interactive components
- Input-output reactivity
- Simple data visualization

**Components:**
```
app.R (single file containing both UI and server logic)
├── UI (User Interface)
│   ├── Input widgets (sliders, dropdowns, buttons)
│   ├── Output placeholders (plots, tables, text)
│   └── Layout structure
└── Server (Reactive Logic)
    ├── Reactive expressions
    ├── Event handlers
    └── Output rendering
```

**Features Demonstrated:**
- UI input controls (sliders, checkboxes, selects)
- Reactive outputs that update based on inputs
- Plot rendering with reactivity
- Table output formatting
- Event-driven programming basics

**Key Topics:**
- Shiny UI structure
- Render functions (renderPlot, renderTable, renderText)
- Reactive values and expressions
- Input/Output binding
- Application structure and organization

#### **sh-black_scholes/app-enonce.R** - Black-Scholes Option Pricing (Exercise)
Financial application example: interactive option pricing calculator.

**Purpose:**
- Financial application of Shiny
- Real-world business use case
- Educational finance tool
- Exercise version for student completion

**Components:**
- **UI Section:**
  - Input parameters (stock price, strike, time, volatility, rate)
  - Slider ranges and default values
  - Control panel layout
  
- **Server Section:**
  - Black-Scholes formula implementation
  - Reactive price calculation
  - Payoff diagram rendering
  - Price sensitivity analysis

**Financial Concepts Implemented:**
- Black-Scholes option pricing model
- Call and put option valuation
- Greeks (delta, gamma, theta, vega)
- Volatility surface and sensitivity
- Real-time parameter sensitivity

**Interactive Features:**
- Input controls for all parameters
- Real-time option price updates
- Payoff diagrams (interactive plots)
- Parameter sensitivity visualization
- Educational annotations

**Educational Value:**
- Demonstrates Shiny in finance domain
- Integrates financial theory with coding
- Provides template for other financial calculators
- Shows data input validation and error handling

---

## 📚 Learning Path & Topics

### Part 1: Grammar of Graphics (tp1)
**Objectives:** Understand fundamental visualization principles and ggplot2 framework

**Topics:**
- **Grammar of Graphics Principles (Wilkinson's framework):**
  - Data and variables
  - Aesthetic mappings (position, color, size, shape)
  - Geometric objects (geoms)
  - Statistical transformations
  - Scales and coordinate systems
  - Themes and faceting

- **ggplot2 Fundamentals:**
  - Basic syntax and structure
  - Mapping vs setting aesthetics
  - Layer-by-layer construction
  - Geometric layers:
    - `geom_point()` - scatter plots
    - `geom_line()` - line plots
    - `geom_bar()` - bar charts
    - `geom_histogram()` - histograms
    - `geom_density()` - density plots
    - `geom_boxplot()` - box plots

- **Statistical Layers:**
  - `stat_summary()` - aggregate statistics
  - `stat_smooth()` - trend lines and confidence bands
  - `stat_bin()` - histogram binning
  - `stat_count()` - counting observations

- **Scales and Colors:**
  - Continuous and discrete scales
  - Color scales (viridis, brewer palettes)
  - Custom color palettes
  - Scale transformations (log, sqrt)
  - Guides and legends

- **Faceting:**
  - `facet_wrap()` - single variable faceting
  - `facet_grid()` - two-variable faceting
  - Multi-panel visualization strategies

- **Themes and Customization:**
  - Built-in themes (theme_minimal, theme_classic)
  - Theme element customization
  - Font and text styling
  - Background and panel customization
  - Publication-ready figure formatting

**Exercises:**
- Create basic scatter plots with different aesthetics
- Build multi-layer visualizations
- Customize colors, scales, and themes
- Create faceted plots from complex datasets
- Produce publication-quality figures

**Output:** Collection of ggplot2 visualizations demonstrating all core concepts

---

### Part 2: Advanced Graphics & Spatial Data (tp2)
**Objectives:** Create complex visualizations with real-world geographic and categorical data

**Topics:**
- **Data Transformation with dplyr:**
  - `select()` - column selection
  - `filter()` - row filtering
  - `mutate()` - column creation
  - `group_by()` and `summarise()` - aggregation
  - `arrange()` - sorting
  - `join()` operations - merging datasets
  - Pipes (`%>%`) for workflow chaining

- **Geographic Visualization:**
  - Choropleth maps (color-coded regions)
  - Point maps (latitude/longitude plots)
  - Spatial data handling with `sf` package
  - Layering geographic and statistical data
  - Map projections and coordinate systems

- **Multi-variable Visualization:**
  - Combining continuous and categorical variables
  - Complex aesthetic mappings
  - Multi-layer compositions
  - Statistical overlays on maps

- **Real-World Data Integration:**
  - Merging geographic boundaries with statistics
  - Handling missing or incomplete geographic data
  - Data validation and cleaning
  - Dealing with duplicate locations

- **Advanced Color Techniques:**
  - Sequential color scales (single hue progression)
  - Diverging color scales (centered divergence)
  - Categorical color palettes
  - Accessibility considerations (colorblind-friendly)
  - Color scale interpretation

- **Annotation & Labeling:**
  - Text annotations on plots
  - Highlighting specific regions or points
  - Legend customization
  - Axis and title formatting
  - Reference lines and shapes

- **Complex Transformations:**
  - Computing derived variables
  - Aggregating across multiple dimensions
  - Creating summary statistics for visualization
  - Preparing data for specific plot types

**Exercises:**
- Create choropleth map from regional data
- Overlay multiple data layers (geography + statistics)
- Build complex multi-faceted visualizations
- Merge and visualize data from multiple sources
- Create publication-quality complex figures

**Output:** Advanced visualizations showing geographic patterns and complex relationships

---

### Part 3: Interactive Visualizations & Shiny (tp3)
**Objectives:** Build interactive web-based data dashboards and applications

**Topics:**
- **Shiny Framework Basics:**
  - Application structure (UI + Server)
  - Reactive programming model
  - Input and output binding
  - Application lifecycle

- **UI Components:**
  - **Input Widgets:**
    - `sliderInput()` - numeric range selection
    - `selectInput()` - dropdown selection
    - `checkboxInput()` - binary toggle
    - `textInput()` - text entry
    - `dateInput()` - date selection
    - `actionButton()` - clickable button
  
  - **Layout Structures:**
    - `sidebarLayout()` - sidebar + main layout
    - `fluidPage()` - responsive grid layout
    - `tabsetPanel()` - tabbed interface
    - Custom CSS styling

- **Output Rendering:**
  - `renderPlot()` - plot rendering
  - `renderTable()` - table rendering
  - `renderText()` - text output
  - `renderDataTable()` - interactive tables
  - Conditional rendering (`if/else`)

- **Reactive Programming:**
  - Reactive values (`reactiveVal()`)
  - Reactive expressions (`reactive()`)
  - Observers (`observe()`)
  - Event handling (`observeEvent()`)
  - Lazy vs eager evaluation

- **Application Architecture:**
  - Single-file vs multi-file applications
  - Modularization and code organization
  - Managing state and side effects
  - Performance optimization
  - Error handling and validation

- **Financial Application (Black-Scholes):**
  - Implementing financial formulas
  - Real-time calculations
  - Parameter sensitivity analysis
  - Visualization of financial concepts
  - Educational tool design

- **Deployment:**
  - Running apps locally
  - Publishing to Shiny Server or shinyapps.io
  - Container deployment (Docker)
  - Performance considerations

**Exercises:**
- Build basic interactive plot dashboard
- Create input-driven data transformations
- Implement financial calculator (Black-Scholes)
- Design multi-panel interactive application
- Deploy application to public server

**Output:** Fully functional interactive Shiny applications

---

## 🛠️ Technologies & Tools

| Tool | Purpose | Version |
|------|---------|---------|
| **R** | Programming language | 4.0+ |
| **RStudio** | IDE for R development | Latest |
| **ggplot2** | Grammar of graphics visualization | 3.3+ |
| **dplyr** | Data manipulation (tidyverse) | 1.0+ |
| **tidyverse** | Collection of data science packages | Latest |
| **sf** | Spatial data handling | 1.0+ |
| **Shiny** | Interactive web framework | 1.6+ |
| **R Markdown** | Dynamic document generation | Latest |

---

## 📊 Datasets Used

### TP1 Data
- **datafreMPTL.RData:** Pre-processed dataset with multiple variables
  - Suitable for practicing various visualization types
  - Clean data ready for immediate visualization
  - Includes both continuous and categorical variables

### TP2 Data (Real-World French Data)
- **Bicycle Accident Data:**
  - Source: French national transportation authority
  - Contains: location, date, severity, conditions
  - ~10,000+ accident records
  - Geographic coverage: France-wide

- **Administrative Boundaries:**
  - French département (regional) boundaries
  - Geographic coordinates and identifiers
  - Enables regional aggregation and mapping

---

## 📚 Key Concepts Summary

### Visualization Principles
- **Tufte's Data-to-Ink Ratio:** Maximize information density
- **Color Theory:** Appropriate use of color in visualization
- **Accessibility:** Colorblind-friendly and readable designs
- **Gestalt Principles:** Visual grouping and perception

### ggplot2 Philosophy
- **Layered Grammar:** Build plots layer by layer
- **Separation of Concerns:** Data, aesthetics, geoms separate
- **Consistency:** Common syntax across all plot types
- **Flexibility:** Combine components in numerous ways

### Interactive Design
- **Responsiveness:** Immediate feedback to user actions
- **Clarity:** Information clearly presented
- **Control:** Users can explore data interactively
- **Guidance:** Interface guides users to insights

---

## 🚀 How to Use This Material

### Setup
1. Install R and RStudio:
   - Download from: https://www.r-project.org/ and https://www.rstudio.com/

2. Install required packages:
   ```r
   install.packages(c("ggplot2", "dplyr", "tidyverse", "shiny", "sf"))
   ```

3. For spatial visualization (optional):
   ```r
   install.packages(c("maps", "mapdata", "ggmap"))
   ```

### Running Exercises

**For tp1 and tp2 (R Markdown):**
1. Open `tp1.Rproj` or `tp2.Rproj` in RStudio
2. Open `.Rmd` file
3. Click "Knit" to render HTML
4. Modify code and re-render

**For tp3 (Shiny Apps):**
1. Open `app.R` in RStudio
2. Click "Run App" button
3. App opens in new window or browser
4. Interact with controls to see live updates

### Recommended Learning Path
1. Start with **tp1** - Master ggplot2 fundamentals
2. Progress to **tp2** - Apply to complex real-world data
3. Finish with **tp3** - Build interactive applications

---

## 📈 Expected Outcomes

After completing this course, you should be able to:

✓ Create publication-quality visualizations with ggplot2  
✓ Apply grammar of graphics principles to any dataset  
✓ Transform and prepare data with dplyr  
✓ Create geographic and choropleth visualizations  
✓ Build interactive web dashboards with Shiny  
✓ Design visualizations for specific audiences  
✓ Implement financial and business applications  
✓ Deploy interactive applications for sharing  
✓ Communicate complex data stories visually  

---

## 📚 Additional Resources

### Documentation
- ggplot2: https://ggplot2.tidyverse.org/
- dplyr: https://dplyr.tidyverse.org/
- Shiny: https://shiny.rstudio.com/
- R Markdown: https://rmarkdown.rstudio.com/

### Books & References
- "ggplot2: Elegant Graphics for Data Analysis" by Hadley Wickham
- "R for Data Science" by Hadley Wickham and Garrett Grolemund
- "Mastering Shiny" by Hadley Wickham (online: https://mastering-shiny.org/)

### Online Tutorials
- RStudio resources: https://www.rstudio.com/resources/
- DataCamp courses on R visualization
- TidyTuesday community projects

---

## 📝 Notes

- All exercises use French datasets and original French course materials
- R Markdown files (.Rmd) are editable templates
- HTML files (.html) are compiled outputs
- Code emphasizes readability and reproducibility
- Material assumes basic R knowledge (from L3/M1 level)
- Shiny apps include comments explaining reactive concepts
- Financial calculator app is intentionally incomplete for student exercise
- Some advanced topics marked for further exploration

---

## ✅ Checklist for Completion

### TP1 - Introduction to ggplot2
- [ ] Render `3-td_ggplot2 - enonce.Rmd` to HTML
- [ ] Create scatter plots with different aesthetics
- [ ] Build multi-layer visualizations
- [ ] Customize colors, scales, and themes
- [ ] Create faceted plots
- [ ] Produce publication-quality figures

### TP2 - Advanced Graphics
- [ ] Run tp2 project in RStudio
- [ ] Load and explore accident dataset
- [ ] Merge geographic and statistical data
- [ ] Create choropleth map
- [ ] Build complex multi-layer visualizations
- [ ] Generate publication-ready outputs

### TP3 - Interactive Applications
- [ ] Run sh-first_app locally
- [ ] Modify input parameters and observe reactivity
- [ ] Run Black-Scholes calculator
- [ ] Understand Shiny structure
- [ ] Extend application with new features
- [ ] Deploy app to Shiny Server or shinyapps.io

---

**Academic Level:** Master 2 Specialization  
**Last Updated:** November 30, 2026  
**Estimated Completion Time:** 15-20 hours (all three parts)  
**Software:** R, RStudio (Free & Open Source)
