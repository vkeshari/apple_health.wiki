
# Data

## Data Measurement

All data analyzed here was collected on my Apple Watch while I wore it:
* **All day long**,
* **Every day**, and
* **For 5 years straight**.

> Of course, I took it off during some activities like showering (when it also charged), but I put it  back on immediately every time.

> I should add that I also closed my rings every day, which makes it a 5 year long unbroken streak.

> [!IMPORTANT]
> The Apple Watch is not a scientific instrument, but it is the best consumer device for fitness tracking that has been available on the market since 2020. Since it is impossible to wear lab equipment or a chest strap for 5 years straight, it is the best possible source of long-term fitness data.
>
> To keep measurements as accurate as possible, I have taken the following precautions:
>
> * I have measured and updated my weight in the Apple Health app every morning (except when a weight scale wasn't available).
>   * This keeps calorie burn and `VO2 Max` estimates consistent with changes in my weight.
> * I have gone on at least one outdoor walk longer than `1 km` every day.
>   * This calibrates sensors to measure arm-swing, stride-length and walking speed correctly.
>   * As steady-state exercise, this also calibrates baseline heart rate.
> * I have recorded every workout, including every time I went on a non-trivial walk.
>   * This allows readings of second-by-second changes to heart-rate during exercise (Apple Watch only makes periodic background readings by default).
> * I have worn it in the same place on my wrist on my left arm every time.
>   * This keeps estimated measurements outside of exercise consistent such as steps taken and distance walked.
>   * This also keeps the signal-to-noise ratio high by measuring blood in the same blood vessels every time.
>
> To the best of my understanding, this is the most I could have possibly done to get the most accurate measurements while also continuing to live a normal life working as a Software Engineer.
>
> Note that during this time, Apple released several software updates for the device, some of which may have changed the way sensor data is calibrated or interpreted. There is nothing I could have done about it. Additionally, I had to factory-reset my watch 3 times during this 5 year period to pair it with new phones, which may have caused similar inconsistencies. However, the precautions taken above would have reduced the temporary impact of these changes (if any) as much as possible.

## Data Extraction

All data was exported from the Apple Health app on my iPhone and extracted from the resulting `export.xml` file.

> [!NOTE]
>
> This library can be used "as-is" with your own `export.xml` file, and all parameters are available in a well-structured `params.py` file. I encourage you to analyze your own fitness data for personal insights on your health.

### Time Range

The data analyzed in this report is from the following time period: `2021-01-01` to `2025-12-31` (exactly 5 years).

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
> * Time spent in **USA**: adjusted to **Pacific Daylight Time (PDT)**: `UTC -0700`
> * Time spent in **Europe**: adjusted to **British Summer Time (BST)**: `UTC +0100`
> * Time spent in **South Asia**: adjusted to **Indian Standard Time (IST)**: `UTC +0530`
> * Time spent in **East and South East Asia**: adjusted to **China Standard Time (CST)**: `UTC +0800`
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
* `DistanceWalkingRunning`: Distance in `km` walked or run.
* `FlightsClimbed`: Number of floors climbed.
* `StepCount`: Number of steps taken.

Additive Measures can be counted and summed over longer periods of time to get totals.

> For example: The total distance walked in a day is simply the sum of distances walked in each hour.

#### Non-Additive Measures (series-type data)

We won't do much analysis of this type of data, but here are some examples of metrics available:
* `HeartRate`: Measured heart rate at a point in time.
* `HeartRateRecoveryOneMinute`: Measured reduction in heart rate for one minute after intense exercise.
* `RestingHeartRate`: Measured heart rate at a point in time when at rest.
* `RespiratoryRate`: Breathing rate measured at a point in time (during sleep).
* `StairAscentSpeed`: Speed going up the stairs measured at a point in time in `m/s`.
* `StairDescentSpeed`: Speed going down the stairs measured at a point in time in `m/s`.
* `WalkingAsymmetryPercentage`: Walking asymmetry measured at a point in time.
* `WalkingSpeed`: Walking Speed in `km/h` measure at a point in time.

Non-additive measures are point measurements at specific times. Therefore, we cannot sum them and must use other measures to aggregate them.

> For example: If we take 100 heart rate measurements in an hour, we cannot just add them up to get the hourly value.

### Data Aggregation

Much of our analysis will be on data over long periods of time.

For consistency, each data type is first normalized into **Daily Values**.

* For **Additive Measures**, the Daily Value is the sum of all values in that day.
* For **Non-additive Measures**:
  * First, we take the average value for each hour in the day (if data is available).
  * Next, we take the median of all available average hourly values in the day to get the Daily Value.
    > This filters out irregularities from hours involving sleep or exercise.

**Daily Values will form the basis of all our analysis.**

Let's begin by looking at how daily values of key health metrics have changed over time during these 5 years.

---

# Metrics Over Time: Non-additive Measures

For non-additive measures (series-type data), we will use a line graph.

<details><summary> About these Line Graphs </summary><br>

  Line Graphs show changes in series-type data over time.
  * On the horizontal axis is **Time**, starting in `2021-Jan` and ending in `2025-Dec`.
  * On the vertical axis is the relevant metric.

  The following data is shown:
  * Each daily value is shown as a light grey circle.
  * Monthly averages are shown as a solid blue line.
  * Quarterly averages are shown as large solid blue circles.
  * The range of the middle 80% of all daily values in each quarter is shown as a light blue bar for that quarter.

</details>

> A reminder that each data point in these graphs is a daily median of hourly averages.

## Walking

<details><summary> Walking Speed </summary><br>
  <img src="images/line/WalkingSpeed_20210101_20260101.png" width = "100%">
</details>

<details><summary> Walking Asymmetry </summary><br>
  <img src="images/line/WalkingAsymmetryPercentage_20210101_20260101.png" width = "100%">
</details>

### Observations

* Average Walking Speed has remained more or less consistent at `4.0 - 4.5 km/h`.
  * A small dip at the beginning of 2024 is when I moved to **Bengaluru, India**.
    > Bengaluru is the least walking-friendly place I have lived in during the last 5 years, and it took a while to find the right lifestyle to pick up speed again.
* Average Walking Symmetry shows a much more interesting trend:
  * When I started my fitness journey, it was as high as 20%.
  * It took two and a half years of daily exercise and mobility to gradually bring this down to less than 5%, where it has stayed since then.
    > A humble reminder that building fitness takes **patience and consistency**. I essentially re-programmed my gait during this period by walking 1km+ every day.

## Stairs

<details><summary> Stair Descent Speed </summary><br>
  <img src="images/line/StairDescentSpeed_20210101_20260101.png" width = "100%">
</details>

<details><summary> Stair Ascent Speed </summary><br>
  <img src="images/line/StairAscentSpeed_20210101_20260101.png" width = "100%">
</details>

### Observations

* Average Stair Descent Speed has been mostly consistent at `~0.3 m/s`.
* Average Stair Ascent Speed has been mostly consistent at `0.25 - 0.3 m/s` as well.
  > I like to run up stairs leaping two at a time for quick cardio bursts, hence the speed.
* A brief jump in both ascent and descent speed can be seen in the second half of 2023.
  > This is when I was taking the Underground every day in **London, UK**. Walking up and down moving escalators is likely adding some "extra speed" as noise.

## Heart Health

<details><summary> Resting Heart Rate </summary><br>
  <img src="images/line/RestingHeartRate_20210101_20260101.png" width = "100%">
</details>

> Note: Lower Resting Heart Rate is better.

<details><summary> Heart Rate Recovery (one-minute) </summary><br>
  <img src="images/line/HeartRateRecoveryOneMinute_20220701_20260101.png" width = "100%">
</details>

> Note about time period: The graph begins in late 2022 since Apple Watch did not record this metric earlier.
>
> Additionally, some anomalous data can be seen during `2023-Oct`, `2024-Oct` and `2025-Feb`. This is when I had to factory-reset my watch to pair with new phones, so it's likely calibration noise.

### Observations

This is where it gets interesting.

* Average Resting Heart Rate has consistently stayed in the `50 - 55 bpm` range, with two notable dips:
  * In the second halves of 2022 and 2024, there are dips to `~45 bpm`, with daily values often dipping below `40 bpm`.
    > To put this in context, these are Resting Heart Rate values often measured in Olympic athletes.
    >
    > > Don't worry, it's not Bradycardia. I consulted a heart specialist and got a treadmill test (TMT) done to be sure.
* One-Minute Heart Rate Recovery has consistently stayed in the `30 - 35 bpm/min` range, with the following anomalies:
  * There is a peak above `35` in late 2023.
    > This is when I was hiking in **Scotland**, **Austria** and **Switzerland**. The regular cardio must have improved heart health.
  * There is a dip below `30` in early 2024.
    > As mentioned before, this is when I moved to **Bengaluru, India** and suddenly found myself in an environment that seems to have been (for whatever reason) designed to be hostile to healthy outdoor living.
  * Most noticeably, there is a massive spike to `50` in mid-late 2024.
    > I was doing workouts with similar intensity as before, but with these changes in lifestyle for four months (staying at a serviced apartment):
    >
    > * I got 8 hours of regular sleep every day with roughly the same sleep and wake time every day, and
    > * I ate a healthy breakfast heavy on fruit, fiber and protein every morning.

    > During an earlier period of better health during mid-late 2022 (observed in Resting Heart Rate graph above):
    >
    > * I was commuting to work (after two and a half years of WFH), and hence getting regular sleep, and
    > * I was having a healthy breakfast and lunch at work 3 days a week.
  * There is another spike up to `40` in mid-late 2025.
    > In 2025, I tried to recreate the "magic of 2024" again, but it only lasted two months before I had to travel again.
  * Also of note is how quickly Heart Rate Recovery went back down each time when I stopped getting regular sleep and/or eating a healthy breakfast daily.

## The First "WOW" Moment

The data on heart health above makes one thing very clear:

> [!IMPORTANT]
>
> **The Takeaway**: It is often assumed that health is solely about exercise (running, lifting weights, fitness classes, etc.).
>
> This data provides **empirical proof** that **Regular Sleep** and a **Healthy Diet** are just as important for health as the workouts themselves.

---

# Metrics Over Time: Additive Measures

For Additive measures (count-type data), we will use a histogram.

> There is a lot of data in these graphs, so please read this.

<details><summary> About these Histograms </summary><br>

  Histograms show the distribution of count-type data over the entire time period.
  * On the horizontal axis is the relevant metric, with daily values grouped into buckets.
  * On the vertical axis is the number of days (during the 5-year period) when the relevant metric was in each bucket.

  The following data is also shown:
  * The overall `average` value as a broken vertical line.
  * The `50th`, `75th`, `90th` and `95th` percentile values as dotted vertical lines.
  * Intervals of values (around `median`) as shaded regions that get darker for tighter intervals.
    * Middle `90%` interval: `5th` to `95th` percentile values.
    * Middle `80%` interval: `10th` to `90th` percentile values.
    * Middle `50%` interval: `25th` to `75th` percentile values.
    > Note that the upper limit of each interval is the same as the percentiles mentioned above.
  * Metrics about the data on the right:
    * Total number of points.
    * Distribution metrics (`average`, `stddev`, `skew`, `kurtosis`).
    * Order metrics (percentiles) and intervals around `median`.
      > Note that these are the same intervals shown on the graph.
    * 10 largest daily values
      > Note that some of these values overflow to the right and are hene not visible on the graph.

</details>

> A reminder that each data point in these graphs is a daily total.

## Calories Burned

<details><summary> Active Energy (calories) </summary><br>
  <img src="images/hist/DAILY_ActiveEnergyBurned_20210101_20260101.png" width = "100%">
</details>

### Observations

* The data resembles a right-skewed log-normal distribution with a characteristic long tail.
* On a "typical day", I burned between `840 - 900` calories.
  > This is the mode of the distribution (the tallest bucket).
  >
  > In fact, the three tallest buckets together (`780 - 960`) account for about 1/3rd of all days.
* The median (`p50`) is at `989` calories.
  > In other words, I burned more than `989` calories on half the days.
* The average is `1065` calories, clearly skewed higher than both mode and median due to the long tail.
* The middle 50% of days are also quite consistent at `864 - 1193`, only deviating `20%` higher than the median.
* The long tail is where the interesting and memorable days lie:
  * On 10% of days (`p90`), I burnt more than `1430` calories.
  * On 5% of days (`p95`), I burnt more than `1646` calories.
  * On 26 days, I burned more than `2000` calories, and on 5 days it was more than `2500`.
    > Many of these days were long hikes, but many of them weren't. They weren't even "gym days". More on this later.
  * The Top 10 days themselves have a long tail, with the top day at `3456` calories as an outlier.
    * This is 17% higher than the next value.
    > This was the first weekend after COVID restrictions were lifted in San Francisco, and I walked almost `45 km` through the hilly streets of the city in one day to celebrate.

## Mobility: Horizontal

<details><summary> Number of Steps </summary><br>
  <img src="images/hist/DAILY_StepCount_20210101_20260101.png" width = "100%">
</details>

<details><summary> Distance Walked or Run (km) </summary><br>
  <img src="images/hist/DAILY_DistanceWalkingRunning_20210101_20260101.png" width = "100%">
</details>

### Observations

* The graphs for Number of Steps and Distance look almost the same (because of course they do).
  * Of particular note is just how similar these graphs look to the Active Energy graph above, showing the same right-skewed log-normal distribution with a characteristic long tail.
  * One difference vs that graph is that there is not a clear "central" mode. Instead there are two peaks with a dip in the middle.
    > Most of the days in the lower (left) buckets are from the time I spent in Bengaluru (reason discussed earlier).

**Distance (km):**

* The median and average are `11.1 km` and `11.8 km` respectively, slightly closer to each other than those for Active Energy.
* In the middle 50% of days, I walked between `9.1 km` and `13.8 km`, a slightly wider interval around the median than for Active Energy.
* On 10% of days (`p90`), I walked more than `17.2 km`.
* I walked:
  * More than `20.0 km` on 5% of days (`p95`).
  * More than `25.0 km` on 21 days.
  * More than `30 km` on 8 days.
* The longest walk (`44.7 km`) was on the same day mentioned earlier under Active Energy.
  * It is 28% higher than the next value.

**Steps:**

* The median and average are `14,521` and `15,426` respectively.
* I walked:
  * More than `25,000` steps on 100+ days.
  * More than `30,000` steps on 35 days.
  * More than `35,000` steps on 18 days.
  * More than `40,000` steps on 7 days.
* The most number of steps (`59,285`) were once again on the same day mentioned earlier.
  * This is 36% higher than the next value.

## Mobility: Vertical

<details><summary> Flights Climbed </summary><br>
  <img src="images/hist/DAILY_FlightsClimbed_20210102_20260101.png" width = "100%">
</details>

> Note: 183 days with 0 floors climbed are not included in this graph.
>
> I don't know if values on these days are 0 because I climbed no floors on those days or if data simply wasn't recorded on those days (for whatever reason). There's no way to tell.

### Observations

* This is the only graph that does not resemble the others. The distribution here is close to an exponential distribution (assuming the smallest bucket might have 183 more days).
* The tail is **really** long. Values become so dispersed that a total of 28 days overflow to the right (values `>= 90` floors).
* On 10% of days (`p90`), I climbed more than 30 floors.
* On 5% of days (`p95`), I climbed more than 40 floors.
* I climbed:
  * More than `100` floors (height of Eiffel Tower) on 27 days.
  * More than `150` floors (height of Petronas Twin Towers) on 15 days.
  * More than `200` floors (height of Shanghai Tower) on 9 days.
  * More than `250` floors (almost the height of Burj Khalifa) on 5 days.
* The most elevation gained in one day is a big outlier:
  * This is 44% higher than the next value, the biggest single outlier among all metrics.
  * It is also 26x of the mean and 38x of an "average day" (median).
    > A reminder about just how much of an "outlier" activity Hiking really is.

## Time Spent on Health

<details><summary> Exercise Time (minutes) </summary><br>
  <img src="images/hist/DAILY_AppleExerciseTime_20210101_20260101.png" width = "100%">
</details>

<details><summary> Standing Time (minutes) </summary><br>
  <img src="images/hist/DAILY_AppleStandTime_20210101_20260101.png" width = "100%">
</details>

### Observations

* Once again, both of these graphs show a similar distribution as the Active Energy graph.

> There's not much interesting in these graphs on top of what we've already discussed. Below are some key observations.

**Exercise Time**

* The median is at `99 min` and the average is `111 min`.
* On 10% of days, I spent more than `2 hr 53 min` exercising.
* On 5% of days, I spent more than `3 hr 28 min` exercising.
* I spent:
  * More than `4 hr` exercising on 43 days.
  * More than `5 hr` exercising on 15 days.
  * More than `6 hr` exercising on 6 days.

> Note that exercise time includes any activity that causes an elevated heart rate (vs baseline), including walking.

**Stand Time**

* The median is at `3 hr 48 min` and the average is `3 hr 59 min`.
* On 10% of days, I spent more than `5 hr 34 min` standing.
* On 5% of days, I spent more than `6 hr 7 min` standing.
* I spent:
  * More than `7 hr` standing on 39 days.
  * More than `8 hr` standing on 15 days.
  * More than `9 hr` standing on 6 days.

## Key Metrics

### Lifetime Totals

* Total Calories Burnt: `1.95 million`
* Total Steps Taken: `28.17 million`
* Total Distance Walked: `21,628 km`
  > This is more than the circumference of Mars, or about half the circumference of Earth.
* Total Floors Climbed: `27,048`
  > This is more than `81 km`, higher than 9 Mount Everests, or almost as high as 100 Burj Khalifas.
  >
  > This is also about `50 miles`, or the recognized edge of outer space as per NASA.
* Total Time Spent Exercising: `3374 hr 31 min`
  > This is more than `140` full days, or about 1 year and 8 months of working 40 hours a week.
* Total Time Spent Standing: `7281 hr 22 min`
  > This is more than `300` full days, or about 60 reruns of all 10 seasons of the TV show FRIENDS.

### Most Active Days

I burned more than `2500` calories on the following 5 days.

| Date | Calories | Distance (km) | # Floors | Stand Mins. | Notes |
| --: | --: | --: | --: | --: | :-- |
| `2021-06-##` | **`3456`** | `44.7` | `194` | `683` | Walking in **San Francisco, USA** |
| `2023-06-##` | **`2965`** | `21.8` | `291` | `431` | Hike to **Ben Nevis** (`1345m`) in **Scotland** |
| `2024-11-##` | **`2891`** | `24.6` | `418` | `473` | Hike to **Sunset Peak** (`869m`) and **Lantau Peak** (`934m`) in **Hong Kong** |
| `2023-08-##` | **`2650`** | `21.6` | `281` | `402` | Hike to **Matterhorn Base Camp** (`3260m`) in **Switzerland** |
| `2024-11-##` | **`2518`** | `34.8` | `14` | `556` | Walking in **Taipei, Taiwan** |

> Notice how none of these days involved going to the gym or lifting weights. The last one in Taipei didn't even involve going up any hills. A reminder that walking (and mobility in general) is the most sustainable form of exercise. More on this later.

### Biggest Vertical Climbs

I climbed more than 250 floors hiking on the following 5 days.

| Date | Calories | Distance (km) | # Floors | Stand Mins. | Notes |
| --: | --: | --: | --: | --: | :-- |
| `2024-11-##` | `2891` | `24.6` | **`418`** | `473` | Hike to **Sunset Peak** (`869m`) and **Lantau Peak** (`934m`) in **Hong Kong** |
| `2023-06-##` | `2965` | `21.8` | **`291`** | `431` | Hike to **Ben Nevis** (`1345m`) in **Scotland** |
| `2023-08-##` | `2650` | `21.6` | **`281`** | `402` | Hike to **Matterhorn Base Camp** (`3260m`) in **Switzerland** |
| `2024-11-##` | `1795` | `16.7` | **`264`** | `308` | Hike to **Qixing Shan** (`1120m`) in **Taiwan** |
| `2024-11-##` | `1812` | `16.6` | **`252`** | `316` | Hike along **Wilson Trail** (3 x `400m+` peaks) in **Hong Kong** |

> The three biggest vertical climbs were all taller than Burj Khalifa (the tallest building in the World).

> Note that these metrics are for the entire respective days (not just during the hikes).

## Surprising Similarity

We have noted several times in this section that the distribution of days is very similar for most metrics (except 'Flights Climbed').

In the next section, we will dive deeper into these similar additive metrics.

---

# Data Reduction

## Correlations

(TODO)

## Dimensionality Reduction

(TODO)

## The Most Important Metric

(TODO)

---