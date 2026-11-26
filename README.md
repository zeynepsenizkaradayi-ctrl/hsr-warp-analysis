# My Honkai: Star Rail Warp History

This DSA210 project analyzes the 5-star results from my own *Honkai: Star Rail* account. I look at how many pulls it took to obtain a 5-star on character and Light Cone banners, how often I obtained the featured character when the guarantee was inactive, and how long my winning and losing streaks were.

## Research Questions

1. How many pulls did it take me to obtain a 5-star character or a 5-star Light Cone on event banners? I expect the Light Cone group to require fewer pulls because its base 5-star rate is higher and its hard-pity limit is lower.
2. How often did I obtain the featured character when the guarantee was inactive, and what were my longest winning and losing streaks?

The [analysis notebook](analysis.ipynb) contains the calculations and two charts. The code and its outputs are included so readers can follow the analysis directly on GitHub. To reproduce the results, open the notebook with Python, pandas, and matplotlib, keep `hsr_5star_records.csv` in the notebook's working directory, and run all cells.

## Game Background and Warp Mechanics

*Honkai: Star Rail* is a role-playing game. Its **Warp** system allows players to obtain characters and equipment through randomized draws called **pulls**. A **Character Event Warp**, commonly called a character banner, features a specific limited 5-star character for a set period. In my records, examples include Aeon ★ Aha, Yao Guang, and Silver Wolf LV.999. [Version 4.7 Event Warp announcement](https://www.hoyolab.com/article/47385253?reply=1)

A **Light Cone** is a piece of equipment that increases a character's stats. Its passive ability activates when the Light Cone's **Path**, or combat class, matches the character's Path. Some characters have a signature Light Cone designed to complement their abilities. One featured example in my records is *When She Decided to See*. [Light Cone equipment guide](https://www.hoyolab.com/article/18896381) · [Version 4.7 Event Warp announcement](https://www.hoyolab.com/article/47385253?reply=1)

### Hard pity and soft pity

| Warp type | Base chance of a 5-star per pull | Hard pity | Estimated start of soft pity |
| --- | ---: | ---: | ---: |
| Character Event Warp | 0.6% | Pull 90 | Around pull 74 |
| Light Cone Event Warp | 0.8% | Pull 80 | Around pulls 65–66 |

**Hard pity** guarantees a 5-star on the listed pull if none appeared earlier in the cycle. The pity counter resets whenever a 5-star appears. The game tracks character and Light Cone pity separately, and each counter carries over between banners of its own type. **Soft pity** refers to the rise in the chance of getting a 5-star before that limit. The soft pity thresholds in the table are community estimates of an unpublished per-pull probability curve. [HoYoverse pity rules](https://support.hoyoverse.com/hc/en-us/articles/50913710696217-How-does-the-pity-system-work-for-different-banners-and-reruns) · [Banner carryover rules](https://www.hoyolab.com/article/47142215) · [Community probability model](https://gachaguide.com/honkai_star_rail_probabilities_deep_dive)

### Featured and non-featured results

On a **Character Event Warp**, players call the chance of getting the featured character without a guarantee the **50/50**. If a non-featured character appears, the next 5-star from a Character Event Warp is guaranteed to be featured. Some limited characters can appear as non-featured results through **Celestial Invitation**. For example, the original Silver Wolf can appear as a non-featured result, while Silver Wolf LV.999 appears as featured in my records. I use the **UP** label in HoYoLAB to identify featured results. [Character Warp rules](https://honkai-star-rail.fandom.com/wiki/Warp) · [Celestial Invitation roster update](https://www.hoyolab.com/article/44742273)

On a **Light Cone Event Warp**, HoYoverse lists a **75% chance** that a 5-star Light Cone will be the featured one when the featured guarantee is inactive. A non-featured result guarantees that the next 5-star on a Light Cone Event Warp will be featured. [HoYoverse pity rules](https://support.hoyoverse.com/hc/en-us/articles/50913710696217-How-does-the-pity-system-work-for-different-banners-and-reruns)

## Data Source and Coverage

My account is over three years old, and I have played actively for about two years. I transcribed the records visible in my HoYoLAB **Warp Records** on November 26, 2026. HoYoLAB displays up to 12 months of Character Event Warp and Light Cone Event Warp results. Earlier acquisitions, including **Castorice, Jing Yuan, and Jingliu**, are outside the available history. The earliest character results in my dataset are from the period when **Phainon's rerun overlapped with Cyrene's banner** in Version 3.7. That overlap began on November 26, 2025, and the records used here do not show my exact pull dates. [HoYoLAB Warp Records documentation](https://www.hoyolab.com/article/46452547?reply=1) · [Version 3.7 Event Warp announcement](https://www.hoyolab.com/article/42482837)

| File | Contents |
| --- | --- |
| [hsr_5star_records.csv](hsr_5star_records.csv) | 64 completed 5-star results, including 45 Character Event Warp and 9 Light Cone Event Warp results used in the main comparison |
| [hsr_banner_totals.csv](hsr_banner_totals.csv) | Banner-by-banner history from versions 3.7–4.7, with targets, 5-star outcomes, and 15 HoYoLAB-reported pull totals |

Each row of the banner summary names the target and lists the associated 5-star results in pull order. The number next to each result is the length of its completed 5-star cycle. A loss means a non-featured result. A win is a featured result obtained without a guarantee. Inferred targets are flagged in the notes.

The `reported_banner_pulls` column gives the exact total as displayed by HoYoLAB when available. The `pulls_in_completed_5star_cycles` column adds the lengths of the recorded cycles associated with that target. Pity can carry over, so a cycle can include pulls spent on other targets or in earlier versions. The cycle sum also excludes unfinished cycles.

HoYoLAB shows per-banner pull totals for the three most recent versions at the time of capture. The 5-star history reaches further back. I annotated 45 Character Event Warp results, nine Light Cone Event Warp results, and two Fate[UBW] results with their versions and, where possible, banner phases. The assignments use my recollection, the order of the records, and published banner schedules. A blank phase means the phase could not be assigned confidently. The notes flag uncertain matches, including the Fu Xuan result assigned to 4.4 and the Thus Burns the Dawn result assigned to 3.7. I placed Saber and A Thankless Coronation in 4.4 based on my recollection. These annotations identify when the 5-star was obtained and do not track where every pull in its pity cycle was spent. [HoYoLAB Warp Records documentation](https://www.hoyolab.com/article/46452547?reply=1) · [Banner timeline archive](https://www.starrailbuilds.com/versions)

Each row of the main dataset represents one completed 5-star result. The `warps_to_5star` column records the number of pulls in that cycle, including the pull that gave the 5-star. The `featured` column is 1 for a result marked UP and 0 for a non-featured result on a banner with a featured item. It is blank for Stellar Warp because that banner has no featured item.

## Analysis

I compare the number of pulls needed for a 5-star using the mean, median, and range for each event banner type. The two groups have different pity rules and sample sizes, so the comparison describes my observed results. Collaboration banners and ongoing **Warps Made** counts are outside the scope of this comparison.

**Stellar Warp (the standard banner)** has its own pity counter and can give either a 5-star character or a 5-star Light Cone. For its eight recorded results, the measurement is the number of pulls it took to obtain a 5-star of either kind. These rows remain in the source CSV and are excluded from the event banner comparison and the featured character win-rate analysis. I assign results using the banner that produced them. For example, a non-featured Himeko result from a Character Event Warp stays in the character event group and counts as a loss in the featured character analysis. [HoYoverse pity rules](https://support.hoyoverse.com/hc/en-us/articles/50913710696217-How-does-the-pity-system-work-for-different-banners-and-reruns)

For character streaks, I read the records from oldest to newest and classify each result as a win, a loss, or a guaranteed featured result. I count streaks across consecutive **non-guaranteed** outcomes, skipping guaranteed results. This classification assumes the captured Character Event Warp list is continuous. The guarantee status of the earliest result is unknown because its preceding 5-star is outside the available history.

## Results

| Banner type | 5-star results | Mean pulls | Median pulls | Range |
| --- | ---: | ---: | ---: | ---: |
| Character Event Warp | 45 | 61.07 | 74 | 4–80 |
| Light Cone Event Warp | 9 | 50.22 | 67 | 13–70 |

Among the 31 character results I could identify as non-guaranteed, I recorded **18 wins and 13 losses**, an observed win rate of **58.1%**. There were also **13 guaranteed featured results** and **one result with unknown guarantee status**. My longest winning streak was **five** and my longest losing streak was **four**.

The character banner median was **seven pulls higher** than the Light Cone banner median in my records. The Light Cone group includes nine observations, and the available history covers only part of my account's lifetime. These results describe my account during the recorded period.
