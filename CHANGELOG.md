# AWS Cost Calculator - Changelog

## Version 1.4 - 2026-12-08

### Pricing Verification Release

**Problem Solved:** Some hardcoded rates no longer matched AWS, and the Free Tier logic still applied 12-month offers that AWS stopped giving to new accounts in July 2025.

**Solution:** Every rate used in the estimate was checked against the AWS Price List files for US East (N. Virginia) and corrected where it differed. The Free Tier now applies always-free allowances only.

### Fixed
- **DynamoDB** - On-demand requests were priced at twice the current rate. Now $0.625 per million writes and $0.125 per million reads
- **RDS** - Instance prices were about 20% above the MySQL Single-AZ list price. They are now the hourly rate multiplied by 730 hours, and 20 GB of gp3 storage ($0.115 per GB-month) is added to the database cost
- **EC2 and ElastiCache** - Rounded monthly figures replaced by the hourly rate multiplied by 730 hours
- **Free Tier** - The 750 EC2 hours, 750 RDS hours and 5 GB of S3 are no longer applied, because those 12-month offers were only for accounts created before July 15, 2025. Lambda, DynamoDB storage and CloudFront allowances stay, labelled as always free
- **Reserved Scenarios** - The RDS discount applies to the instance price only, not to database storage
- **Credits** - The tier names shown beside the AWS Activate amounts did not match the programme. The selector now lists the $200 Free Tier credits for new accounts, Activate Founders and Activate Portfolio amounts

### Changed
- **Accuracy Wording** - The "±10-15%" claim was removed. The page now says the figures are list-price estimates built on the usage assumptions shown
- **Pricing Notes** - Statements about how often AWS changes prices were replaced with advice to check current prices before committing to a budget
- **Documentation** - README lists every rate used and where it was checked

### Unchanged After Checking
- Lambda, Fargate, S3, CloudFront, data transfer out, Application Load Balancer and SES rates already matched the price lists

---

## Version 1.3 - 2026-12-08

### Correctness and Robustness Release

**Problem Solved:** Several figures on the page did not agree with each other. Free tier savings were reported but not always applied, the total was not the sum of the rows shown, discounts were applied to services they do not cover, and negative inputs produced negative costs.

**Solution:** The calculation engine was separated from the UI as pure functions, tested with known inputs, and corrected. No AWS list price was changed.

### Fixed
- **Totals** - Each category is shown at list price, followed by one Free Tier Savings line and the total. Amounts are rounded to cents per row, so the rows always add up to the total on the page, in the PDF and in the CSV
- **CloudFront Free Tier** - The saving was listed but never subtracted, and the 1 TB allowance was treated as per year instead of per month
- **DynamoDB Free Tier** - A flat $12.50 saving was listed regardless of usage and never subtracted. The 25 GB storage allowance is now applied to the table storage cost and capped at that cost
- **S3 Free Tier** - The first 5 GB is now free at any size (previously 5 GB was free but 6 GB was charged in full)
- **EC2 Free Tier** - 750 t3.micro hours are now credited at any instance count (previously only when exactly one instance was selected)
- **Load Balancer Rate** - The ALB constants were named hourly but held monthly amounts, one based on 720 hours and one on 730. They are now true hourly rates multiplied by 730 hours, like every other hourly rate
- **Scenario Comparison** - Reserved discounts now apply to EC2 and RDS instance costs and Spot discounts to EC2 compute, instead of to the whole bill including storage, data transfer and serverless usage
- **Growth Projections** - The economies-of-scale factor is now a power law on growth (exponent 0.85) instead of a flat 15% discount, which had made the Month 1 projection cheaper than the current month. The projection now scales the cost before the free tier and subtracts the fixed free tier saving for every month, instead of scaling the saving along with usage
- **Input Validation** - Negative, empty and non-numeric values can no longer produce negative costs. Numeric fields are whole numbers within a fixed range, and the instance count has a minimum of 1
- **Workload Profiles** - Selecting a profile now starts from the same defaults every time, so the result no longer depends on which profile was selected before (ElastiCache used to stay on after leaving E-Commerce or SaaS)
- **Shareable URLs** - The link now carries the full configuration and is read when the page loads. Previously the link was generated but ignored on load. Copying falls back to a prompt when the clipboard is unavailable
- **Header Link** - "View Current AWS Prices" now opens the Pricing Sources tab
- **Fargate** - The number of tasks was used in the calculation but could not be seen or changed. It now has its own field
- **PDF Export** - Shows a message instead of failing when the jsPDF library has not loaded, and states the pricing region, date and that figures are estimates
- **Instance Labels** - t3.micro and db.t3.micro are listed with 2 vCPU
- **Footer** - "Enhanced monitoring" was listed as not included although the calculator has an Enhanced Monitoring option
- **Mobile Layout** - The tab bar wraps instead of pushing the page wider than the screen

### Changed
- **Single Source File** - `index.html` is the application. `aws-cost-calculator.html` is now a redirect to it that keeps the query string, so older links still work
- **Currency Formatting** - All amounts use the same format with thousands separators and two decimals
- **Pricing Metadata** - Region and last-verified date come from one `PRICING_META` constant instead of being typed in four places
- **Modeling Assumptions** - Usage assumptions (Lambda duration and memory, Fargate task size, DynamoDB requests per user, load balancer usage, emails per user, growth rate, discounts) are named in one `ASSUMPTIONS` object
- **Dependencies** - Removed the unused Chart.js script, pinned Babel Standalone to major version 7, switched to the React 18 root API
- **Analytics Script** - Only requested when the page is served from a real host, so opening the file locally no longer logs a failed request
- **Accessibility** - Every form control has an associated label, workload cards work from the keyboard, focus is visible, and the page has an icon and a fallback message when scripts cannot load
- **Documentation** - README file names, technical stack, formulas, export contents, URL parameters and offline notes now match the code

---

## Version 1.2 - December 2025

### Major Update: Future-Proof Pricing

**Problem Solved:** Hardcoded pricing becomes outdated. Someone viewing this calculator in 2027 would get inaccurate estimates.

**Solution:** Added comprehensive pricing verification system.

### Added
- **Pricing Sources Tab** - New dedicated tab with direct links to all official AWS pricing pages
  - EC2, Lambda, RDS, DynamoDB, S3, CloudFront, ElastiCache, SES pricing
  - Links to AWS Pricing Calculator
  - Links to AWS Free Tier details
- **Pricing Freshness Warning** - Prominent notice showing when pricing was last verified
- **Verification Guide** - Step-by-step instructions on how to check current AWS pricing
- **Pricing Change Frequency Info** - Educational content about how often AWS updates prices

### Enhanced
- **Header Notice** - Now links to Pricing Sources tab instead of external calculator
- **Navigation** - Added 5th tab for "Pricing Sources"
- **Footer Timestamp** - Updated to December 2025
- **Documentation** - README now explains hybrid pricing approach

### Benefits
- Calculator remains useful in 2027+ with verification links
- Users can instantly check if prices have changed
- No backend required - maintains pure static architecture
- Educational - teaches users about AWS pricing structure

---

## Version 1.1 - December 2024

### Added
- **Pricing Data Timestamp** - Header now displays "Pricing Data Last Updated: January 2025"
- **Regional Indicator** - Clear indication that pricing is for US East (N. Virginia)
- **Accuracy Notice** - Prominent note about ±10-15% estimate accuracy
- **Comprehensive Footer** - Detailed breakdown of what's included/excluded in estimates

### Enhanced
- **Header Pricing Info** - Added inline notice with link to AWS Pricing Calculator
- **Footer Information** - Expanded footer with:
  - What's included in estimates (✓)
  - Estimate accuracy range (⚡)
  - What's not included (✗)
  - Regional variance information
  - Production planning disclaimer

### Improved Transparency
- Users now immediately see when pricing data was last updated
- Clear expectations about estimate accuracy
- Links to official AWS Pricing Calculator for verification
- Explicit list of costs not included (Multi-AZ, NAT Gateway, etc.)

---

## Version 1.0 - December 2024

### Initial Release
- 6 workload profiles (Web App, Mobile Backend, SaaS, ML/AI, E-Commerce, Data Analytics)
- Comprehensive AWS service coverage (EC2, Lambda, Fargate, RDS, DynamoDB, S3, CloudFront)
- Free Tier tracking and calculations
- AWS Activate credits integration ($1K-$100K)
- Growth projections (1, 6, 12 months)
- Scenario comparison (On-Demand, Reserved 1yr/3yr, Spot)
- Context-aware optimization tips
- PDF export functionality
- CSV export functionality
- Shareable URLs via query parameters
- Responsive mobile design
- Dark terminal-inspired theme
- Physics-informed cost scaling model

---

## Pricing Data Sources

All pricing based on publicly available AWS pricing pages, last verified December 2025 (the date shown on the page):
- EC2 On-Demand Pricing: https://aws.amazon.com/ec2/pricing/on-demand/
- Lambda Pricing: https://aws.amazon.com/lambda/pricing/
- Fargate Pricing: https://aws.amazon.com/fargate/pricing/
- RDS Pricing: https://aws.amazon.com/rds/pricing/
- S3 Pricing: https://aws.amazon.com/s3/pricing/
- DynamoDB Pricing: https://aws.amazon.com/dynamodb/pricing/
- CloudFront Pricing: https://aws.amazon.com/cloudfront/pricing/
- Elastic Load Balancing Pricing: https://aws.amazon.com/elasticloadbalancing/pricing/
- ElastiCache Pricing: https://aws.amazon.com/elasticache/pricing/
- SES Pricing: https://aws.amazon.com/ses/pricing/

**Region:** US East (N. Virginia) - us-east-1

---

## Known Limitations

1. **Regional Pricing** - Only US East (N. Virginia) pricing included
2. **Multi-AZ Not Included** - RDS Multi-AZ deployments cost ~2x (not calculated)
3. **Data Transfer Simplified** - Tiered pricing not fully modeled
4. **Storage Costs** - EBS volumes for EC2 not separately itemized
5. **Network Costs** - NAT Gateway, VPC, Transit Gateway not included
6. **Support Plans** - Developer, Business, Enterprise support not included
7. **Reserved Instance Savings** - Estimates based on typical savings percentages
8. **Usage Assumptions** - Lambda, Fargate, DynamoDB, load balancer and email usage are derived from fixed assumptions (see the `ASSUMPTIONS` object)
9. **Free Tier Coverage** - Only the EC2, Lambda, RDS, DynamoDB storage, S3 storage and CloudFront allowances are applied

---

## Future Enhancements

### Planned (not yet implemented)
- [ ] Region selector with pricing multipliers
- [ ] Multi-AZ toggle for RDS
- [ ] Storage cost breakdown (separate EBS/RDS storage)
- [ ] Data transfer tier calculator
- [ ] Support plan cost estimator

### Planned for v2.0
- [ ] Real-time AWS Pricing API integration
- [ ] Historical pricing trends
- [ ] Team collaboration features (requires backend)
- [ ] Saved configurations (requires backend)
- [ ] Cost alerts and budgets
- [ ] Architecture diagram generator

### Under Consideration
- [ ] Azure/GCP comparison mode
- [ ] FinOps best practices guide
- [ ] Integration with AWS Cost Explorer
- [ ] Terraform cost estimation from IaC files
- [ ] Well-Architected Framework cost checks

---

## Maintenance Schedule

- **Quarterly**: Review and update AWS pricing data
- **Monthly**: Monitor AWS pricing changes and announcements
- **As Needed**: Update when AWS introduces new instance types or services

---

## Contributing

Found outdated pricing? Want to add a feature? 

1. Check the pricing sources above for current AWS rates
2. Update the `PRICING` object in the JavaScript
3. Update `PRICING_META` (region and last verified date); it feeds the header, Pricing Sources tab, footer and PDF export
4. Test calculations with known scenarios
5. Submit PR with detailed changes

---

## Version History

| Version | Date | Key Changes |
|---------|------|-------------|
| 1.4 | 2026-12-08 | Rates checked against the AWS Price List files, DynamoDB and RDS corrected, Free Tier limited to always-free allowances |
| 1.3 | 2026-12-08 | Calculation, free tier, input validation and share link fixes |
| 1.2 | Dec 2025 | Added Pricing Sources tab and verification links |
| 1.1 | Dec 2025 | Added pricing transparency features |
| 1.0 | Dec 2025 | Initial public release |

---

## Support

Questions about pricing accuracy?
- Verify with [AWS Pricing Calculator](https://calculator.aws/)
- Check [AWS Pricing Documentation](https://aws.amazon.com/pricing/)
- Contact AWS Solutions Architects for production planning

---

**Disclaimer:** This calculator is provided as-is for informational purposes. Pricing data is subject to change without notice. Always verify costs with official AWS sources before making purchasing decisions.
