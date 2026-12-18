# Daily Python Practice with ChatGPT, Claude, Meta AI (WhatsApp) 18th December 2026

<p><b>Python Exercise: Groundwater Quality Monitoring</b></p>
<p>This time we'll practise functions, nested dictionaries, multiple conditions and counters.</p>

```Python
wells = {
    "Well_A": {
        "nitrate": [25, 30, 28, 32],
        "ph": [7.1, 7.3, 7.0, 7.2]
    },
    "Well_B": {
        "nitrate": [55, 60, 58, 62],
        "ph": [6.5, 6.7, 6.6, 6.8]
    },
    "Well_C": {
        "nitrate": [15, 18, 20, 17],
        "ph": [7.4, 7.5, 7.3, 7.4]
    },
    "Well_D": {
        "nitrate": [42, 45, 48, 44],
        "ph": [6.8, 7.0, 6.9, 6.7]
    },
    "Well_E": {
        "nitrate": [65, 70, 68, 72],
        "ph": [6.2, 6.4, 6.3, 6.5]
    }
}
```

<p><b>Your tasks</b></p>
<p>Create a function named<code>groundwater_analysis(wells)</code>.</p>
<p><b>1. Calculate for every well:</b></p>
<ul>
  <li>Average nitrate concentration.</li>
  <li>Average pH.</li>
</ul>

<p><b>2. Classify water quality:</b></p>
<p>Use these exercise-specific classification rules:</p>
<ul>
  <li>Critical: Average nitrate >= 50 AND average pH < 6.5</li>
  <li>Moderate: Average nitrate >= 40 OR average pH < 7.0</li>
  <li>Normal: Otherwise.</li>
</ul>

<p>Use <code>if / elif / else </code>so Critical takes priority</p>

<p><b>3. Create a report dictionary</b></p>
<p>Each well should contain:</p>
<ul>
  <li>Average nitrate</li>
  <li>Average pH</li>
  <li>Water quality status</li>
</ul>

<p><b>4. Calculate statistics:</b></p>
<ul>
  <li>Number of Critical wells.</li>
  <li>Number of Moderate wells.</li>
  <li>Number of Normal wells.</li>
  <li>Highest average nitrate concentration and its corresponding well.</li>
</ul>

<p><b>Architecture Reminder</b></p>

```
BEFORE LOOP
    Initialise counters
    Initialise highest-value trackers
    Create report dictionary

INSIDE LOOP
    Calculate averages
    Apply classification
    Update counters
    Track highest nitrate
    Update report

AFTER LOOP
    Create statistics dictionary
    Return report and statistics
```

# Script (Code)
```Python
wells = {
    "Well_A": {
        "nitrate": [25, 30, 28, 32],
        "ph": [7.1, 7.3, 7.0, 7.2]
    },
    "Well_B": {
        "nitrate": [55, 60, 58, 62],
        "ph": [6.5, 6.7, 6.6, 6.8]
    },
    "Well_C": {
        "nitrate": [15, 18, 20, 17],
        "ph": [7.4, 7.5, 7.3, 7.4]
    },
    "Well_D": {
        "nitrate": [42, 45, 48, 44],
        "ph": [6.8, 7.0, 6.9, 6.7]
    },
    "Well_E": {
        "nitrate": [65, 70, 68, 72],
        "ph": [6.2, 6.4, 6.3, 6.5]
    }
}
def myfunction (wells):
    count_critical = 0
    count_moderate = 0
    count_normal = 0
    highest_average_nitrate_concentration = None
    highest_average_nitrate_well = None
    results = {}
    statistics = {}
    final = {}
    for well, data in wells.items():
        average_nitrate = sum(data["nitrate"]) / len(data["nitrate"])
        if highest_average_nitrate_concentration is None or average_nitrate > highest_average_nitrate_concentration:
            highest_average_nitrate_concentration = average_nitrate
            highest_average_nitrate_well = well
        average_ph = sum(data["ph"]) / len(data["ph"])
        if average_nitrate >= 50 and average_ph < 6.5:
            count_critical += 1
            status = "Critical"
        elif average_nitrate >= 40 or average_ph < 7.0:
            count_moderate += 1
            status = "Moderate"
        else:
            count_normal += 1
            status = "Normal"
        
        results[well] = {"Average Nitrate":average_nitrate,
                         "Average pH":average_ph,
                         "Water Quality Status":status}
    statistics = {"No. of Critical Wells":count_critical,
                  "No. of Moderate Wells":count_moderate,
                  "No. of Normal Wells":count_normal}

    final = {"Highest Average Nitrate Well":highest_average_nitrate_well,
             "Highest Average Nitrate Concentration":highest_average_nitrate_concentration}
    return results, statistics, final
print(myfunction(wells))
```

# Script (Solution)
```
({'Well_A': {'Average Nitrate': 28.75, 'Average pH': 7.15, 'Water Quality Status': 'Normal'}, 'Well_B': {'Average Nitrate': 58.75, 'Average pH': 6.65, 'Water Quality Status': 'Critical'}, 'Well_C': {'Average Nitrate': 17.5, 'Average pH': 7.4, 'Water Quality Status': 'Normal'}, 'Well_D': {'Average Nitrate': 44.75, 'Average pH': 6.85, 'Water Quality Status': 'Moderate'}, 'Well_E': {'Average Nitrate': 68.75, 'Average pH': 6.35, 'Water Quality Status': 'Critical'}}, {'No. of Critical Wells': 2, 'No. of Moderate Wells': 1, 'No. of Normal Wells': 2}, {'Highest Average Nitrate Well': 'Well_E', 'Highest Average Nitrate Concentration': 68.75})
PS C:\Users\hp\Downloads\sql_practice(0)> 
```
