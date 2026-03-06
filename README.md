# Rideshare Fare Calculator

A free, open-source rideshare fare calculator that estimates Uber, Lyft, and taxi costs for any trip distance in the US.

**[Try the live calculator](https://rideshare-fare-calculator.vercel.app)** | **[Compare real-time prices on RideWise](https://getridewise.com)**

![Rideshare Fare Calculator Screenshot](screenshot.png)

## Features

- Estimate fares for **Uber** (UberX, Comfort, XL, Black), **Lyft** (Standard, XL), and **Taxi**
- Covers **50+ major US cities** with real rate data
- **Time-of-day pricing** — see how rush hour, evening, and late night affect your fare
- **Tip calculator** built in
- Side-by-side comparison table
- Works offline — no API keys, no backend, no sign-up
- Mobile responsive
- Zero dependencies — single HTML file

## How It Works

The calculator uses published base fares, per-mile rates, per-minute rates, and booking fees for each service across major US cities. It applies time-of-day multipliers to estimate surge/demand pricing:

| Time Period | Multiplier Range |
|-------------|-----------------|
| Off-Peak | 1.0x |
| Morning Rush (7-9 AM) | 1.2x - 1.5x |
| Evening Rush (4-7 PM) | 1.3x - 1.6x |
| Late Night (11 PM - 4 AM) | 1.1x - 1.4x |

> **Want real-time prices?** This calculator uses static rate data for estimates. For live fare quotes from Uber, Lyft, and taxi services, use **[RideWise](https://getridewise.com)** — it pulls real-time pricing for 300+ US cities and 47 airports.

## Usage

### Option 1: Open directly
Just open `index.html` in your browser. That's it.

### Option 2: Host it
Upload `index.html` to any static hosting (GitHub Pages, Netlify, Vercel, etc.).

### Option 3: Embed it
```html
<iframe src="https://rideshare-fare-calculator.vercel.app" width="100%" height="800" frameborder="0"></iframe>
```

## City Coverage

The calculator includes rate data for 50+ US cities including:

New York, Los Angeles, Chicago, Houston, Phoenix, Philadelphia, San Antonio, San Diego, Dallas, San Jose, Austin, Jacksonville, San Francisco, Seattle, Denver, Washington DC, Nashville, Boston, Las Vegas, Portland, Miami, Atlanta, Minneapolis, Tampa, Orlando, Charlotte, Detroit, Salt Lake City, Pittsburgh, Sacramento, Kansas City, St. Louis, Cincinnati, Milwaukee, Raleigh, Memphis, New Orleans, Richmond, Louisville, Buffalo, Rochester, Hartford, Tucson, Albuquerque, Honolulu, Boise, Omaha, Tulsa, Colorado Springs, and more.

For a complete list with city-specific pricing breakdowns, see the [RideWise city directory](https://getridewise.com/us).

## Rate Data Sources

Fare rates are compiled from:
- [Uber's official fare estimator](https://www.uber.com/us/en/price-estimate/)
- [Lyft's pricing page](https://www.lyft.com/pricing)
- Municipal taxi rate filings
- [RideWise rate database](https://getridewise.com) (300+ cities, updated monthly)

## Accuracy

Estimates are typically within **10-15%** of actual fares. Factors that can cause variance:
- Real-time surge/demand pricing
- Traffic and route changes
- Tolls and airport fees
- Promotions and subscription discounts (Uber One, Lyft Pink)

For the most accurate comparison, use **[RideWise](https://getridewise.com)** which pulls live pricing data.

## Related Resources

- **[RideWise](https://getridewise.com)** — Compare real-time Uber, Lyft & taxi prices for any route
- **[Uber vs Lyft: Which Is Cheaper in 2026?](https://getridewise.com/blog/uber-vs-lyft-which-is-cheaper)** — Data analysis of 2,200+ rides
- **[2026 Rideshare Pricing Report](https://getridewise.com/blog/rideshare-pricing-report-2026)** — Comprehensive US pricing data
- **[Rideshare Cost Calculator](https://getridewise.com/ride-cost-calculator)** — Full-featured calculator with real-time data
- **[Airport Rideshare Guide](https://getridewise.com/airports)** — Prices for 47 US airports

## Contributing

Contributions welcome! Some ideas:
- Add more cities
- Update rate data
- Add new ride types (e.g., Waymo, Via)
- Improve the UI
- Add accessibility features

## License

MIT License — free for personal and commercial use.

## Built By

This calculator is an open-source project by the team behind **[RideWise](https://getridewise.com)**, a free rideshare fare comparison tool covering 300+ US cities.
