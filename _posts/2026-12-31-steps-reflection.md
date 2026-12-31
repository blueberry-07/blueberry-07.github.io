---
layout: default
title: End-of-year reflection
date: 2026-12-31
permalink: /post-06/
---

# End-of-year reflection

Hello there, as the year comes to an end, it is natural for us to look back at the year and reflect a bit, no? I guess for you reading this now, you will already been living past 2026, but it never hurts to read about what somebody from the past has to say! Well, to that end, my reflection on the year would be that 2026 was a year where I had some of the most unique experiences in life, and was comparable to 2023 (when I first transitioned into university life), but that isn’t what I want to focus here today.

The end of year means lots of chances for data analysis for me!  One metric I’d love to look at is the daily step count, as you get that data quite easily through Apple’s health app and then there’s plenty of things you can do with it – the step count is a proxy of your lifestyle (and probably why these big companies track these data for you).  Anyways, I think it’s harmless fun.

The big thing to share about 2026 is that I’ve failed to meet the 10k step goal, which is not a very serious health goal I have.  The overall mean is 9600, as opposed to the previous years.  Here’s what the average looks like in the previous years:

| | 2023 | 2024 | 2025 | 2026 |
| :--- | ---: | ---: | ---: | ---: |
| Mean | 11,748 | 10,937 | 10,092 | 9,600 |
| Median | 10,999 | 9,469 | 7,842 | 8,297 |
{: .stats-table }

Note that I’ve started using an Apple mobile phon ein 2023 coinciding with matriculation, and that is why data starts from the summer of 2023.  So, you can see quite clearly that I have fallen off from this goal only this year, where I have always maintained this average.  Is it concerning?  As I’ve said, it’s harmless fun, so I don’t think so, as long as I’m not feeling like becoming a couch potato.  What is more interesting is if you see the median, that we actually had more steps in this sense than 2025, and ever since 2024 we have been falling behind the 10k step goal.  This means that the steps distribution is positively skewed the whole time – we need to look at the distribution in greater detail.  

Just a side note: ‘Wait, how did you get the median?  Apple health doesn’t show that!’ You’re right, which is why I have exported the raw health data from the app (the app has this functionality) and scraped the daily total using a python script.  This would explain why I have custom graphs in the following.

So first let us look at the total distribution of the number of steps walked. 

<figure style="text-align: center;">
  <img
    src="{{ '/assets/images/post06/fig01.png' | relative_url }}"
    alt="Distribution of daily steps in 2026 in bins of 1,000."
    style="max-width: 100%; width: 600px; display: block; margin: 0 auto;"
  >
</figure>

It is very obvious that we have a very skewed distribution, where the peak is far less than the median and mean of the distribution. This is to be expected, as most days I am actually not walking around town, which you might have guessed is a pretty small place. For longer walks, I simply ride the bicycle instead, and although I am not sure whether the pedometer would register cycling motion it certainly is not the same as walking the same distance. And on the other hand we have days few and far in between where I have walked more than 20k steps, this is mostly concentrated in travelling days. For instance when I am on holiday I tend to walk a lot (sometimes to save transport money) or simply because I do quite like hiking occasionally. In fact, I think it is quite interesting if you find the top 10 days this year in terms of footsteps:

| Rank | Date | Weekday | Steps | Event |
| :--- | :--- | :--- | ---: | :--- |
| 1 | 2026-01-15 | Thursday | 76,326 | Hiking in Scotland, Ayrshire coastal path |
| 2 | 2026-08-23 | Sunday | 33,134 | Walking through the Las Vegas strip |
| 3 | 2026-08-08 | Saturday | 32,482 | Walking in San Francisco |
| 4 | 2026-01-12 | Monday | 28,919 | Hiking in Scotland, a loop around Loch Trool |
| 5 | 2026-03-26 | Thursday | 28,454 | Walking in Lincoln |
| 6 | 2026-06-18 | Thursday | 27,788 | When I just moved into Caltech |
| 7 | 2026-12-13 | Sunday | 27,566 | Walking in London |
| 8 | 2026-04-13 | Monday | 26,896 | Walking in Valencia's City of Arts and Sciences |
| 9 | 2026-04-14 | Tuesday | 26,559 | Day at L'Albufera near Valencia |
| 10 | 2026-03-22 | Sunday | 24,890 | A whole day of walking in Brussels, Belgium |

None of them are normal days and I’m glad actually they all have some purpose.  Now it is also a good time to address the elephant in the room, which is the 15th January this year, where I walked 76k steps in one day, or equivalently 45km.  That is definitely a new record for me in terms of steps walked in the day, but I can’t help be suspicious because on the day I checked the route I walked and it is supposed to be around 11km one trip (this was the [Ayrshire coastal path](https://www.walkhighlands.co.uk/glasgow/maidens-dunure.shtml), where I walked from Maidens to Dunure castle) so the round trip is at most 22km plus some extra steps here and there. So something must be wrong or i misremember the facts? Now the current theory I had was that I brought my spare phone along (which was also an Apple one) and then they logged duplicate steps, but I’m not sure. Still, even if I halve this value, this is still a massive number of steps and is unequivocally the #1 in 2026. What an achievement.

Back to the year-to-year comparison, to see how this year compares to previous ones. The first thing to look at the distribution, but in 5000 step bins; which can also be compared with the 10k attainment rate in the last column. 

| Class max. | 5,000 | 10,000 | 15,000 | 20,000 | 25,000 | 30,000 | 30,000+ | *>10k rate* | 
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 2023 | 15.6% | 27.2% | 31.1% | 14.4% | 5.6% | 3.9% | 2.2% | *57.2%* |
| 2024 | 16.9% | 38.5% | 22.4% | 11.7% | 4.9% | 2.7% | 2.7% | *44.5%* |
| 2025 | 23.0% | 41.6% | 16.7% | 7.7% | 5.2% | 3.0% | 2.7% | *35.3%* |
| 2026 | 23.6% | 38.2% | 20.2% | 9.3% | 6.2% | 1.7% | 0.8% | *38.2%* |

Here we can see quite clearly that I have had the greatest number of days below 5k steps this year, although it is marginally higher than 2025. (I think if I show days below 1k steps, which are fully at-home days, it would be a more contrasting difference) This could be because I had spent much more time locking in on exams during Easter term, which involved many days where I did not even go out to touch grass. Moreover 2026 marked the shift to going to the Cavendish everyday, which is arguably when I walked the least because it’s all cycling as the form of commute. Although one could say this is already better than in 2nd year when I only have to walk 2 minutes from botolph street to new museum site but I digress.  That is why 2023 and 2024 will appear to be much healthier years in this regard. Although there is also much to be said about days between 10k and 20k and this is where I did better in 2026 than in 2025. I would classify these days as where I am not fully out there committed to overseas travelling or a full day trip but still a productive day (where probably I went on a shopping trip or simply walked around a lot seeing people or whatever). Of course not as much as 2023 and 2024 but still an improvement, and probably is something to work on for the coming year.

Furthermore, instead of the histogram I thought a cumulative distribution plot would be nicer to look at. 

<figure style="text-align: center;">
  <img
    src="{{ '/assets/images/post06/fig02.png' | relative_url }}"
    alt="Cumulative distribution of daily steps in 2023 - 2026."
    style="max-width: 100%; width: 600px; display: block; margin: 0 auto;"
  >
</figure>

You can see that there is a rapid increase around the <5k regime in 2026 and it hits the final asymptotic region much quicker, but for a substantial region it crossed the 2025 curve. On the other than the 2023 and 2024 curves shift to the right by much more which I guess that’s interesting. I am most impressed by 2023, I didn’t realise that moving in to Cambridge would involve that much physical activity.

And one more graph I want to show, this is a heat map of how the 10k attainment rate varied over the months.  

<figure style="text-align: center;">
  <img
    src="{{ '/assets/images/post06/fig03.png' | relative_url }}"
    alt="Heatmap of the 10k attainment rate in every month."
    style="max-width: 100%; width: 500px; display: block; margin: 0 auto;"
  >
</figure>

You can really see how May 2026 had this great dip. As for seasonal differences, I can only say there is a minor difference between summer and winter, where I was more willing to walk outside in hotter weathers, but I don’t think it’s that significant. 

To conclude and top off the year, I have now gained greater insight now that I have done statistical analysis on my steps count; the first being that median is a much better measure than mean in the overall performance seeing how the mean gets skewed by days where I destroyed my legs. The second is to pay attention to the overall deterioration of the 10k attainment rate over university life, and to make sure I reduce the <5k days in the future. With that I must say there will be much more fun things to do with this data which i am still pondering, but on a more personal note it is quite sentimental when you’re working with this data as it sort of tells a story about yourself, even if the numbers themselves are dead. Happy new year and here’s to a wonderful year ahead!

<span style="color:#77736c; font-size:13px">1.53</span>