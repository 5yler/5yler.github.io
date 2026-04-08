---
layout: post
title: "6 Years of Meditation Data Reveals a Depressing Picture"
date: 2025-02-19
subtitle: "A mini meta-analysis showing meditation made me more anxious, frustrated, depressed, and less social"
external_url: https://waragainstentropy.substack.com/p/6-years-of-meditation-data-reveals
---

I recently posted a summary of my recent experiments investigating the impact meditation, where I found meditating more increased many negative emotions like frustration, anxiety, and depression. This is a follow-up post with a deeper dive into my historical data and includes periods of time where I alternated between not meditating, and meditating daily.

## Design

### Data Selection

I identified historical periods of time when I switched between not meditating, and a daily meditation practice. I included the following:

![Meditation periods overview](/assets/images/posts/meta-meditation-overview.png)

1. **Started Meditating (2018)** 0 vs an average 12 min/day. I included 60 days of no meditation, and 60 days of meditation in the analysis for a total of 120 days. I used guided meditation with the [Waking Up app](https://www.wakingup.com/).
2. **Started Again (2020)** 0 vs 36 min/day, 41 days each.
3. **Quit Meditating (2021)** 28 vs 0 min/day, 58 days each.
4. **Started Again (2022)** 0 vs 16 min/day, 39 days each.

In (2, 3, 4) I used a mantra-based meditation style described in the book [Stress Less, Accomplish More: Meditation for Extraordinary Performance](https://www.amazon.com/Stress-Less-Accomplish-More-Extraordinary/dp/0062747509).

In addition to the above retroactively examined periods, I included three experiments with a random daily schedule which I ran with the [Reflect](https://apps.apple.com/app/apple-store/id6463800032?pt=126584930&ct=WarAgainstEntropy&mt=8) app:

1. **Random Experiment (2024)** 0 vs 30 min, 90 days total.
2. **Random Experiment (2024)** 15 vs 30 min, 30 days total.
3. **Longer Random Experiment (2024-2025)** 15 vs 30 min, 204 days total.

For these three experiments, I primarily did mindfulness and "[just sitting](https://zenstudiespodcast.com/shikantaza/)" meditation.

This comes out to a total of 720 days included in the analysis. I intentionally excluded periods of time where my meditation time was highly variable in a non-randomized fashion, long sections where it was stable, and periods where changes in meditation status overlapped with major life changes.

### Data Analysis

I imported historical data on mood and meditation into the [Reflect](https://apps.apple.com/app/apple-store/id6463800032?pt=126584930&ct=WarAgainstEntropy&mt=8) app and created retroactive crossover style experiments for the sections identified above, adding measures of mood and my Oura ring sleep and recovery data as dependent variables.

I added the ability to generate [forest plots](https://en.wikipedia.org/wiki/Forest_plot) to pool data from multiple experiments in Reflect, in true meta-analysis fashion.

## Results

### Mood

While the results of the individual studies were variable, the overall pooled data presented the following with higher meditation time:

- Increased tension/anxiety
- Decreased how social I felt
- Decreased happiness/joy
- Increased depression

The following were lower confidence changes, where the 95% confidence interval for the pooled effect intercepted the "no effect" line:

- Increased conflict/frustration
- Increased direction
- Decreased fatigue

I also measured energy/vigor, and the pooled effect for that was basically zero.

![Pooled mood forest plot](/assets/images/posts/meta-mood-forest-plot.png)
*Note: I used Cohen's d as a measure of effect instead of odds ratios in the forest plot, as I think it makes for more intuitive reading to have the "zero effect" line at zero.*

This seems to conflict with published research I initially found on the topic. According to [Meditation Programs for Psychological Stress and Well-being: A Systematic Review and Meta-analysis](https://jamanetwork.com/journals/jamainternalmedicine/fullarticle/1809754) by Goyal et al. (2014), meditation was associated with decreases in anxiety and depression.

![Tension/anxiety forest plot](/assets/images/posts/meta-tension-anxiety.png)

![Social forest plot](/assets/images/posts/meta-social.png)

![Depression forest plot](/assets/images/posts/meta-depression.png)

This was an interesting result, which also conflicts with published research just like my findings on tension/anxiety. I did notice a decrease in depression on my first two attempts at regular meditation, but the pattern seemed to invert after that, with more meditation leading to increased depressive symptoms.

It could be that this is a legitimate "novice meditator" effect that tends to wash out or invert later in one's meditation practice, so it would make sense to see an alleviation in depressive symptoms if the majority of published research is performed on novice meditators.

![Happiness forest plot](/assets/images/posts/meta-happiness.png)

![Direction forest plot](/assets/images/posts/meta-direction.png)

Here is another result where my first two regular meditation attempts depart from the successive ones, with significant increases in my subjective feeling of direction/focus in life.

### Sleep & Recovery

I used an [Oura](https://ouraring.com/) ring to track my sleep and recovery data. I found the following effects of increased meditation time (all measured on the night after):

- Decreased respiratory rate
- Increased sleep score and deep sleep duration

The following were lower confidence changes:

- Decreased average heart rate during sleep
- Slightly higher HRV

![Respiratory rate forest plot](/assets/images/posts/meta-sleep-respiratory.png)

![Sleep score forest plot](/assets/images/posts/meta-sleep-score.png)

![Heart rate forest plot](/assets/images/posts/meta-sleep-hr.png)

![HRV forest plot](/assets/images/posts/meta-sleep-hrv.png)

The improvements in sleep I found seemed to match existing scientific findings on mindfulness meditation improving sleep quality. See [The Effect of Mindfulness Meditation on Sleep Quality: A Systematic Review and Meta-Analysis of Randomized Controlled Trials](https://nyaspubs.onlinelibrary.wiley.com/doi/full/10.1111/nyas.13996) by Rusch et al. (2018).

## Discussion

When I started out formally experimenting with meditation, I was not expecting to find an increase in negative emotions as a measurable effect. As I slowly started to work my way back and retroactively analyze my historical data, I was additionally surprised to find that a lot of the negative impact on mood was consistent across time. My baseline level of negative emotion is quite low, so a small increase in anxiety or depression didn't represent a noticeable difference. I lived through years of regular meditation without picking up on the overall pattern until I did some careful data analysis.

I don't think the data presented above provide the full picture, as one (albeit less quantifiable) subjective effect I've experienced from meditation is an increase in detachment from my negative emotions when they do arise.

I shared my initial findings on Reddit, and was met with three main responses:

1. People who thought my findings were unexpected and interesting
2. People who suggested that increased negative emotion is expected and normal during meditation (most of whom encouraged me to continue)
3. People who had experienced similar negative emotion increases from meditation and had abandoned meditating as a result

There was one [nuanced comment](https://www.reddit.com/r/Meditation/comments/1iozx3q/comment/mco1tjn/) on r/Meditation which described the main theories for why negative emotion might increase:

> Why exactly this occurs is, of course, unknown and most explanations merely conjecture, but some of the explanations I have heard and or seen written about are things like:
>
> - an increased awareness of feelings which may have otherwise been unconscious and unnoticed
> - an increase in your focus capacity which can be leveraged for both the concentration on positive and negative feelings
> - a new 'baseline' level for your parasympathetic functioning, which can make the same negative stimulus appear to have greater amplitude and impact, as you're starting from a calmer place than you are accustomed to.

In my most recent experiments, I generally didn't have negative emotions come up during the meditation itself; it felt more like my emotional sensitivity overall was heightened, especially for negative emotion. This is in line with the last explanation. I have "emotional sensitivity" as a standalone metric I track, and that was the most significant increase I found in the final experiment, though I only started tracking it midway through the 204 days.

I did some additional literature review and found [Adverse Events in Meditation Practices and Meditation-Based Therapies: A Systematic Review](https://onlinelibrary.wiley.com/doi/10.1111/acps.13225) by Farias et al. (2020):

> Of the 83 studies analysed, 55 (65%) included reports of at least one type of meditation adverse event. The total prevalence of adverse events was 8.3% (95% CI 0.05–0.12), though this varied considerably across types of studies – 3.7% (95% CI 0.02–0.05) for experimental and 33.2% (95% CI 0.25–0.41) for observational studies. The most common AEs were anxiety (33%, 18), depression (27%, 15) and cognitive anomalies (25%, 14); gastrointestinal problems and suicidal behaviours (both 11%, 6) were the least frequent.

It seems like experiencing side effects of meditation is quite a common occurrence. [Mind The Hype: A Critical Evaluation and Prescriptive Agenda for Research on Mindfulness and Meditation](https://pmc.ncbi.nlm.nih.gov/articles/PMC5758421/) by Van Dam et al. (2017) is an excellent paper that goes over methodological issues in research on mindfulness/meditation, and provides a robust summary of its limitations. I came across it via [this Substack post on overdoing mindfulness meditation practice](https://hollyelmore.substack.com/p/i-believed-the-hype-and-did-mindfulness-meditation-for-dumb-reasons-now-im-trying-to-reverse-the-damage) by Holly Elmore, which describes her negative experiences with meditation, outlines specific harms she experienced, and her attempted solutions.

## Conclusion

Since starting this post series, I've been questioning my entire meditation journey. Despite the mood data indicating a bleak picture, I sense there may still be some mental benefit of increased detachment from negative emotions. I'm planning on a part 3 in this series, where I specifically test this hypothesis by adding a subjective measure of emotional detachment towards negative emotions, and run another long-lasting experiment on meditation, likely with a schedule of alternating months.
