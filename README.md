# Data Quality Assessment Project

## Overview

This project demonstrates systematic evaluation of data quality by analyzing 
real-world datasets for common data quality issues.

## Skills Demonstrated

✓ Data quality assessment
✓ Issue identification and categorization
✓ Reporting and documentation
✓ Attention to detail

## Datasets Analyzed

### Dataset 1: E-commerce Customer Data

**Issues Found:**
- 12 records with missing email addresses
- 5 duplicate customer entries (same email, different names)
- 3 invalid date formats (mix of MM/DD/YYYY and DD/MM/YYYY)
- 8 phone numbers with inconsistent formatting
- 2 entries with negative purchase amounts

**Quality Score:** 87/100

**Severity:** Medium

---

### Dataset 2: Product Inventory Data

**Issues Found:**
- 4 products with blank descriptions
- 7 price entries with extra spaces causing formatting errors
- 1 negative stock quantity (-5 units)
- 3 category names with inconsistent capitalization
- 15 SKU numbers in wrong format

**Quality Score:** 82/100

**Severity:** Medium-High

---

## Quality Assessment Methodology

### Categories Checked:
1. **Completeness** - Missing values
2. **Consistency** - Format/naming consistency
3. **Uniqueness** - Duplicate entries
4. **Validity** - Valid values/ranges
5. **Timeliness** - Data freshness issues

### Scoring System:
- 90-100: Excellent (minimal issues)
- 75-89: Good (manageable issues)
- 60-74: Fair (significant issues requiring attention)
- Below 60: Poor (major data quality problems)

## Recommendations

1. **Implement validation rules** - Prevent invalid data entry
2. **Regular data cleansing** - Scheduled quality checks
3. **Duplicate detection** - Identify and merge duplicate records
4. **Standardization** - Enforce consistent formatting
5. **Data documentation** - Clear requirements for each field

## Tools Used
- Google Sheets
- Manual analysis
- Documentation

## Results Summary

| Dataset | Issues Found | Quality Score | Status |
|---------|-------------|---------------|--------|
| Customer Data | 30 | 87/100 | Actionable |
| Inventory Data | 30 | 82/100 | Needs Attention |

---

## How This Demonstrates Readiness

This project shows:
- Ability to identify data quality issues
- Systematic evaluation methodology
- Attention to detail
- Documentation and reporting skills
- Actionable recommendation
