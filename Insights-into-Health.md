
# Data

## Data Measurement

All data analyzed here was collected on my Apple Watch while I wore it:
* **All day long**,
* **Every day**, and
* **For 5 years straight**.

> Of course I took it off during some activities like showering (when it also charged), but I put it immediately back on every time.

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
> Note that during this time, Apple released several software updates for the device, some of which may have changed the way sensor data is calibrated or interpreted. There is nothing I could have done about it. However, the precautions taken above would have reduced the temporary impact of these changes (if any) as much as possible.

## Data Extraction

All data was exported from the Apple Health app on my iPhone and extracted from the resulting `export.xml` file.

> [!NOTE]
>
> This library can be used "as-is" with your own `export.xml` file, and all parameters are available in a well-structured `params.py` file. I encourage you to analyze your own fitness data for personal insights on your health.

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
* `TimeInDaylight`: Number of minutes spent in daylight.

Additive Measures can be counted and summed over longer periods of time to get totals.

> For example: The total distance walked in a day is simply the sum of distances walked in each hour.

#### Non-Additive Measures (series-type data)

We won't do much analysis of this type of data, but here are some examples of metrics available:
* `HeartRate`: Measured heart rate at a point in time.
* `HeartRateRecoveryOneMinute`: Measured reduction in heart rate for one minute after intense exercise.
* `RestingHeartRate`: Measured heart rate at a point in time when at rest.
* `RespiratoryRate`: Breathing rate measured at a point in time.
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
  * First, we take the median value (one point measurement) from each hour to get an hourly value for that hour (if data is available).
    > This filters out point irregularities that may be caused by sensor errors due to physical movement of the watch on the wrist during exercise.
  * Next, we take the average of all available hourly values in a day to get the **Daily Value** for that day.

**Daily Values will form the basis of all our analysis.**

---

# Metrics Over Time: Non-additive Measures

Let's begin by looking at how key health metrics have changed over time during these 5 years.

For non-additive measures (series-type data), we will use a line graph.

<details><summary> About Line Graphs </summary><br>

  Line Graphs show changes in series-type data over time.
  * On the horizontal axis is **Time**, starting in 2021 and ending in 2026.
  * On the vertical axis is the relevant metric.

  The following data is shown:
  * Each daily value is shown as a light grey circle.
  * Monthly averages are shown as a solid blue line.
  * Quarterly averages are shown as large solid blue circles.
  * The range of the middle 80% of all daily values in each quarter is shown as a light blue bar for that quarter.

</details>

> A quick reminder that each data point on these graphs is a daily average of hourly medians.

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
  * It took two and half years of daily exercise and mobility to gradually bring this down to less than 5%, where it has stayed since then.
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
  > This is when I was taking the underground every day in **London, UK**, and walking up and down moving escalators is likely adding some "extra speed" as noise.

## Heart Health

<details><summary> Resting Heart Rate </summary><br>
  <img src="images/line/RestingHeartRate_20210101_20260101.png" width = "100%">
</details>

<details><summary> Heart Rate Recovery (one-minute) </summary><br>
  <img src="images/line/HeartRateRecoveryOneMinute_20220701_20260101.png" width = "100%">
</details>

### Observations

This is where it gets interesting.

* Average Resting Heart Rate has consistently stayed in the `50 - 55 bpm` range, with two notable dips:
  * In the second halves of 2022 and 2024, there are dips to `~45 bpm`, with daily values often dipping below `40 bpm` to as low as `38 bpm` on some days.
    * To put this in context, these are Resting Heart Rate values often measured in Olympic athletes.
    > In case you are wondering how I managed to do this, see One-Minute Heart Rate Recovery below.
    >
    > By the way, a dip in resting heart rate (and heart rate recovery) is a good thing.
    >
    > > Don't worry, it's not Bradycardia. I did a treadmill test (TMT) and consulted a heart specialist at Manipal Hospital in Bengaluru when I noticed this dip. She reassured me that it was normal for high-performing individuals.
* One-Minute Heart Rate Recovery has consistenly stayed in the `30 - 35 bpm/min` range, with the following anomalies:
  > A quick note about the time period here: Apple Watch did not record this metric until late 2022, so that's where the graph starts.
  * There is a peak above `35` in late 2023.
    > This is when I was hiking in **Scotland**, **Austria** and **Switzerland**. The regular cardio must have improved heart health.
  * There is a dip below `30` in early 2024.
    > As mentioned before, this is when I moved to **Bengaluru, India** and suddenly found myself in an environment that seems to have been (for whatever reason) designed to be hostile to healthy living.
  * Most noticeably, there is a massive spike to `50 - 55` in mid-late 2024.
    > I was doing the same workouts during this time as I was doing before, but with one change: During this time I was staying at a serviced apartment without the chaos of a 9-5 job.
    >
    > During this time:
    > * I got 8 hours of regular sleep every day,
    > * I went to sleep and woke up at roughly the same time every day, and
    > * I ate a healthy breakfast heavy on fruit, fiber and protein every morning.
    >
  * Similarly, during a similar drop in Resting Heart Rate observed during mid-late 2022 earlier:
    > * I was commuting to work at a company in Silicon Valley that serves healthy meals to employees,
    > * I was having a healthy breakfast and lunch in the workplace for 3 days a week (after two and a half years of only eating at home during WFH), and
    > * I was getting regular sleep because of the need to commute to work regularly while also avoiding Bay Area traffic _(IYKYK :D)_.
  * There is another spike up to `40` in mid-late 2025.
    > In 2025, I tried to recreate the "magic of 2024" again. I was doing the same workouts as before, but this time without a daily pre-prepared breakfast buffet. Instead:
    > * I was living in my own apartment now and preparing my own meals, and
    > * My sleep schedule was sometimes intentionally sabotaged by jealous in-laws because _"it was fun"_ for them.

Overall, the observations related to heart health show a very interesting result, discussed below. 

## The First "WOW" Moment

The observations above make one thing very clear:

**Regular Sleep** and a **Healthy Diet** are way more important to maintaining a healthy heart than you might otherwise think.

> [!IMPORTANT]
>
> **I want to stress upon this**: It is often assumed that health is all about exercise and running and lifting weights and fitness classes (or whatever), but the impact of regular sleep and a healthy diet is overlooked.
>
> Let these observations be **proof** that both of those things **(sleep and diet)** are just as important for your health as exercise.

---

# Metrics Over Time: Additive Measures

(TODO)


