# Data Visualization

## Assignment 2: Good and Bad Data Visualization

### Requirements:

- Data visualizations are important tools for communication and convincing; we need to be able to evaluate the ways that data are presented in visual form to be critical consumers of information 
- To test your evaluation skills, locate two public data visualizations online, one good and one bad  
    - You can find data visualizations at https://public.tableau.com/app/discover or https://datavizproject.com/, or anywhere else you like! 
- For each visualization (good and bad):  
    - Explain (with reference to material covered up to date, along with readings and other scholarly sources, as needed) why you classified that visualization the way you did.
      ```

Bad visualization - F1 Chart - https://public.tableau.com/app/profile/vivien.lee88/viz/Formula1ConstructorsRadialBumpChart/Dashboard1
Good visualization - Dyslexia - https://public.tableau.com/app/profile/jennifer.cook/viz/Dyslexiaabattlewithwordsandself-worth/DyslexiaWordsandSelfWorth 

Classification (why it's bad):
I'd classify this one as a bad data visualization. It looks really cool, the dark background and bright colours make it eye-catching. In the intro lecture we covered three qualities of data visualization: aesthetic (is it nice to look at), substantive (does it show the data honestly and accurately), and perceptual (can you understand the message). This chart is high on aesthetic but falls apart on the other two. The main problem is you can't actually read it. It's a radial bump chart, which is a rare chart type, and the course notes that rare types make people work harder just to figure out how to read it (extraneous cognitive load). The years run in a circle around the outside instead of a straight line, so they're hard to read and hard to compare season to season. When I tried to follow one team across the years, I kept losing the line because they all tangle together in the middle. The colours don't help. There are about 16 teams in the legend and a lot of them look the same. The reds blend together, so do the greens, and there's a black line on a black background that basically disappears. So you can't tell teams apart, which is also an accessibility problem. The biggest issue for me is there's no scale. The description says the chart tracks ranking and total championship points, but there's nothing to measure against, so you can't read an actual points value off it. That fails the substantive quality, it isn't honestly showing the data if you can't interpret it. At the bottom of the chart it does cite its source (statsf1.com) but the info should be on the chart to begin with. 

Classification (why it's good):
I'd classify this one as a good data visualization. It's an infographic about dyslexia, and it works because it tells a clear story and personal narratives. The best part is the simulation in the top corner. It scrambles the text so you experience what reading feels like for someone with dyslexia. A normal chart can't do that. It builds empathy, which fits the course's focus on accessible and equitable design. It also uses circles to show how many people are affected, with only 1 in 20 identified. Seeing the dots makes the proportion easy to grasp at a glance, way easier than just reading a number. That's lower cognitive load. On top of that, it gives famous examples like Agatha Christie and Edison, plus a quote, which fights the stigma and tells a story. It's not neutral, it's clearly advocating, but the course says that's fine. A visualization can be persuasive and still be factual. 

      ```
    - How could this data visualization have been improved?  
      ```
Improvements (for the bad one):
The first fix would be to drop the circle and lay it out horizontally on a straight axis with a real scale. The course points out that position along a straight line is easier to read accurately than position around a circle. A normal left-to-right bump or line chart would let you follow each team across the seasons and actually read their points, which is the whole thing the chart claims to do. The second fix is the colours. Use a colours where every team is clearly different, with enough contrast that nothing disappears (no black line on a black background). Labelling the lines directly instead of leaning on a 16-team colour legend would also make it much easier to tell which F1 team is which. 


Improvements (for the good one):
One thing I'd change is that it's a bit busy. There's a lot going on, so cutting back some of the decoration would let the actual data stand out more and lower the effort it takes to read. The other thing is the statistics. Some of the strong claims, like the percentage of people in jail or the dropout rate, don't show a source. Every stat should be cited so people can trust it. The course calls this provenance rhetoric, it signals the visualization is trustworthy and makes it more convincing.
    
      ```
- Word count should not exceed (as a maximum) 500 words for each visualization (i.e. 
300 words for your good example and 500 for your bad example)

### Why am I doing this assignment?:

- This assignment ensures active participation in the course, and assesses the learning outcomes
* Apply general design principles to create accessible and equitable data visualizations
* Use data visualization to tell a story

### Rubric:

| Component               | Scoring   | Requirement                                                 |
|-------------------------|-----------|-------------------------------------------------------------|
| Data viz classification and justification | Complete/Incomplete | - Data viz are clearly classified as good or bad<br />- At least three reasons for each classification are provided<br />- Reasoning is supported by course content or scholarly sources |
| Suggested improvements  | Complete/Incomplete | - At least two suggestions for improvement<br />- Suggestions are supported by course content or scholarly sources |

## Submission Information

🚨 **Please review our [Assignment Submission Guide](https://github.com/UofT-DSI/onboarding/blob/main/onboarding_documents/submissions.md)** 🚨 for detailed instructions on how to format, branch, and submit your work. Following these guidelines is crucial for your submissions to be evaluated correctly.

### Submission Parameters:
* Submission Due Date: `23:59 -  2026-06-09`
* The branch name for your repo should be: `assignment-2`
* What to submit for this assignment:
    * This markdown file (assignment_2.md) should be populated and should be the only change in your pull request.
* What the pull request link should look like for this assignment: `https://github.com/<your_github_username>/visualization/pull/<pr_id>`
    * Open a private window in your browser. Copy and paste the link to your pull request into the address bar. Make sure you can see your pull request properly. This helps the technical facilitator and learning support staff review your submission easily.

Checklist:
- [ ] Create a branch called `assignment-2`.
- [ ] Ensure that the repository is public.
- [ ] Review [the PR description guidelines](https://github.com/UofT-DSI/onboarding/blob/main/onboarding_documents/submissions.md#guidelines-for-pull-request-descriptions) and adhere to them.
- [ ] Verify that the link is accessible in a private browser window.

If you encounter any difficulties or have questions, please don't hesitate to reach out to our team via our Slack. Our Technical Facilitators and Learning Support staff are here to help you navigate any challenges.
