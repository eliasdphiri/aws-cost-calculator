# AWS Cost Calculator for Startups

> Cost estimation tool with physics-informed modeling, free tier analysis, and growth projections

## Overview

A comprehensive AWS cost calculator specifically designed for startups. Unlike generic calculators, this tool provides:

- **Physics-informed modeling** - Uses a power-law scaling model to account for economies of scale as usage grows
- **Startup-specific features** - Free Tier allowances, AWS credits, growth projections
- **Scenario comparison** - Compare On-Demand, Reserved, and Spot pricing
- **Smart workload profiles** - Pre-configured templates for common startup architectures
- **Export capabilities** - PDF summaries and CSV breakdowns for team discussions

## Features

### Core Calculator
- [x] 6 Workload profiles (Web App, Mobile Backend, SaaS, ML/AI, E-Commerce, Data Analytics)
- [x] Comprehensive service coverage (EC2, Lambda, Fargate, RDS, DynamoDB, S3, CloudFront, etc.)
- [x] Real-time cost calculation
- [x] Free Tier analysis (savings shown as their own line in the estimate)
- [x] AWS credits (new-account Free Tier credits and AWS Activate)
- [x] **Pricing Sources Tab** - Direct links to official AWS pricing pages for verification

### Advanced Features
- [x] **Scenario Comparison** - On-Demand vs Reserved (1yr/3yr) vs Spot instances, with discounts applied to the instance costs they cover
- [x] **Growth Projections** - 1, 6, and 12-month cost forecasts with user scaling
- [x] **Optimization Tips** - Context-aware recommendations based on configuration
- [x] **Export Options** - PDF summaries and CSV data exports
- [x] **Shareable URLs** - The full configuration travels in the URL and is restored when the link is opened
- [x] **Live Pricing Verification** - Links to current AWS pricing (stays valid in 2027+)

### UI/UX
- [x] Dark terminal-inspired aesthetic
- [x] Smooth animations and transitions
- [x] Responsive design (mobile-friendly)
- [x] Tab-based navigation
- [x] Real-time updates
- [x] Labelled form controls, keyboard-operable workload cards, visible focus indicators

## Quick Start

### Instant Deployment (No Build Required)

The calculator is a **single HTML file** (`index.html`) - nothing to install, no build process, no backend. React, Babel and jsPDF are loaded from public CDNs at runtime, so the browser needs internet access.

`aws-cost-calculator.html` is a small redirect to `index.html`, kept so that older links continue to work.

#### Option 1: Open Locally
```bash
# Just open the file in any modern browser
open index.html
```

#### Option 2: Deploy to Vercel
```bash
# Install Vercel CLI
npm i -g vercel

# Deploy (from the directory containing the HTML file)
vercel --prod
```

#### Option 3: Deploy to Netlify
```bash
# Via Netlify Drop
# Just drag and drop the folder containing index.html to https://app.netlify.com/drop

# Or via CLI
npm i -g netlify-cli
netlify deploy --prod
```

#### Option 4: GitHub Pages
```bash
# Create a new repo, add the file, and enable GitHub Pages
git init
git add index.html
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/yourusername/aws-cost-calculator.git
git push -u origin main

# Enable GitHub Pages in repo settings → Pages → Source: main branch
```

#### Option 5: AWS S3 Static Hosting
```bash
# Create S3 bucket
aws s3 mb s3://your-calculator-bucket

# Upload file
aws s3 cp index.html s3://your-calculator-bucket/index.html --acl public-read

# Enable static website hosting
aws s3 website s3://your-calculator-bucket --index-document index.html
```

## Architecture

### Technical Stack
- **Frontend**: React 18 (via CDN), JSX compiled in the browser by Babel Standalone - No build process
- **Styling**: Custom CSS with CSS variables for theming
- **PDF Export**: jsPDF library (loaded via CDN)
- **State Management**: React Hooks (useState)
- **Calculation Engine**: Pure functions (`calculateCosts`, `calculateGrowthProjections`, `calculateScenarios`, `generateTips`) kept separate from the UI component

### Design Philosophy

**1. Terminal-Inspired Aesthetics**
- Dark slate backgrounds (#0a0e1a)
- Electric cyan accents (#00e5ff)
- Monospace fonts (JetBrains Mono) for technical precision
- Animated grid background for depth

**2. Data-Driven UI**
- Cost values animate in (scale + fade)
- Timeline visualization for growth
- Color-coded badges and tip cards (green=savings, amber=warning, red=danger)

**3. Zero-Configuration Deployment**
- No npm packages to install
- No build step required
- No backend or database needed
- Just open in browser or deploy to any static host

### File Structure
```
index.html                    # Complete application (single file)
├── HTML structure
├── CSS styling
│   ├── Layout & components
│   ├── Animations
│   └── Responsive design
└── JavaScript (React)
    ├── Pricing data, free tier limits, modeling assumptions
    ├── Calculation engine
    ├── Shareable URL helpers
    ├── UI components
    └── Export functions
aws-cost-calculator.html      # Redirect to index.html (keeps older links working)
vercel.json                   # Clean URLs for the Vercel deployment
```

## Pricing Model

### Hybrid Pricing Approach

This calculator uses a **hybrid model** to stay accurate over time:

1. **Baseline Pricing (Hardcoded)** - Fast calculations, no pricing API calls
   - Last verified: December 2026, against the AWS Price List files
   - Based on US East (N. Virginia) region
   - Allows instant estimates without API calls

2. **Verification Links (Dynamic)** - Always current
   - Direct links to official AWS pricing pages
   - Click "Pricing Sources" tab to verify current rates
   - Ensures calculator remains useful in 2027, 2028, and beyond

**Why This Works:**
- Calculator stays functional even if AWS APIs change
- Users can verify current prices anytime
- No backend required - pure static HTML
- Perfect balance of speed and accuracy

### Data Sources
All pricing is based on **US East (N. Virginia)** region:
- EC2 On-Demand pricing (t3 family, Linux, hourly rate x 730 hours)
- Lambda pricing (per request + compute)
- Fargate pricing (per vCPU-hour and GB-hour)
- RDS pricing (db.t3 Single-AZ MySQL instances, hourly rate x 730 hours, plus gp3 storage)
- DynamoDB on-demand pricing
- S3 Standard storage pricing
- CloudFront and standard data transfer pricing
- Application Load Balancer, ElastiCache and SES pricing

All results are estimates. The `PRICING` object in `index.html` lists every constant with its unit; hourly rates are converted with 730 hours per month.

### Price Check, December 2026

Each rate below was read from the AWS Price List files for US East (N. Virginia) (`https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/<service>/current/us-east-1/index.json`), as published in November and December 2026.

| Service | Rate used |
|---------|-----------|
| EC2 t3, Linux, On-Demand | $0.0104 (micro) to $0.1664 (xlarge) per hour |
| Lambda | $0.20 per million requests, $0.0000166667 per GB-second |
| Fargate | $0.04048 per vCPU-hour, $0.004445 per GB-hour |
| RDS MySQL db.t3, Single-AZ | $0.017 (micro) to $0.136 (large) per hour, gp3 storage $0.115 per GB-month |
| DynamoDB on-demand | $0.625 per million writes, $0.125 per million reads, $0.25 per GB-month |
| S3 Standard | $0.023 per GB-month |
| CloudFront, United States | $0.085 per GB out |
| Data transfer out to the internet | $0.09 per GB |
| Application Load Balancer | $0.0225 per hour, $0.008 per LCU-hour |
| ElastiCache cache.t3.small, Redis OSS | $0.034 per hour |
| SES | $0.10 per 1,000 emails |

### Calculation Methodology

**1. Physics-Informed Scaling**
```javascript
// Users grow 50% per quarter; projections are shown 1, 6 and 12 months out
const multiplier = Math.pow(1.5, month / 3);
const projectedUsers = monthlyUsers * multiplier;

// Cost before the free tier follows a power law of that growth (exponent 0.85),
// so cost per user falls as the user base grows
const scaledCost = totalWithoutFreeTier * Math.pow(multiplier, 0.85);

// Free tier allowances are fixed, so today's saving is subtracted unscaled
const projectedCost = scaledCost - freeTierSavings;
```

This accounts for:
- Economies of scale as infrastructure grows
- Improved resource utilization at higher loads
- Better caching effectiveness
- Connection pooling efficiency

**2. Free Tier Logic**
```javascript
// Example: Lambda always-free allowance (1,000,000 requests and 400,000 GB-seconds per month)
if (showFreeTier) {
    const freeRequests = Math.min(requests, 1000000);
    const freeGbSeconds = Math.min(gbSeconds, 400000);
    saved.compute = (freeRequests / 1000000) * 0.20 + freeGbSeconds * 0.0000166667;
}
```

Only always-free allowances are applied. They do not expire, each is applied once to the service it belongs to, and none can exceed that service's cost:

| Service | Allowance applied |
|---------|-------------------|
| Lambda | 1,000,000 requests and 400,000 GB-seconds per month |
| DynamoDB | First 25 GB of table storage |
| CloudFront | First 1,000 GB of data transfer out per month |

The 12-month offers (750 EC2 hours, 750 RDS hours, 5 GB of S3) are not applied, because AWS only gave them to accounts created before July 15, 2025. Accounts created since then receive up to $200 in Free Tier credits instead. That amount, like the AWS Activate amounts, can be picked in the credits selector, and the summary then shows the annual estimate after credits.

The summary shows each category at list price, then one "Free Tier Savings" line, then the total. Amounts are rounded to cents per row, so the rows always add up to the total shown.

**3. Scenario Comparison**
- On-Demand: 100% of the estimate
- 1-Year Reserved: 30% off EC2 and RDS instance costs
- 3-Year Reserved: 45% off EC2 and RDS instance costs
- Spot Instances: 60% off EC2 compute (interruptible)

Serverless usage, storage, data transfer and other services cost the same in every scenario.

**4. Modeling Assumptions**

These live in the `ASSUMPTIONS` object and can be edited:
- Lambda: 100 ms average duration at 128 MB
- Fargate: 0.25 vCPU and 0.5 GB per task, running all month
- RDS: one Single-AZ MySQL instance with 20 GB of gp3 storage
- DynamoDB: 10 writes and 50 reads per user per month; 10% of the storage figure is also held in DynamoDB
- Networking: one Application Load Balancer at 0.5 LCU on average, always on
- Email: 0.5 emails per user per month via SES
- Monitoring: flat $5/month, or $30/month with Enhanced Monitoring

## Customization

### Branding

Update colors in the CSS `:root` variables:

```css
:root {
    --bg-primary: #0a0e1a;        /* Main background */
    --accent-cyan: #00e5ff;       /* Primary accent */
    --accent-blue: #2196f3;       /* Secondary accent */
    --accent-amber: #ffa726;      /* Warning color */
    --accent-emerald: #26a69a;    /* Success color */
}
```

### Adding Services

1. **Update Pricing Data**:
```javascript
const PRICING = {
    // ... existing services
    elasticbeanstalk: {
        environment_hour: 0.09,
    },
};
```

2. **Add to Calculation**:
```javascript
const calculateCosts = (rawConfig, showFreeTier) => {
    // ... existing calculations
    if (config.elasticbeanstalk_enabled) {
        gross.other += PRICING.elasticbeanstalk.environment_hour * HOURS_PER_MONTH;
    }
};
```

3. **Add UI Control**:
```javascript
<div className="toggle-switch">
    <label className="switch">
        <input
            id="elasticbeanstalk-enabled"
            type="checkbox"
            checked={config.elasticbeanstalk_enabled}
            onChange={(e) => setConfig({
                ...config, 
                elasticbeanstalk_enabled: e.target.checked
            })}
        />
        <span className="slider"></span>
    </label>
    <label htmlFor="elasticbeanstalk-enabled">Elastic Beanstalk</label>
</div>
```

### Adding Workload Profiles

```javascript
const WORKLOAD_PROFILES = {
    // ... existing profiles
    iot_platform: {
        name: 'IoT Platform',
        icon: '📡',
        desc: 'Connected devices',
        defaults: {
            compute_type: 'lambda',
            database_type: 'dynamodb',
            storage_gb: 200,
            traffic_gb: 500,
            lambda_requests: 10000000,
            iot_devices: 1000,
        }
    },
};
```

## Export Features

### PDF Export
- Configuration summary (workload, users, compute and database type)
- Cost breakdown by category, free tier savings, monthly and annual totals
- Pricing region, last-verified date and a note that the figures are estimates

### CSV Export
- Cost category breakdown
- Free tier savings row
- Monthly and annual totals
- Importable into Excel/Google Sheets

### Shareable URLs
```javascript
// URL format
?workload=web_app&users=10000&compute=ec2&size=t3_small&instances=2&requests=0&database=rds&dbsize=t3_small&storage=50&traffic=100&cdn=true&cache=false&monitoring=false&freeTier=true&credits=5000

// Generate share link
const pageUrl = window.location.href.split(/[?#]/)[0];
const shareUrl = `${pageUrl}?${params.toString()}`;
```

The "Share Configuration" button copies this link to the clipboard (or shows it for manual copying if the clipboard is unavailable). Opening the link restores the configuration.

## Advanced Usage

### URL Parameters

Load pre-configured setups via URL:

```
https://yoursite.com/?workload=saas&users=50000&compute=fargate&database=rds&storage=500&traffic=2000&freeTier=false
```

Parameters:
- `workload`: web_app | mobile_backend | saas | ml_ai | ecommerce | data_analytics
- `users`: Monthly active users (number)
- `compute`: ec2 | lambda | fargate
- `size`: t3_micro | t3_small | t3_medium | t3_large | t3_xlarge (EC2 instance size)
- `instances`: Number of EC2 instances or Fargate tasks (number, minimum 1)
- `requests`: Lambda requests per month (number)
- `database`: rds | dynamodb
- `dbsize`: t3_micro | t3_small | t3_medium | t3_large (RDS instance size)
- `storage`: Storage in GB (number)
- `traffic`: Monthly traffic in GB (number)
- `cdn`, `cache`, `monitoring`: true | false (CloudFront, ElastiCache, Enhanced Monitoring)
- `freeTier`: true | false
- `credits`: 0 | 200 | 1000 | 5000 | 25000 | 100000 | 200000 (Free Tier or AWS Activate credits)

Every parameter is optional. Missing values use the defaults of the selected workload profile; invalid or negative values are replaced with safe defaults.

### Embedding

Embed the calculator in your website:

```html
<iframe 
    src="https://your-calculator-url.com" 
    width="100%" 
    height="1200px"
    frameborder="0"
    style="border-radius: 12px;">
</iframe>
```

## Educational Use

### For Students
- Learn AWS service pricing structure
- Understand cloud cost optimization
- Explore different architecture patterns
- Practice cost-benefit analysis

### For Bootcamps
- Teaching cloud architecture fundamentals
- Demonstrating real-world cost considerations
- Comparing serverless vs traditional approaches
- Startup economics education

## Roadmap

### Phase 1: Core Features
- [x] Basic cost calculator
- [x] Workload profiles
- [x] Free tier calculation
- [x] Export to PDF/CSV

### Phase 2: Enhancements
- [ ] Real-time AWS Pricing API integration
- [ ] Multi-region pricing comparison
- [ ] Reserved Instance optimizer
- [ ] Savings Plans calculator
- [ ] Team collaboration features (requires backend)

### Phase 3: Advanced
- [ ] Historical cost tracking (requires database)
- [ ] Budget alerts and notifications
- [ ] Cost anomaly detection
- [ ] Architecture diagram generator
- [ ] Integration with AWS Cost Explorer

## Contributing

This is designed as a portfolio/learning project, but contributions are welcome!

### Adding Features
1. Fork and create feature branch
2. Test thoroughly across browsers
3. Update README with new features
4. Submit PR with clear description

### Reporting Issues
- Browser compatibility issues
- Pricing inaccuracies
- UI/UX improvements
- Feature requests

## License

MIT License - feel free to use, modify, and distribute.

## FAQ

**Q: Why a single HTML file?**
A: Maximum accessibility. No build process, nothing to install, works on any static host. Perfect for quick deployments and demonstrations.

**Q: How accurate are the estimates?**
A: Every figure is an estimate. Pricing is based on AWS rates for the US East (N. Virginia) region, last verified December 2026, with simplified usage assumptions. Real costs vary by region, usage patterns, and specific configurations. Always verify with AWS Pricing Calculator.

**Q: Can I use this for production planning?**
A: It's a good starting point, but for production, use AWS's official tools and consult with AWS Solutions Architects for complex deployments.

**Q: Does it work offline?**
A: Not as shipped. React, Babel, jsPDF and the fonts are loaded from CDNs, so the page needs internet access (or a browser cache that already holds them). The pricing data itself is embedded, so no API calls are made. You can download the external libraries and reference local copies for full offline functionality.

**Q: Can I customize the pricing data?**
A: Yes! The `PRICING` object at the top of the script is fully editable. Update it to match your negotiated rates or different regions, then update `PRICING_META` so the page shows the right region and date.

**Q: Why React without JSX compilation?**
A: Using Babel Standalone allows React development without build tools. Great for learning and rapid prototyping.

## Support

- Technical issues: Open a GitHub issue
- Feature requests: Start a discussion
- Questions: Check existing issues or ask in discussions

## Use Cases

### For Founders
- Pitch deck cost slides
- Investor discussions
- Budget planning
- Architecture decisions

### For Consultants
- Client proposals
- Architecture reviews
- Cost optimization audits
- Migration planning

### For Developers
- Portfolio project
- Learning AWS pricing
- Architecture education
- Interview preparation

---

**Built with precision engineering principles** | **Physics-informed modeling** | **Startup-focused**

Created by [Elias Dan Phiri] - Cloud & AI Automation Consultant
