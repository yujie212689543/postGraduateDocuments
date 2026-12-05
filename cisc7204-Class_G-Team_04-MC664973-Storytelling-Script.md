# Slide 1

Hello. I am Gu Yujie, student ID MC664973, from Class G, Team 04 in CISC7204 Data Science and Data Visualization. Our project is titled “Analyzing Visitor Arrivals and Hotel Performance in Macao: Interactive Visualization of Public Data.” The headline we found was simple, but the explanation behind it was not. Tourism returned to Macao, but the traveller changed. In this personal story, I will explain the project, the evidence behind that statement, the visual decisions we made, and the part of this work that I personally owned.

---

# Slide 2

Our team had six members. Ke Guanyu was the project analyst, Chen Weilin coordinated the work plan and deadlines, Lin Yuqin supported data quality and figure review, Ren Xuzhi built the pipeline and visual outputs, and Xu Jialiang led cross-output quality checks and citations. I was the team secretary and report lead. My work included recording decisions, consolidating the written report, shaping the slide narrative, preparing the script, checking the language around causation, and leading rehearsal and delivery. The report treats my planned contribution as seventeen percent of the work. That percentage was a planning estimate, not a performance rating. What matters more is that my responsibility was to connect the technical evidence to a coherent and accountable story.

---

# Slide 3

We organized the project around three questions. First, how did monthly visitor arrivals and hotel occupancy move relative to 2019? Second, how did source-market composition and visitor type change across the baseline, disruption and recovery periods? Third, how closely did overnight visitors and hotel occupancy move together? All three questions use one shared evidence base: two official monthly series from the Statistics and Census Service of Macao. The integrated panel contains ninety-three consecutive months, from January 2019 through September 2026. That common time key was important because it allowed us to compare the two series month by month instead of relying on annual summaries.

---

# Slide 4

Our workflow began with source collection, then moved through cleaning, reconciliation and integration. We checked that every month was unique, that the two sources aligned one-to-one, and that overnight plus same-day visitors reconciled with the published total. Those checks produced four reviewed result tables, T1 to T4. The figures were then built from those tables and the integrated panel. Finally, the report, notebook, interactive HTML and repository turned the analysis into evidence that another person could inspect. This was the central design principle of the project: separate the work that creates trustworthy evidence from the work that explains it.

---

# Slide 5

The first result is that recovery is near, but not complete. In 2019, the average month had 3.28 million visitor arrivals and a hotel occupancy rate of 90.8 percent. During 2020 to 2022, those averages fell to 0.54 million and 38.7 percent. From 2023 through September 2026, they recovered to 3.01 million and 86.6 percent. That is 91.8 percent of the 2019 arrival average and 95.4 percent of the 2019 occupancy average. Two individual months make the movement easier to remember: July 2022 was the lowest observed month, with only 9,759 arrivals, while August 2026 reached 4,478,073. These are descriptive averages over unequal periods. They show the depth of the break and the scale of the return, but they do not prove that the recovery followed one smooth path.

---

# Slide 6

The second result is that the mix changed. In the recovery period, Mainland China accounted for 71.2 percent of arrivals, Hong Kong for 20.0 percent and Taiwan for 2.4 percent. Mainland remained dominant, but Hong Kong returned as a major second market. Travel type changed as well. The overnight share was close to 59 or 60 percent around the recovery turn, then declined to about 40 percent by the end of the observed 2026 series. In other words, the same broad arrival total could support a different level of overnight demand. We were careful with the Individual Visit Scheme because it is a subgroup of Mainland arrivals. If we had added it as a separate market, we would have double-counted visitors and inflated the composition.

---

# Slide 7

The third result concerns the relationship between overnight visitors and hotel occupancy. Across the full ninety-three months, Pearson’s r is 0.960 and Spearman’s rho is 0.942. The association is positive in each period, with Pearson values of 0.664 in 2019, 0.806 during the disruption and 0.849 during recovery. But a high correlation does not justify a causal statement. These are aggregate monthly observations, and both series respond to many external forces that we did not measure. The scatterplot also shows why the overall number is incomplete: the relationship looks different in each period. The heatmap makes the same point for recovery timing. 2023 stayed below the 2019 same-month baseline, while most observed months in 2025 and 2026 were near or above 100. August 2026 reached 124.

---

# Slide 8

The assignment specifically required us to evaluate visuals using Alberto Cairo’s five questions. For each of our six figures, we asked: Does the visual follow effective design guidance? Is it truthful? Is it functional? Is it beautiful? And is it insightful? We did not treat these as decorative labels. The truth check looked for truncated axes, misleading dual axes or unlabelled transformations. The function check asked whether the reader could complete the intended comparison quickly. Beauty referred to hierarchy, restraint and visual coherence, not decoration. Insight asked whether the figure revealed something that mattered. Each of the six figures has a written set of answers in the notebook and report.

---

# Slide 9

My individual contribution focused on the path from evidence to communication. I recorded team decisions and kept the rationale visible. I consolidated the report so that the analysis, figures and limitations followed one sequence. I worked on the F5 interpretation with our analyst and on the annotation with our developer. My most important editorial decision was to remove any sentence that made the association sound causal. I also shaped the slide narrative, prepared the recording script, and led rehearsal. This work is less visible than building a chart, but it is what prevented the final message from drifting away from the reviewed evidence.

---

# Slide 10

The turning point in my thinking came when the project appeared to have a simple answer. Visitor volume had recovered, so it was tempting to say that tourism was “back to normal.” But the overnight share had fallen, the source-market mix had changed, and occupancy remained slightly below the 2019 average. The more accurate statement became: tourism returned with a different composition. That change was not cosmetic. It changed the title, the sequence of the report, the figures we emphasized, and the conclusion. It also showed me that good storytelling is often the discipline of making a claim narrower until the evidence can actually support it.

---

# Slide 11

Several source problems shaped our process. One month, January 2025, was initially missing from the retrieved hotel series. The team retrieved the file and added it rather than interpolating a value. The 2026 series only covered January through September, so every comparison had to label that year as year-to-date. The Individual Visit Scheme overlapped with the Mainland category, so we kept it as a subgroup rather than counting it twice. None of these were merely formatting issues. Each one could have changed a number, a chart or a conclusion. We wrote the response into the data notes, notebook and report so a reviewer could understand why each decision was made.

---

# Slide 12

We judged success by whether another person could check the work. The final package contains ninety-three aligned months, six analytical figures, four reviewed result tables and a thirty-nine-page report. Our verification script passes twelve checks, including month coverage, table shape, figure dimensions and fifteen headline values. The report links its claims back to the tables and figures, and the public repository exposes the notebook and supporting evidence. I think this is a better definition of success than saying that the presentation “looks complete.” Completion is visual; verifiability is what gives the result value.

---

# Slide 13

The main lesson I take from the project is that good storytelling begins before the slides. If I repeated the project, I would storyboard the report earlier, rehearse the transitions sooner, and automate cross-output checks from the beginning instead of waiting for the final quality pass. I also learned that causal language needs an explicit review step. A phrase such as “visitors drove occupancy” can sound natural while making a claim the data cannot support. My reflection in the report says it simply: good storytelling still follows the reviewed tables. That principle now shapes how I approach both data analysis and presentation work.

---

# Slide 14

I will now show the short technical demonstration. It walks through data collection, cleaning and integration, analysis, and visualization. The demo is designed to make the evidence inspectable rather than merely describe the final result. The final message is the same one I want to leave with you here: volume recovered, the mix changed, and the strong association between overnight visitors and hotel occupancy does not establish causation. Thank you for watching.

---
