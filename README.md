# Python Holidays Library - Complete Reference Card

## Installation

```bash
pip install holidays
```

## Basic Usage

### Importing

```python
import holidays
from holidays import country_holidays, list_supported_countries
```

### Creating Holiday Objects

#### Method 1: Direct Country Code

```python
us_holidays = holidays.US()
ca_holidays = holidays.Canada()
uk_holidays = holidays.UK()
```

#### Method 2: Using country_holidays()

```python
us_holidays = holidays.country_holidays('US')
ca_holidays = holidays.country_holidays('CA')
uk_holidays = holidays.country_holidays('UK')
```

#### Method 3: With Parameters

```python
# Specific year
us_2024 = holidays.US(years=2024)

# Multiple years
us_multi = holidays.US(years=[2023, 2024, 2025])

# Year range
us_range = holidays.US(years=range(2020, 2026))

# With state/province
ca_ontario = holidays.Canada(state='ON')
us_california = holidays.US(state='CA')
```

## Core Methods and Properties

### Essential Methods

|Method                   |Description                       |Example                              |
|-------------------------|----------------------------------|-------------------------------------|
|`get(date, default=None)`|Get holiday name for date         |`us_holidays.get('2024-07-04')`      |
|`pop(date, default=None)`|Remove and return holiday         |`us_holidays.pop('2024-07-04')`      |
|`update(other)`          |Merge with another holidays object|`us_holidays.update(ca_holidays)`    |
|`append(other)`          |Add holidays from another object  |`us_holidays.append(custom_holidays)`|

### Dictionary-like Operations

|Operation              |Description             |Example                                   |
|-----------------------|------------------------|------------------------------------------|
|`date in holidays`     |Check if date is holiday|`'2024-07-04' in us_holidays`             |
|`holidays[date]`       |Get holiday name        |`us_holidays['2024-07-04']`               |
|`holidays[date] = name`|Add custom holiday      |`us_holidays['2024-12-26'] = 'Boxing Day'`|
|`del holidays[date]`   |Remove holiday          |`del us_holidays['2024-07-04']`           |

### Iteration and Conversion

|Method    |Description          |Example                     |
|----------|---------------------|----------------------------|
|`keys()`  |Get all holiday dates|`list(us_holidays.keys())`  |
|`values()`|Get all holiday names|`list(us_holidays.values())`|
|`items()` |Get date-name pairs  |`list(us_holidays.items())` |

## Advanced Features

### Custom Holiday Classes

```python
from holidays import HolidayBase
from dateutil.easter import easter

class CustomHolidays(HolidayBase):
    def _populate(self, year):
        # Add custom holidays for the year
        self[f"{year}-01-15"] = "Custom Day"
        
        # Easter-based holiday
        easter_date = easter(year)
        self[easter_date] = "Easter Sunday"

custom = CustomHolidays(years=2024)
```

### Combining Holiday Objects

```python
# Merge multiple countries
combined = holidays.US() + holidays.Canada()

# Update existing object
us_holidays = holidays.US()
us_holidays.update(holidays.Canada())

# Append without duplicates
us_holidays.append(holidays.UK())
```

### Working with Different Date Formats

```python
from datetime import date, datetime

us_holidays = holidays.US(years=2024)

# String formats
us_holidays['2024-07-04']  # ISO format
us_holidays['July 4, 2024']  # Natural language
us_holidays['07/04/2024']  # US format

# Date objects
us_holidays[date(2024, 7, 4)]
us_holidays[datetime(2024, 7, 4)]

# Timestamp
import time
timestamp = time.mktime((2024, 7, 4, 0, 0, 0, 0, 0, 0))
```

## Supported Countries and Subdivisions

### Listing Available Countries

```python
# Get all supported countries
countries = holidays.list_supported_countries()
print(countries)  # Returns dict with codes and names

# Check if country is supported
if 'US' in countries:
    us_holidays = holidays.US()
```

### Common Countries with Subdivision Support

|Country       |Code|Common Subdivisions                       |
|--------------|----|------------------------------------------|
|United States |US  |AL, CA, FL, NY, TX, etc.                  |
|Canada        |CA  |ON, BC, QC, AB, etc.                      |
|Australia     |AU  |NSW, VIC, QLD, SA, etc.                   |
|Germany       |DE  |BW, BY, BE, BB, etc.                      |
|United Kingdom|UK  |England, Scotland, Wales, Northern Ireland|

### Using Subdivisions

```python
# US states
california = holidays.US(state='CA')
new_york = holidays.US(state='NY')

# Canadian provinces
ontario = holidays.Canada(prov='ON')
quebec = holidays.Canada(prov='QC')

# Australian states
nsw = holidays.Australia(state='NSW')
victoria = holidays.Australia(state='VIC')
```

## Practical Examples

### Example 1: Business Day Calculator

```python
import holidays
from datetime import date, timedelta

def is_business_day(check_date, country='US'):
    """Check if a date is a business day"""
    hol = holidays.country_holidays(country)
    
    # Check if weekend
    if check_date.weekday() >= 5:
        return False
    
    # Check if holiday
    if check_date in hol:
        return False
    
    return True

# Usage
today = date.today()
print(f"Is today a business day? {is_business_day(today)}")
```

### Example 2: Next Business Day Finder

```python
def next_business_day(start_date, country='US'):
    """Find the next business day"""
    hol = holidays.country_holidays(country)
    current_date = start_date + timedelta(days=1)
    
    while True:
        if current_date.weekday() < 5 and current_date not in hol:
            return current_date
        current_date += timedelta(days=1)

# Usage
next_biz_day = next_business_day(date.today())
print(f"Next business day: {next_biz_day}")
```

### Example 3: Holiday Report Generator

```python
def generate_holiday_report(year, country='US', state=None):
    """Generate a formatted holiday report"""
    hol = holidays.country_holidays(country, state=state, years=year)
    
    print(f"\n{country} Holidays for {year}")
    if state:
        print(f"State: {state}")
    print("-" * 40)
    
    for date_obj, name in sorted(hol.items()):
        weekday = date_obj.strftime('%A')
        formatted_date = date_obj.strftime('%B %d, %Y')
        print(f"{formatted_date} ({weekday}): {name}")

# Usage
generate_holiday_report(2024, 'US', 'CA')
```

### Example 4: Multi-Country Holiday Checker

```python
def check_global_holidays(check_date, countries=['US', 'CA', 'UK']):
    """Check holidays across multiple countries"""
    results = {}
    
    for country in countries:
        hol = holidays.country_holidays(country)
        if check_date in hol:
            results[country] = hol[check_date]
    
    return results

# Usage
from datetime import date
global_holidays = check_global_holidays(date(2024, 12, 25))
for country, holiday in global_holidays.items():
    print(f"{country}: {holiday}")
```

### Example 5: Working with Date Ranges

```python
def holidays_in_range(start_date, end_date, country='US'):
    """Get all holidays in a date range"""
    # Determine years needed
    years = list(range(start_date.year, end_date.year + 1))
    hol = holidays.country_holidays(country, years=years)
    
    # Filter holidays in range
    holidays_in_period = {}
    for holiday_date, name in hol.items():
        if start_date <= holiday_date <= end_date:
            holidays_in_period[holiday_date] = name
    
    return holidays_in_period

# Usage
from datetime import date
start = date(2024, 6, 1)
end = date(2024, 8, 31)
summer_holidays = holidays_in_range(start, end)
```

## Performance Tips

### Pre-populate Years

```python
# Good: Pre-populate multiple years at once
us_holidays = holidays.US(years=range(2020, 2030))

# Less efficient: Adding years one by one
us_holidays = holidays.US()
for year in range(2020, 2030):
    us_holidays._populate(year)
```

### Reuse Holiday Objects

```python
# Good: Create once, reuse
us_holidays = holidays.US(years=range(2020, 2030))

def is_holiday(check_date):
    return check_date in us_holidays

# Less efficient: Creating new object each time
def is_holiday_bad(check_date):
    return check_date in holidays.US()
```

## Common Patterns

### Holiday Aware Date Arithmetic

```python
def add_business_days(start_date, days_to_add, country='US'):
    """Add business days to a date"""
    hol = holidays.country_holidays(country)
    current_date = start_date
    days_added = 0
    
    while days_added < days_to_add:
        current_date += timedelta(days=1)
        if current_date.weekday() < 5 and current_date not in hol:
            days_added += 1
    
    return current_date
```

### Custom Holiday Combinations

```python
# Combine multiple regions
northeast_us = holidays.US(state='NY') + holidays.US(state='MA')

# Add custom holidays
company_holidays = holidays.US()
company_holidays['2024-12-24'] = 'Christmas Eve (Company Holiday)'
company_holidays['2024-12-31'] = 'New Year\'s Eve (Company Holiday)'
```

## Error Handling

```python
import holidays

try:
    # Handle unsupported countries
    hol = holidays.country_holidays('XX')  # Invalid country
except KeyError as e:
    print(f"Unsupported country: {e}")

try:
    # Handle invalid dates
    us_holidays = holidays.US()
    holiday_name = us_holidays['invalid-date']
except (KeyError, ValueError) as e:
    print(f"Invalid date or no holiday found: {e}")
```

## Version and Compatibility

```python
import holidays
print(f"Holidays library version: {holidays.__version__}")

# Check if specific country is supported
supported = holidays.list_supported_countries()
if 'US' in supported:
    print("US holidays are supported")
```