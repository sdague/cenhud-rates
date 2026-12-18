# Central Hudson Electric Rate History

This file documents the historical electricity rates for Central Hudson customers.

## How to Add New Rates

When new rates are published (typically monthly), you can add them in three ways:

### Option 1: Interactive Script (recommended)
```bash
make update-rates
```

Prompts for the effective date and charges (delivery and customer charges
default to the previous values), then updates `prices.json`, this file, and
the `[Unreleased]` section of `CHANGELOG.md`.

### Option 2: Manual Update
Edit `custom_components/central_hudson/data/prices.json` and add a new entry to the `rates` array:

```json
{
  "effective_date": "YYYY-MM-DD",
  "last_updated": "YYYY-MM-DDTHH:MM:SS-05:00",
  "standard": {
    "supply_charge": 0.xxxxx,
    "delivery_charge": 0.xxxxx,
    "total_per_kwh": 0.xxxxx,
    "description": "Standard residential rate (supply + delivery)"
  },
  "time_of_use": {
    "on_peak": {
      "supply_charge": 0.xxxxx,
      "delivery_charge": 0.xxxxx,
      "total_per_kwh": 0.xxxxx,
      "description": "Time-of-Use on-peak rate (supply + delivery)"
    },
    "off_peak": {
      "supply_charge": 0.xxxxx,
      "delivery_charge": 0.xxxxx,
      "total_per_kwh": 0.xxxxx,
      "description": "Time-of-Use off-peak rate (supply + delivery)"
    }
  }
}
```

The integration will automatically use the most recent rate based on `effective_date`.

### Option 3: Run Scraper
```bash
cd scraper
python fetch_prices.py
```

The scraper will attempt to fetch rates from the Central Hudson website and append them to the historical data.

## Rate History

### December 2026 (Effective: 2026-12-11)

**Supply Charges:**
- Standard: $0.09859/kWh
- On-Peak: $0.11924/kWh
- Off-Peak: $0.05188/kWh

**Delivery Charges:**
- Standard: $0.14554/kWh
- On-Peak: $0.15516/kWh
- Off-Peak: $0.13417/kWh

**Total Rates (Supply + Delivery):**
- Standard: $0.24413/kWh
- On-Peak: $0.27440/kWh
- Off-Peak: $0.18605/kWh

**Customer Charge:** $22.50/month

---

### November 2026 (Effective: 2026-11-11)

**Supply Charges:**
- Standard: $0.08086/kWh
- On-Peak: $0.11797/kWh
- Off-Peak: $0.05624/kWh

**Delivery Charges:**
- Standard: $0.14554/kWh
- On-Peak: $0.15516/kWh
- Off-Peak: $0.13417/kWh

**Total Rates (Supply + Delivery):**
- Standard: $0.22640/kWh
- On-Peak: $0.27313/kWh
- Off-Peak: $0.19041/kWh

**Customer Charge:** $22.50/month

---

### October 2026 (Effective: 2026-10-12)

**Supply Charges:**
- Standard: $0.12078/kWh
- On-Peak: $0.11920/kWh
- Off-Peak: $0.05466/kWh

**Delivery Charges:**
- Standard: $0.14554/kWh
- On-Peak: $0.15516/kWh
- Off-Peak: $0.13417/kWh

**Total Rates (Supply + Delivery):**
- Standard: $0.26632/kWh
- On-Peak: $0.27436/kWh
- Off-Peak: $0.18883/kWh

**Customer Charge:** $22.50/month

---

### September 2026 (Effective: 2026-09-11)

**Supply Charges:**
- Standard: $0.12116/kWh
- On-Peak: $0.13809/kWh
- Off-Peak: $0.06598/kWh

**Delivery Charges:**
- Standard: $0.14554/kWh
- On-Peak: $0.15516/kWh
- Off-Peak: $0.13417/kWh

**Total Rates (Supply + Delivery):**
- Standard: $0.26670/kWh
- On-Peak: $0.29325/kWh
- Off-Peak: $0.20015/kWh

**Customer Charge:** $22.50/month

---

### September 2026 (Effective: 2026-09-01)

**Supply Charges:**
- Standard: $0.13778/kWh
- On-Peak: $0.21762/kWh
- Off-Peak: $0.08732/kWh

**Delivery Charges:**
- Standard: $0.14554/kWh
- On-Peak: $0.15516/kWh
- Off-Peak: $0.13417/kWh

**Total Rates (Supply + Delivery):**
- Standard: $0.28332/kWh
- On-Peak: $0.37278/kWh
- Off-Peak: $0.22149/kWh

**Customer Charge:** $22.50/month

---

### February 2026 (Effective: 2026-02-11)

**Supply Charges:**
- Standard: $0.14849/kWh
- On-Peak: $0.27466/kWh
- Off-Peak: $0.21981/kWh

**Delivery Charges:**
- Standard: $0.13860/kWh
- On-Peak: $0.14732/kWh
- Off-Peak: $0.12739/kWh

**Total Rates (Supply + Delivery):**
- Standard: $0.28709/kWh
- On-Peak: $0.42198/kWh
- Off-Peak: $0.34720/kWh

**Customer Charge:** $22.50/month

---

## Notes

- Rates are sorted by effective date (most recent first) in the JSON file
- The integration always uses the most recent rate
- Historical data is preserved for record-keeping
- Customer charge is stored at the top level as it typically doesn't change monthly