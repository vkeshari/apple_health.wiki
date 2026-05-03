
# Background

For 5 years, between 2021 and 2026, I wore my Apple Watch all day long and closed my rings every day.

My daily goals were set to:

* 730 calories
* 30 miniutes of exercise
* 12 standing hours

> These were the goals initially recommended by the Apple Watch when I first got it, and I never changed them. I just kept closing my rings every day for 5 years straight.

This is an analysis of my fitness data from these five years, how I did it, and my advice for how you and others can do the same.

> [!TIP]
>
> If you only care about reading a summary of results from this report, jump to: **[Key Results and Takeaways](#key-results-and-takeaways)**

> [!TIP]
>
> This report contains several graphs. It is best viewed on a large screen like a tablet or computer. It is not recommended to read this report on a mobile phone screen.

---

# Data

## Data Measurement

All data analyzed here was collected on my Apple Watch while I wore it:
* **All day long**,
* **Every day**, and
* **For 5 years straight**.

> Of course, I took it off during some activities like showering (when it also charged), but I put it  back on immediately every time.

> [!IMPORTANT]
> The Apple Watch is not a scientific instrument, but it is the best consumer device for fitness tracking that has been available on the market since 2020. Since it is impossible to wear lab equipment or a chest strap for 5 years straight, it is the best possible source of long-term fitness data.
>
> To keep measurements as accurate as possible, I have taken the following precautions:
>
> * I have measured and updated my weight in the Apple Health app every morning (except when a weight scale wasn't available).
> * I have gone on at least one outdoor walk longer than `1 km` every day.
> * I have recorded every workout, including every time I went on a non-trivial walk.
> * I have worn it in the same place on my wrist on my left arm every time.
>
> To the best of my understanding, this is the most I could have done to calibrate the device daily and get the most accurate measurements from it, while also continuing to live a normal life working as a Software Engineer.
>
> > Note that during this time, Apple released several software updates for the device, some of which may have changed the way sensor data is calibrated or interpreted. There is nothing I could have done about it. Additionally, I had to factory-reset my watch 3 times during this 5 year period to pair it with new phones, which may have caused similar inconsistencies. However, the precautions taken above would have reduced the temporary impact of these changes (if any) as much as possible.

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
  > This is when I was taking the Underground every day in **London, UK**. Walking up and down moving escalators likely added some "extra speed" as noise.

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

> [!IMPORTANT]
>
> **The Takeaway**: It is often assumed that health is solely about exercise (running, lifting weights, fitness classes, etc.).
>
> This data provides empirical evidence that **Regular Sleep** and a **Healthy Diet** are just as important for health as the workouts themselves. Focusing on these in addition to exercise can produce results comparable to professional athletes.

---

# Metrics Over Time: Additive Measures

For Additive measures (count-type data), we will use a histogram.

> There is a lot of data in these graphs, so please read this.

<details><summary> About these Histograms </summary><br>

  Histograms show the distribution of count-type data over the entire time period.
  * On the horizontal axis is the relevant metric, with daily values grouped into bins.
  * On the vertical axis is the number of days (during the 5-year period) when the relevant metric was in each bin.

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
  > This is the mode of the distribution (the tallest bin).
  >
  > In fact, the three tallest bins together (`780 - 960`) account for about 1/3rd of all days.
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
    > Most of the days in the lower (left) bins are from the time I spent in Bengaluru (reason discussed earlier).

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

**Step Count:**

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

* This is the only graph that does not resemble the others. The distribution here is close to an exponential distribution (assuming the leftmost bin might have 183 more days).
* The tail is **really** long. Values become so dispersed that a total of 28 days overflow to the right (values `>= 90` floors).
* On 10% of days (`p90`), I climbed more than 30 floors.
* On 5% of days (`p95`), I climbed more than 40 floors.
* I climbed:
  * More than `100` floors (height of Eiffel Tower) on 27 days.
  * More than `150` floors (height of Petronas Twin Towers) on 15 days.
  * More than `200` floors (height of Shanghai Tower) on 9 days.
  * More than `250` floors (almost the height of Burj Khalifa) on 5 days.
* The most elevation gained in one day (`418` floors) is a big outlier:
  * This is 44% higher than the next value, the biggest single outlier among all measures.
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

> Notice how none of these days involved going to the gym or lifting weights. The last one in Taipei didn't even involve going up any hills. A reminder that walking (and mobility in general) is the most sustainable form of exercise.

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

> Note that these metrics are for the full respective days (not just during the hikes).

## Surprising Similarity

We have noted several times in this section that the distribution of days is very similar for most additive measures (except 'Flights Climbed').

In the next section, we will dive deeper into these observed similarities.

---

# Data Reduction

> [!NOTE]
>
> In the following sections, we will only be looking at additive data because that is where the interesting insights can be found.

## Correlations

<details><summary> About these Correlation Graphs </summary><br>

  These are scatter plots, each between two measures at a time.

  * The two measures are one on each axis.
    > If `ActiveEnergyBurned` is one of the two measures, it is always on the vertical axis.
  * Each point represents a Daily Value.
  * Three types of correlation measures of these daily values are listed:
    * Pearson correlation coefficient
    * Spearman's rank correlation coefficient
    * Kendall's tau coefficient
    > We only really need to look at the Pearson correlation coefficient (`p`) for linear correlations but the others are shown for reference.
  * The best straight-line fit based on linear regression for the data and its slope.

</details>

### Step Count vs Distance

Let's start with the obvious: Of course Step Count and Distance Walked are highly correlated.

<details><summary> Correlation: Step Count vs Distance </summary><br>
  <img src="images/scatter/corr/DAILY_0_StepCount_DistanceWalkingRunning.png" width = "100%">
</details>

**Observations**

* As expected, the two measures are highly correlated (`p = 0.99`)
  * The fit line passes through the origin (`0, 0`).
  * A slope of `1328.02` gives a direct correlation: `Step Count = 1328.02 * Distance`.
    * The resulting average step length is `75.3 cm`.

> [!IMPORTANT]
>
> Going forward, we will only look at Step Count as representative of both these measures.

### Active Energy vs others

<details><summary> Correlation: Active Energy vs others </summary><br>

  * <details><summary> Correlation: Active Energy vs Exercise Time  </summary><br>
      <img src="images/scatter/corr/DAILY_0_ActiveEnergyBurned_AppleExerciseTime.png" width = "100%">
    </details>
  * <details><summary> Correlation: Active Energy vs Stand Time  </summary><br>
      <img src="images/scatter/corr/DAILY_0_ActiveEnergyBurned_AppleStandTime.png" width = "100%">
    </details>
  * <details><summary> Correlation: Active Energy vs Step Count </summary><br>
      <img src="images/scatter/corr/DAILY_0_ActiveEnergyBurned_StepCount.png" width = "100%">
    </details>
</details>

**Observations**

* Exercise Time has the highest correlation with Active Energy (`p = 0.80`)
* The other two measures have `p = ~0.75`

### Step Count vs others

<details><summary> Correlation: Step Count vs others </summary><br>

  * <details><summary> Correlation: Step Count vs Exercise Time  </summary><br>
      <img src="images/scatter/corr/DAILY_0_StepCount_AppleExerciseTime.png" width = "100%">
    </details>
  * <details><summary> Correlation: Step Count vs Stand Time  </summary><br>
      <img src="images/scatter/corr/DAILY_0_StepCount_AppleStandTime.png" width = "100%">
    </details>
</details>

**Observations**

* Stand Time has the highest correlation with Step Count (`p = 0.89`)
  > This is the second most correlated pair among all measures.
* The other two measures, once again, have `p = ~0.75`
  > Note that Step Count vs Active Energy is not shown here as it was already covered earlier.

### Stand Time vs Exercise Time

<details><summary> Correlation: Stand Time vs Exercise Time </summary><br>
  <img src="images/scatter/corr/DAILY_0_AppleStandTime_AppleExerciseTime.png" width = "100%">
</details>

**Observations**

* With `p = 0.61`, this is the weakest correlation among all measures.

### Conclusion

Overall, it seems that measures can be put into two groups:
* **Movement Group**: Step Count and Stand Time (`p = 0.89`)
* **Activity Group**: Active Energy and Exercise Time (`p = 0.80`)
> Correlations between these groups are lower.

> [!NOTE]
>
> I consider Exercise Time to be a different category of metric vs the others. Here's why.
>
> Exercise Time is a count of minutes when the heart rate was elevated vs baseline. This could be `110 bpm` during a walk or `180 bpm` during heavy cardio. Both get counted as an "Exercise Minute". It is therefore an "indicative" measure.
>
> All other measures are additive: A calorie burned (measured or estimated) is a calorie burned, a step walked is a step walked, and a minute spent standing is a minute spent standing. There is no ambiguity about these measures.
>
> For this reason, I will also ignore Exercise Time as a metric in further analysis.
>
> That leaves us with three measures: Active Energy, Step Count and Stand Time.

## Dimensionality Reduction

With our set of measures reduced to 3, let us now use Pricipal Component Analysis to see how much further we can reduce this list.

After rescaling the data and removing outliers, the following variance is retained along principal axes:
* Component 1: `0.7967`
* Component 2: `0.1373`
* Component 3: `0.0660`

This gives us `93.4%` retained variance along the two principal axes.

> If you don't know what any of this means, relax. Just know that `93.4%` of all "information" in the data has been retained along two dimensions, and that remaining information is shown in the graphs below.

<details><summary> About these Variance Graphs </summary><br>

  * Just like before, these are scatter plots with each day represented as one point.
  * All three graphs are the same, with the data points color-coded by 5 bins of one measure at a time.

</details>

<details><summary> Principal Component Analysis of Measures </summary><br>

  * <details><summary> Grouped by Active Energy Bins </summary><br>
      <img src="images/scatter/pca/DAILY_ActiveEnergyBurned.png" width = "100%">
    </details>
  * <details><summary> Grouped by Step Count Bins </summary><br>
      <img src="images/scatter/pca/DAILY_StepCount.png" width = "100%">
    </details>
  * <details><summary> Grouped by Stand Time Bins </summary><br>
      <img src="images/scatter/pca/DAILY_AppleStandTime.png" width = "100%">
    </details>
</details>

### Observations

* Active Energy almost perfectly separates days into bins.
* While the other two measures also separate days by bins, the bins overlap by quite a lot.

Active Energy therefore by itself explains most of the variance in the data.

In other words, the Active Energy spent in each day is highly indicative of the "overall fitness effort" for that day, and two days with similar Active Energy numbers are likely to have been days with very similar effort.

## The Second "WOW" Moment

The analysis in this section makes it clear that of all the measures the Apple Watch makes available, the only one that needs to be tracked and maintained over time is the amount of calories burnt through activity in a day (or the outermost "red ring").

All other measures have enough correlation to Active Energy to make tracking them redundant.

> [!NOTE]
>
> Active Energy, as shown by Apple Watch, is only a calculated estimate based on several other measured metrics (including Step Count and Stand Minutes). It is therefore a derived measure.
>
> However, of all the measures visible to you as a user, Active Energy is the best one to track to get a sense of your "overall fitness effort" for each day and to make comparisons between days (without the need to look at any other measure).

---

# Aggregate Metrics

So far, we have only looked at Daily Values of additive measures. Now let us look at aggregated values at various levels of aggregation.

We will only look at Active Energy in this section (as per results seen above).

## Weekly and Monthly Averages

This is the first time we are looking at aggregate metrics for additive measures, so let's note the following:
* Each aggregate value is the average Daily Value over that period.
  * There are 261 Weekly Average Values corresponding to 1826 Daily Values in respective weeks.
  * There are 60 Monthly Average Values corresponding to 1826 Daily Values in respective months.

> The graph for Daily Values is shown here again for comparison. This is the same graph seen earlier.
>
> The distribution of bins (x-axis) on each graph is the same for comparison.

<details><summary> Active Energy </summary><br>

  * <details><summary> Active Energy (daily) </summary><br>
      <img src="images/hist/DAILY_ActiveEnergyBurned_20210101_20260101.png" width = "100%">
    </details>
  * <details><summary> Active Energy (weekly) </summary><br>
      <img src="images/aggregate/averages/WEEKLY_ActiveEnergyBurned_20210104_20260105.png" width = "100%">
    </details>
  * <details><summary> Active Energy (monthly) </summary><br>
      <img src="images/aggregate/averages/MONTHLY_ActiveEnergyBurned_20210101_20260101.png" width = "100%">
    </details>
</details>

### Observations

* The average in all graphs is the same (`1065` or `1066`), as expected.
* Aggregate values have lesser spread than Daily Values:
  * Daily Values have a standard deviation of `295`.
  * Weekly Average Values have a standard deviation of `159`.
  * Monthly Average Values have a standard deviation of `105`.
* The longer we make the aggregation period, the more outlier bins in the long tail are empty.
  * Daily Values spread beyond `2400` up to `3456`.
  * Weekly Average Values have a much smaller tail.
    * The Weekly Average Values are above `1500` in only 7 weeks.
    * The maximum Weekly Average Value is only `1689`, less than half the maximum Daily Value.
  * Monthly Average Values show no outliers at all.
    * The maximum Monthly Average Value is only `1439`.

> While the lesser spread in larger aggregation intervals is largely due to the Law of Large Numbers, to see no large outliers in Weekly Average Values even during weeks when every day was spent hiking or navigating hills is interesting.

All this data indicates that there is a "corrective measure" in place. High Daily Values are compensated for with low Daily Values, and often within the same week.

### Most Active Weeks

I burned more than `1550` average daily calories in the following 5 weeks.

> Note: All values in the table below are one-week daily averages.

| Date | Calories | Distance (km) | # Floors | Stand Mins. | Notes |
| --: | --: | --: | --: | --: | :-- |
| `2024-11-#` | **`1684`** | `22.2` | `61` | `363` | Hiking in **Taiwan** |
| `2025-01-#` | **`1628`** | `17.9` | `6` | `346` | Walking in **Phuket, Thailand** |
| `2024-11-#` | **`1586`** | `18.5` | `132` | `340` | Hiking in **Hong Kong** |
| `2023-08-#` | **`1563`** | `14.8` | `99` | `299` | Hiking in **Switzerland** |
| `2023-08-#` | **`1556`** | `15.2` | `41` | `311` | Hiking in **Switzerland** |

**Observations**

Some interesting things to note here vs the Most Active Days list seen earlier.
* The top weekly averages for both Active Energy and Stand Minutes are very close to each other.
* The fourth and fifth weeks were back-to-back hiking weeks in Switzerland.
* The second week on this list looks out of place compared to the first and third weeks:
  * The number of floors and distance are both lower than the first and third weeks.
  * Most of the activity involved walking instead of hiking.
  * In spite of these, the average number of calories is similar to the others.
    > I spent this week on Phuket Island in Thailand. Points of interest in Phuket are spread out, traffic is bad and public transit is non-existent, so I just ended up walking everywhere except for the longest travels between towns.
    >
    > Why was Active Energy higher than expected for that one week in Phuket?
    >
    > The answer is **Body Mass**: While I weighed `75.2 kg` and `76.6 kg` respectively in the first and third weeks on this list (both in November 2024), I was `81.7 kg` by the time I was in Phuket two months later (in January 2025). 
    > > That's how good the food in East Asia is, and I'm only human.
    >
    > It takes more effort (and hence burns more calories) to move a larger body mass.

The key observation here is that even though I was putting in my best effort to walk and do as many hikes as I could during these weeks, there are upper limits to how many calories I can burn in a week or in a month:
* Up to 11x ~ 12x of daily average per week
* Up to 40x ~ 42x of daily average per month

The invisible "correcive measure" kicks in to prevent the body from burning more calories. 

> Note that I wasn't tracking all this weekly or monthly average data in this much depth in the past nor was I trying to set or exceed some "calorie goals" on purpose. All of this activity and corrective measures took place naturally as part of my daily life and travels and I only noticed the data and patterns in hindsight.

## Yearly Averages

Since there are only 5 total years, let's look at yearly data not as averaged Yearly Values, but as Daily Values split by calendar year.
* Daily Values from each year are color-coded.

> The graph for Daily Values is shown here again for comparison. This is the same graph seen earlier.

<details><summary> Active Energy: Split by Calendar Year </summary><br>

  * <details><summary> Active Energy (daily) </summary><br>
      <img src="images/hist/DAILY_ActiveEnergyBurned_20210101_20260101.png" width = "100%">
    </details>
  * <details><summary> Active Energy (daily, by year) </summary><br>
      <img src="images/aggregate/splits/BY_YEAR_5_DAILY_ActiveEnergyBurned_20210101_20260101.png" width = "100%">
    </details>
</details>

### Observations

* The two graphs look very similar in shape.
  > While there are some differences in the heights of each bin between years, they show a similar trend.
  * The right-skewed log-normal distribution of Daily Values is seen even when data is split by years.
* The average values for each year (shown as dotted lines) is almost exactly the same.

We noticed a possible "corrective" measure in the weekly and monthly graphs above, but it shows very prominently in the yearly graph here.

Over the course of one year, the average number of calories burned daily (with a small margin of error) is the same.

## Random Splits

We split Daily Values by year above, but what if we split them randomly into 5 bins? What if we split them into 10 bins?

Will we see the same "corrective" measure in place even when Daily Values are split randomly?

> Note that Daily Values are split into bins completely at random.

<details><summary> Active Energy: Split Randomly </summary><br>

  * <details><summary> Active Energy (daily, 5 bins) </summary><br>
      <img src="images/aggregate/splits/RANDOMLY_5_DAILY_ActiveEnergyBurned_20210101_20260101.png" width = "100%">
    </details>
  * <details><summary> Active Energy (daily, 10 bins) </summary><br>
      <img src="images/aggregate/splits/RANDOMLY_10_DAILY_ActiveEnergyBurned_20210101_20260101.png" width = "100%">
    </details>
</details>

### Observations

* Even when Daily Values are split randomly into 5 or 10 bins, the average values continue to be almost overlapping, showing even more consistency than when we split data by calendar year.

## The Third (and biggest) WOW Moment

While Daily Values of Active Energy burned show a right-skewed log-normal distribution, when the data is randomly split into bins the average of each of these bins is almost the same.

In other words, my body (and likely yours too) has a built-in "activity budget" for how many calories it can spend each day, and using some kind of self-corrective mechanism it is able to ensure that only that many calories are burned on average.

**This is a shocking result!**

> [!IMPORTANT]
>
> You may be wondering if the consistency in these averages might be due to a consistent lifestyle and a stable daily schedule. In case the sections above haven't made it clear already, my life has been anything but stable in the last 5 years.
>
> In the last 5 years I have spent:
> * Two and half years living in San Francisco:
>   * 12 months working from home,
>   * 10 months commuting 2-3 hours for 3 days a week to work,
>   * 8 months without a 9-5 job.
> * 15 months living in Bengaluru, India:
>   * 8 months living in a serviced apartment,
>   * 7 months living in a rented apartment.
> * 6 months living in serviced apartments in Southeast Asia.
> * 4 months living a serviced apartment in London.
> * 3 months traveling through Europe, living in hotels.
> * 6 weeks hiking in East Asia.
> * 4 weeks hiking in Europe.
>
> During this time, my weight has changed frequently: As low as `75 kg` and as high as `89 kg`.
>
> In addition to walking and hiking, my daily workouts have included light and heavy sessions of weight-lifting, elliptical, HIIT, swimming, yoga and muay thai boxing - each in large enough numbers to be of significance.
>
> And yet somehow, by some strange magic, the number of calories burnt daily has stayed almost exactly the same when averaged over long periods, and even when averaged over random splits.
>
> **WOW!**
>
> > As it turns out, a similar phenomenon has already been studied in scientific literature as the Constrained Total Energy Expenditure model. However, to see an energy constraint apply so consistently over 5 years and despite frequent travel and large-scale lifestyle changes is indeed very surprising.

---

# Tracking Over Time

## Splits

In the previous section we noted that the average Active Energy remains consistent even when the dataset is split randomly into 5 or 10 bins.

We now ask the question: How many splits can we make, or how many days should each split have, to maintain this consistency in average Active Energy?

<details><summary> About this figure </summary><br>

  * On the x-axis is the number of random splits (among 1862 Daily Values)
    * The resulting number of days in each bin at some key intervals are marked as dashed vertical lines (e.g. YEARLY or QUARTERLY).
      > For example, when there are 20 splits in 5 years of data, the resulting bins each have the same number of Daily Values as one quarter.
  * On the y-axis is Active Energy
    * In the middle is the overall average value shown as a solid line
    * Values +/- 5% vs the average value are also shown as solid lines
  * For each value of number of splits on the x-axis:
    * Bars show the of the middle 90%, 80% and 50% per-bin averages when that many splits are made.
    * Individual points show outliers (per-bin averages outside of the middle 90%).
    * All data is averaged over 20 independent runs.
</details>

We are looking for the largest possible number of splits (or the shortest possible periods) for which the middle 90% of per-bin averages stays within 5% of the overall average.

<details><summary> Active Energy: Per-bin Averages by splits </summary><br>
  <img src="images/aggregate/tuning/TUNING_20_1_60_ActiveEnergyBurned.png" width = "100%">
</details>

### Observations
* The smallest intervals to contain the largest range of per-bin averages are as follows.
  * 4-month intervals (15 splits): All per-bin averages fall within 5% of the overall average.
  * 3-month intervals (20 splits): The middle 90% of per-bin averages remain within the 5% threshold.
  * 2-month intervals (30 splits): Only the middle 80% remain within the threshold.

Consequently, 3-month (quarterly) bins represent the optimal window for maintaining statistical consistency.

### Other Additive Measures

For comparison, let us also look at how consistent per-bin averages are for other additive metrics.

> Note that Active Energy is shown again here for comparison. It is the same graph as seen above.

<details><summary> Per-bin Averages by splits </summary><br>

  * <details><summary> Active Energy </summary><br>
      <img src="images/aggregate/tuning/TUNING_20_1_60_ActiveEnergyBurned.png" width = "100%">
    </details>
  * <details><summary> Step Count </summary><br>
      <img src="images/aggregate/tuning/TUNING_20_1_60_StepCount.png" width = "100%">
    </details>
  * <details><summary> Stand Time </summary><br>
      <img src="images/aggregate/tuning/TUNING_20_1_60_AppleStandTime.png" width = "100%">
    </details>
  * <details><summary> Exercise Time </summary><br>
      <img src="images/aggregate/tuning/TUNING_20_1_60_AppleExerciseTime.png" width = "100%">
    </details>
</details>

**Observations**

* Stand Time has similar consistency to Active Energy
* Step Count is less consistent, showing wider variance in per-bin averages
* Exercise Time is the least consistent. It does not show consistency in per-bin averages even for bins as large as 6 months.
  > This validates our earlier exclusion of this measure from our analysis.

### Conclusion

* Active Energy averages converge to within 5% of "activity budget" over quarterly (90 days) or longer periods.
* Stand Time averages also converge similarly over quarterly periods, indicating that there is a similar "stand budget".
  > As we have seen before, Daily Values for Active Energy and Stand Time have a linear correlation coefficient of `0.80`, indicating that Stand Time might be a second measure to track over time.

## Moving Averages

So far we have only looked at consistency in averages by splitting the dataset randomly into groups. Now let us look at moving averages to see if this consistency in averages is also maintained in rolling windows.

> Moving averages are a more practical way of tracking ongoing long-term health than random splits over time.

### Active Energy

<details><summary> About this figure </summary><br>

  * On the x-axis is time.
    > Note that the graphs begin at the start of 2022 instead of 2021. This is to allow the one-year and rolling averages to "burn-in" with at least one year of data.
    >
    > The resulting graphs therefore only show a four-year period.
  * On the y-axis are Moving Averages of Active Energy
    * Moving Averages are shown for rolling periods of 13, 26 and 52 weeks.
      > These correspond to quarterly, half-yearly and yearly moving averages respectively.
    * The overall average is shown as a solid line.
    * 5% and 10% deviations around the overall average are also shown as (slightly thinner) solid lines.
    * The Rolling Average is shown in blue.
      > This is the overall average up to that point in time.
  * The RMS (root-mean-square) error of values over four years vs the Rolling Average on each day are shown in the upper-left corner.
</details>

<details><summary> Active Energy: Moving Averages </summary><br>
  <img src="images/overtime/movingavg/MOVINGAVG_True_ActiveEnergyBurned_13_26_52.png" width = "100%">
</details>

**Observations**

* The one-year (52 week) moving average never deviates outside of +/- 5% of the overall average, with an RMS error of only `18.99 cal/day` vs Rolling Average.
  > This is in agreement with the consistency in per-year and randomly split averages we saw before.
* The six-month (26 week) moving average also stays within +/- 10% of the overall average, with a ~2.4x higher RMS error of `45.34 cal/day` vs Rolling Average.
* The quarterly (13 week) moving average shows a more interesting trend.
  * The RMS error of quarterly averages is `71.29 cal/day`, which is 3.75x of that for yearly average.
  * At times, the quarterly average can deviate by quite a lot above the overall average (up to +25%), but it deviates a lot less below the overall average (rarely below -10%).
  * There are two peaks: One in 2023 and another in 2024.
    > The first was a 90-day trip through Europe including hiking in Scotland, Austria and Switzerland.
    >
    > The second was a 4-week hiking trip to Taiwan and Hong Kong, followed by 60+ days exploring Southeast Asia.
    >
    > I was more active than usual during both of these periods.
  * Each time the quarterly average goes above the overall average (most prominently seen in the two peaks above), it gets "pulled down" to below the overall average for some time so that the longer-term (half-yearly and yearly) averages maintain their consistency.
    > This is the corrective action we have noticed before.
    > > Note that it isn't just the daily values that are lower during the "pull down" period, it is the entire quarterly moving average that shows a rapid decline after a rapid ascent. In other words, the large stacking increases in daily values during the ascent is countered by large stacking declines in daily activity during the descent.
  * On both occasions when the quarterly average has significantly exceeded the overall average, it has only stayed there for about 90 days before it gets "pulled down" again.
    > This was in spite of my best effort to do as much as I can every day. Through various measures (physical and/or mental), my body simply would not let me indulge in more activity during these periods of decline. It almost works like magic.

These observations show that it is possible to temporarily exceed the average "activity budget" for short periods of time (up to 3 months), but the increase in activity will always be compensated for in the next few months to bring the overall average back to where it was before.

> In other words: Pushing myself too hard (more than what my body is capable of) does not improve my long-term health in any way. It merely creates a kind of loan that my body then starts collecting after about 90 days of excess activity.

### Stand Time

We noticed above that Stand Time shows similar consistency to Active Energy when split randomly into groups of varying sizes, and it might be a second metric to track over time. Now let us see if moving averages for Stand Time show a similar pattern to Active Energy.

<details><summary> Stand Time: Moving Averages </summary><br>
  <img src="images/overtime/movingavg/MOVINGAVG_True_AppleStandTime_13_26_52.png" width = "100%">
</details>

**Observations**

* The half-yearly and quarterly moving averages show similar trends vs the yearly moving average, with the quarterly moving average showing short-term increases followed by corrective declines.
* However, both the yearly and rolling averages show an overall long-term upward trend.
  * The yearly moving average has grown by about `~10 min/year`.

This shows that while there is a "Stand Budget" similar to the "Activity Budget" and any excess in Stand Time is compensated by a similar decline, it is possible to slowly improve this "Stand Budget" over time.

> In other words: By consistently spending more and more time standing, I have been able to improve my body's capacity to stand for longer periods of time. However, this capacity can only improve by a small amount over time and any excesses are repaid as loans similar to Active Energy.

## RMS Errors

We observed RMS (root-mean-squared) errors, or deviations of moving averages from the rolling average, in the graphs above. However, we only looked at moving averages for fixed time intervals (13, 26 and 52 weeks) in those graphs.

Now, let us look at how RMS error for Active Energy changes as a function of the number of weeks the moving averages are calculated for.

> We will only look at Active Energy here.

<details><summary> About this figure </summary><br>

  This is a simple line graph.

  * On the x-axis is the number of weeks (1 week - 52 weeks) that the moving averages are calculated for.
    > Time periods corresponding to number of weeks at some key intervals are marked as dotted vertical lines for convenience (e.g. YEARLY or QUARTERLY).
  * On the y-axis is the RMS error
    > Some key percentages of the overall average value are shown as dotted horizontal lines for convenience.
    * The blue line shows RMS error for each moving average by number of weeks.
</details>

<details><summary> Active Energy: RMS Error of Moving Averages </summary><br>
  <img src="images/overtime/rmserror/RMSERROR_True_ActiveEnergyBurned_1_52.png" width = "100%">
</details>

**Observations**

* RMS error for yearly moving average is less than 2% vs Rolling Average.
* RMS error vs Rolling Average is:
  * 3% for 9-month moving average.
  * 5% for 20-week moving average.
  * 10% for monthly moving average.

We conclude that to measure an estimated value for "Activity Budget" that is within 5% of the actual value, a moving average of at least 20 weeks should be initially considered. For a much tighter 2% estimate, a one-year moving average must be taken into account.

---

# Key Results and Takeaways

In this report, we have learned the following.
* It can take a long period of **consistency and patience** (2+ years) to fully correct internal mechanisms in the body such as posture and walking asymmetry.
* **Sleep and Diet**, in addition to exercise, significantly improve health and well-being.
  * Without regular sleep and a healthy diet, the body does not receive the full benefits of exercise and performance plateaus after a certain point.
  * It is even possible to achieve heart health equivalent to elite athletes by focusing on sleep and diet in addition to exercise.
* Most key fitness metrics are highly correlated and their Daily Values follow a similar right-skewed log-normal distribution.
  * Of all the key metrics, **Active Energy** is the most representative of the overall fitness effort for each day. It is the only metric that needs to be tracked long-term, and it can be used to make comparisons between days.
* The body has a built-in limit to how much energy it can expend in a day. This **Activity Budget** is innate to a person.
  * The Activity Budget cannot be increased with more exercise or lifestyle changes.
  * Any excess activity over the Activity Budget acts as a loan that will eventually be reclaimed by the body through reduced activity in subsequent days.
  * It is possible to exceed the Activity Budget for about 3 months before the body will force corrective measures to compensate for the excess activity.
* For measuring one's Activity Budget, at least a 20-week moving average of Active Energy should be used to establish a baseline. A **one-year moving average** should be used for better accuracy.
* For long-term health tracking and consistency, the **90-day moving average** of Active Energy should be maintained as close as possible to the one-year moving average.

> [!IMPORTANT]
>
> The claims made above are based only on my own long-term fitness data. As such, they are not a scientific result. However, they are results that I have first-hand experience with, and I can recommend them to you if you are planning to embark upon or improve your own fitness journey.
> 
> If you have also worn your fitness tracker consistently and put in your best effort towards fitness daily for 2+ years, I highly encourage you to use this library to crunch your own fitness data and compare the results with mine.

---

# Practical Advice

> [!NOTE]
>
> Heads up: This section reads like an essay and contains no data or insights.

I spent most of my youth sitting in front of a computer screen. I rarely spent time outdoors. I had bad standing and seated posture. I sometimes got motivated to go to the gym, lift weights, and build big muscles. I spent several weeks in a row doing that. I did build big muscles each time, but I did not build fitness. And all those muscle gains disappeared within weeks each time when I eventually stopped going to the gym.

I started my fitness journey in earnest only at age 33. I started going outdoors for a walk every day. I started doing bodyweight exercises (plank, good mornings, jumping jacks, pushups, squats, lunges) at home every day. I started standing more. I started walking more. I started taking the stairs more. I started going hiking every once in a while. I started stretching. I started meditating. I fixed my sleep. I fixed my diet. I started living an active lifestyle. I never stopped.

When it comes to health and fitness, it is not effort that counts but consistency.

We love making New Year's resolutions. On January 1st each year, we sign up for a gym membership and decide to buy new fitness gear, go on a diet, start taking supplements and follow fitness influencers for motivation, all at once. This is the wrong approach to fitness. There is a reason New Year's resolutions fail.

> [!IMPORTANT]
>
> There is one and only one way to build a healthy lifestyle: Small, incremental lifestyle changes sustained over time.

Emphasis on **Small**, **Incremental** and **Sustained**.

If you are planning to embark upon your own fitness journey, start small.
* Pick one small change you will make to your lifestyle that you will do every day.
* How small? So small that you don't have to give yourself a reason to do it, nor need to make an excuse for not doing it.
* Do that one thing, and only that one thing, every day without changing anything else in your lifestyle.
* Do this for two weeks straight. Missed a day? No worries. Pick right back up the next day.
* After two weeks of doing that one small thing every day, it will start to become a habit.
* Rinse and repeat: Make another small change and do it every day for the next two weeks.
* Start improving your life in episodes of two weeks each: One small change at a time. Small changes might not feel like much, but over the course of one year, you will stack 26 of them.
* Instead of trying to stop indulging in whatever bad habits you may have, build good habits that will slowly displace the bad ones.

Stop thinking of sleep as an inconvenience that can be "gamed" with tea and coffee. Sleep is an essential part of health and everyone needs 7-8 hours of it every day. You cannot cheat sleep. Your body will eventually recover all lost sleep, and your mind and body will function in a reduced capacity throughout the period of sleep deprivation (in many, many ways visible and invisible). The only one way to game sleep is to get 7-8 hours of it every day and to go to bed and wake up at approximately the same time every day. Having a bedtime is a good thing.

Stop thinking of diet as suffering. Instead of starting a 12-12 or 8-16 intermittent fasting routine, start eating dinner early and set a daily cutoff time for food intake, then move that cutoff time forward or back in small steps as necessary. Keto and paleo diets are buzzwords used to sell you stuff. All the nutrition you need can be found in everyday food. Unless a doctor has prescribed or recommended one to treat a specific deficiency, do not take supplements. Instead of taking vitamins, eat more fruits and vegetables. Instead of taking protein supplements, eat more eggs, meat and beans daily. Instead of taking fish-oil supplements, eat a fish every week. Instead of completely cutting out your favorite foods and drinks, limit them to once or twice a week.

Stop thinking of weight loss as suffering. There is no exercise that will "burn belly fat". Weight loss is simple mathematics. Start eating slightly less and living a slightly more active life, slowly and step by step, and your body will start making up for the deficit in calories by burning stored fat. Don't try to lose weight fast. Your body can only burn a limited amount of fat in a day. If it cannot keep up, it will start burning muscles and cartilage. Instead, make small changes to diet and activity, and keep making them until you are losing about 0.5 kg every week. Half a kg per week may not feel like much, but it adds up to 26 kg in one year. When you reach your goal, continue the good habits you have built over time to maintain your weight. Weight loss is about consistency, not speed.

Stop thinking of exercise as sets and reps and one-hour sessions. Stop doing "20 pushups" or "1-minute planks" or "5 km runs". Do as many pushups as you can until you physically cannot do more, then stop. Hold that plank for as long as you can until you physically cannot, then stop. Run slowly for as long as you can, then stop. Focus on improving your form and posture during exercise, not on counting your reps. Focus not on how long you exercise, but how many days in a row you can exercise without feeling burnt out or needing a "rest day".

Stop thinking of fitness as "going to the gym". Make lifestyle changes to get your heart rate up in short bursts throughout the day. If you are not tired, stand instead of sitting. If you have to go somewhere less than 1 km away, walk there instead of driving. If you only need to go one floor up, take the stairs instead of the elevator. Stand when you can, walk when you can, and take the stairs when you can. Live an active lifestyle and do some basic exercises and stretching every day, and you won't need to go to the gym.

Long term, build a lifestyle that lets you meet your Activity Budget every day. Build this lifstyle slowly over time through trial and error until you are spending roughly what your budget allows every day. Use a fitness tracker to track your activity if you need to. Instead of thinking about how many calories you can burn in a day, focus on "how" you will burn the calories in your budget each day.

Don't be too hard on yourself. You don't have to suffer to be healthy. There is no report card for fitness and you won't be sent to the gulag for missing a goal or taking a break. The only thing that matters when it comes to long-term health and fitness is that you keep moving forward, no matter how slowly.

And do not compare. Your fitness journey is your own fitness journey. Your body does not care about how fast you can run a mile, how many pushups you can do or how many reps and how many sets you can pump iron for, and it does not care about how much more or less other people can do those things.

Is your life slightly more healthy than it was two weeks ago?

Yes?

Great! That's all that matters.

Let's make it slightly better for the next two weeks.

Keep going.

---
