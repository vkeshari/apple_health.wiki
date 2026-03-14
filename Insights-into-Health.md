
# Data

## Data Measurement

All data analyzed here was collected on my Apple Watch while I wore it:
* **All-day long**,
* **Every day**, and
* **For 5 years straight**.

> Of course I took it off during some activities like showering (when it also charged), but I put it immediately back on every time.

> [!IMPORTANT]
> The Apple Watch is not a scientific instrument, but it is the best consumer device for fitness tracking that has been available on the market since 2020. Since it is impossible to wear lab equipment or a chest strap for 5 years straight, it is the best possible source of long-term fitness data.
>
> To keep measurements as accurate as possible, I have taken the following precautions:
>
> * I have measured and updated my weight in the Apple Health app every morning (except when a weight scale wasn't available).
>   * This keeps calorie burn and `VO2 Max` estimates consistent with changes in my weight.
> * I have gone on at least one outdoor walk longer than 1 km every day.
>   * This calibrates sensors to measure arm-swing, stride-length and walking speed correctly.
>   * As steady-state exercise, this also calibrates baseline heart rate.
> * I have recorded every workout, including every time I went on a non-trivial walk.
>   * This allows readings of second-by-second changes to heart-rate during exercise (Apple Watch only makes periodic background readings by default).
> * I have worn it in the same place on my wrist on my left arm every time.
>   * This keeps estimated measurements outside of exercise consistent such as steps taken and distance walked.
>   * This also keeps the signal-to-noise ratio high by measuring blood in the same blood vessels every time.
>
> To the best of my understanding, this is the most I could have possibly done to get the most accurate measurements while also continuing to live a normal life working as a Software Engineer.

## Data Extraction

All data was exported from the Apple Health app on my iPhone and extracted from the resulting `export.xml` file.

### Time Range

The data analysed in this report is from the following time period: `2021-01-01` to `2025-12-31` (exactly 5 years).

The result is `1826` days of data, which translates to any of:
* `261` Weeks
* `60` Months
* `20` Quarters
* `5` Years

> [!NOTE]
>
> During this time, I have lived in and travelled to many timezones including daylight savings time changes. Since the Apple Health app exports all historical data only in one timezone, I have adjusted the timestamps of each measurement to match the "rough" timezone that I was mostly in during each time period.
>
> **Timezone adjustments:**
> * Time spent in **USA**: Pacific Daylight Time (PDT): `UTC -0700`
> * Time spent in **Europe**: British Summer Time (BST): `UTC +0100`
> * Time spent in **South Asia**: Indian Standard Time (IST): `UTC +0530`
> * Time spent in **East and South East Asia**: China Standard Time (CST): `UTC +0800`
>
> As a result, there are small deviations in measurements of daily totals. However, these do not affect long-term aggregate analysis that this report focuses on.

### Data Types

There are two types of metrics available from the exported Apple Health data:
* **Additive Measures**: This is data that can be counted and summed over periods of time.
* **Non-Additive Measures**: This is data that is sampled at points in time, and cannot be "counted".

#### Additive Measures (count-type data)

We will look at the following metrics in this report:
* `ActiveEnergyBurned`: Number of calories burned through activity.
* `AppleExerciseTime`: Number of minutes spent exercising.
* `AppleStandTime`: Number of minutes spent standing.
* `DistanceWalkingRunning`: Distance in km walked or run.
* `FlightsClimbed`: Number of floors climbed.
* `StepCount`: Number of steps taken.
* `TimeInDaylight`: Number of minutes spent in daylight.

Additive Measures can be counted and summed over longer periods of time to get totals.

> For example: The total distance walked in a day is simply the sum of distances walked in each hour.

#### Non-Additive Measures (series-type data)

We won't do much analysis of this type of data, but here are some examples of metrics available:
* `HeartRate`: Measured heart rate at a point in time.
* `RestingHeartRate`: Measured heart rate at a point in time when at rest.
* `RespiratoryRate`: Breathing rate measured at a point in time.
* `StairAscentSpeed`: Speed going up the stairs measured at a point in time.
* `WalkingAsymmetryPercentage`: Walking assymmetry measured at a point in time.

Non-additive measures are point measurements at specific times. Therefore, we cannot sum them and must use other measures to aggregate them.

> For example: If we take 100 heart rate measurements in an hour, we cannot just add them up to get the hourly value.

### Data Aggregation

Much of our analysis will be on data over long periods of time.

For consistency, each data type is first normalized into Daily Values.

* For **Additive Measures**, the Daily Value is the sum of all values in that day.
* For **Non-additive measures**:
  * First, we take the median value (one point measurement) from each hour to get hourly values for that hour (if data is available).
  * Next, we take the average of all available hourly values in a day to get the Daily Value for that day.

**Daily Values will form the basis of all our analysis.**

---
