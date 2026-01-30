# Legal Fragmentation Tax Calculator

A diagnostic tool to quantify the hidden cost of disconnected tools, scattered knowledge, and a legal function with no memory.

## Features

- **Interactive Calculator**: Step-by-step wizard to assess your legal team's fragmentation
- **Comprehensive Analysis**: Calculates costs across multiple dimensions:
  - Institutional Re-Discovery (knowledge loss)
  - Shadow AI Liability
  - Outside Counsel Gap
  - Manual Data Entry
  - Context Switching
- **Visual Results**: Gauge visualization, cost breakdown charts, and detailed calculations
- **Export Options**: Download results as PNG or PDF
- **Dark/Light Mode**: Toggle between themes
- **Mobile Responsive**: Optimized for all device sizes

## How to Use

1. Open `fragmentation-tax-calculator-v2.html` in a web browser
2. Follow the 4-step process:
   - **Step 1**: Select your situation (Too Many Tools vs Minimal Tooling) and choose your tools
   - **Step 2**: Enter your team sizes and salary information
   - **Step 3**: Estimate time lost to various inefficiencies
   - **Step 4**: View your results and download the report

## Methodology

Calculations are based on standard legal ops benchmarks for Mid-Market/Enterprise legal functions:

- **Hourly rate**: Derived from fully-loaded salary ÷ 2,080 annual hours
- **Institutional re-discovery**: Assumes 40% of search time is duplicative
- **Outside Counsel Gap**: Uses AMLAW 100 average billable rate ($700/hr) and applies to senior legal leaders only (15% of legal team, min 1, max 5)
- **Shadow AI risk**: Assumes 10% adoption rate of non-enterprise LLM instances
- **Context switching**: Based on UC Irvine research showing 3-5 minutes to refocus after tool switches. Calculated as 4 minutes per switch × additional switches per search session (2 per tool beyond 3)

## Technologies

- React 18.2.0
- HTML2Canvas for export functionality
- jsPDF for PDF generation
- Vanilla CSS with CSS Variables for theming

## License

Built by [Stephanie Nweke](https://www.linkedin.com/in/stephanie-nweke/) · Exploring the future of legal intelligence
