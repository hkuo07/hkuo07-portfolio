| [home page](https://cmustudent.github.io/tswd-portfolio-templates/) | [data viz examples](dataviz-examples) | [critique by design](critique-by-design) | [final project I](final-project-part-one) | [final project II](final-project-part-two) | [final project III](final-project-part-three) |


# The Hidden Taste

*Do our movie habits really reflect our preferences?*

## The final data story

My final project, *The Hidden Taste*, explores whether the movie genres users interact with most frequently are actually the ones they enjoy most. If recommendation systems rely heavily on user engagement, could some of users' interests be overlooked?

Since the MovieLens 32M dataset does not provide viewing time or clickstream data, I used rating frequency as a proxy for user engagement. By comparing rating frequency with average ratings across movie genres, this project explores the gap between user behavior and preferences to identify potential hidden tastes.

Building on the initial concept developed in Part I and the user research conducted in Part II, I refined my visualizations and narrative and combined them into an interactive data story using Shorthand.

**[View My Final Data Story – The Hidden Taste](https://carnegiemellon.shorthandstories.com/the-hidden-taste/index.html)**

## Changes made since Part II

After completing Part II, I refined my visualizations and narrative based on the interview feedback. All three participants found the overall story clear and logical, so I decided to maintain the original story structure while focusing on improving readability, reducing visual clutter, and clarifying the analytical methodology.

One recurring theme in the interviews was that displaying too much information could distract readers from the main findings. Therefore, I simplified the visual elements, made important percentages more prominent, and added annotations to strengthen the connections between visualizations.

The following table summarizes the major changes I made based on the user research conducted in Part II.

| Visualization | Feedback from Part II | Changes Made in Part III |
| --- | --- | --- |
| Visualizations 1 and 2 | Improve color choices, clarify subtitles, and reduce visual clutter. | Used consistent colors to highlight Action and Animation while displaying other genres in gray. Refined the titles and subtitles to emphasize the individual example and the main comparison. |
| Visualization 3 | Explore a waffle chart, increase the size of the percentages, and clarify the analytical methodology. | Replaced the stacked bar chart with a 100-square waffle chart, enlarged the key percentages, and clarified the first-ranked genre comparison and eligibility requirements. |
| Visualization 4 | Retain the quadrant structure but reduce unnecessary genre labels. | Retained the reference lines and data points while displaying labels only for Action, Animation, Children, and Fantasy. |
| Visualization 5 | Remove unnecessary percentage labels, adjust the x-axis layout, and connect the individual example to the broader distribution. | Retained the percentage label for the most common outcome, improved the axis layout, and added an annotation identifying the example user with three potential hidden tastes. |

Not every suggestion was adopted exactly as proposed. For example, although one participant suggested reducing the number of genres in the first two visualizations, I chose to retain the relevant categories to provide sufficient context while using color to emphasize the main comparison.

Another participant suggested comparing the top three genres under each measure. However, I retained the first-ranked genre comparison to keep the final story focused. A broader ranking comparison remains an opportunity for future analysis.

## The audience

My target audience remains movie recommendation system designers, including data analysts, data scientists, and product managers working with user behavior data and personalized recommendations.

These audiences are interested in understanding users' preferences and identifying potential interests that may not be captured by existing behavioral measures. Therefore, I wanted my story to communicate not only the analytical findings but also their potential implications for personalized movie recommendations.

During Part II, I interviewed three graduate students with professional backgrounds in supply chain management and web development, business analytics, and project management. Although they may not work directly on movie recommendation systems, their experiences provided relevant perspectives on visual communication, analytical credibility, and decision-making.

Their feedback helped me recognize two important audience needs: the ability to understand the main findings quickly and the ability to evaluate how those findings were produced. For example, one participant questioned whether the percentage of users showing a preference gap was unusually high. This encouraged me to clarify the analytical methodology rather than simply emphasize the percentage.

To address these needs, I used takeaway-focused titles, consistent colors, reference lines, annotations, and interactive tooltips. I also included explanations of the eligibility requirements, the definition of potential hidden tastes, and the limitations of the dataset. These adjustments allow readers to understand the main message while exploring additional analytical details when needed.

## Final design decisions

### Visual Design

One of my main design decisions was to maintain a consistent visual language throughout the story.

I used blue to highlight Action, the example user's most frequently rated genre, and orange to highlight Animation and other potential hidden tastes where relevant. Gray was used for less relevant categories to reduce visual distractions.

Rather than assigning a different color to every genre, I wanted color to serve a specific purpose and guide readers toward the most important comparisons.

I also replaced the original stacked bar chart in Visualization 3 with a waffle chart. The 100-square grid provides an intuitive way to communicate the proportion of users showing a preference gap. Enlarging the key percentages further helps readers recognize the main finding without having to interpret a numerical axis.

For Visualizations 4 and 5, I reduced unnecessary labels and used annotations to emphasize important findings. These changes helped me maintain a balance between providing sufficient information and avoiding visual clutter.

### Story Structure

I retained the original narrative structure developed in Part I because the interview participants generally found it logical and easy to follow.

Instead of introducing the entire dataset immediately, I began with an individual MovieLens user. This example allows readers to understand the difference between rating frequency and average ratings before examining the broader population.

The story then expands to 128,344 eligible users to explore how common the preference gap is. After establishing the broader pattern, I return to the same individual example to demonstrate how potential hidden tastes can be identified. Finally, I present the distribution of potential hidden tastes across the eligible population.

I also used question-based headings and short transitions between visualizations to encourage readers to think about each finding before moving to the next section.

For the final presentation medium, I selected Shorthand to combine narrative text, interactive Tableau visualizations, and cinema-related photography into a continuous scrolling experience. The photographs support the movie theme and provide visual transitions between major sections of the story.

### Analytical Decisions and Limitations

My original research interest was to understand whether the movie genres users interact with most frequently are necessarily the ones they enjoy most.

However, the MovieLens dataset does not provide viewing time or clickstream data. Therefore, I used rating frequency as a proxy for user activity and average ratings as an indicator of users' expressed preferences.

The population-level analysis includes 128,344 eligible users with at least 50 movie ratings. A minimum of five ratings per genre is required when identifying potential hidden tastes to reduce the influence of small sample sizes.

During the development process, I refined the preliminary definition of potential hidden tastes proposed in Part I. The final analysis uses a user-specific rating frequency threshold and personal average rating to identify relatively infrequently rated genres with above-average ratings.

Since movies can belong to multiple genres, a single movie rating may contribute to more than one genre. As a result, the total number of ratings across genres may exceed the number of individual movies rated by a user.

Given the limitations of the dataset, the findings should be interpreted as potential hidden interests rather than definitive evidence of users' actual viewing preferences. Although the findings suggest opportunities for personalized movie recommendations, this project does not evaluate the performance of existing recommendation systems or test an alternative recommendation algorithm.

### Technical Implementation

One of the main technical challenges I encountered during Part III was embedding the interactive Tableau visualizations in Shorthand.

Although the visualizations were successfully published on Tableau Public, the original embed links did not display correctly in Shorthand. I initially used static screenshots as a temporary solution to ensure that the complete story could still be presented.

However, I wanted to preserve the interactive features of the visualizations, particularly the ability to explore additional information through tooltips.

After trying different embedding methods, I successfully embedded all five Tableau visualizations using HTML iframe elements. This allowed me to restore their interactive features without changing the underlying data or visual designs.

This experience helped me recognize that technical implementation is also an important part of data storytelling. Even a well-designed visualization cannot communicate its findings effectively if readers are unable to access or interact with it.

## AI acknowledgements

During Part III, I used ChatGPT as a supporting tool to improve the narrative structure, organize my design decisions, and revise my written content.

I also used ChatGPT to troubleshoot technical issues related to embedding Tableau visualizations in Shorthand and to assist with developing the HTML iframe code.

I reviewed the suggestions and made the final decisions regarding the analysis, visualizations, and presentation of the data story.

## Final thoughts

Throughout this project, I learned that effective data storytelling involves more than presenting analytical results. It requires understanding the audience, making thoughtful design decisions, and organizing information in a way that helps readers follow the story.

One of the most important lessons I learned from the user interviews was that including more information does not necessarily make a visualization more informative. Simplifying colors, reducing unnecessary labels, and adding meaningful annotations can make the same information easier to understand.

I also learned the importance of balancing visual communication with analytical transparency. When one participant questioned the high percentage of users showing a preference gap, I realized that an unexpected finding requires not only a clear visualization but also a clear explanation of how the result was calculated and what it represents.

What I found most interesting was that approximately 97% of eligible users showed a preference gap, while approximately 99% had at least one potential hidden taste. These findings suggest that what users do most often may not necessarily reflect what they enjoy most.

If I had more time to revisit this project, I would like to compare the top three genres under each measure to examine whether the preference gap remains as pronounced under a broader ranking approach. I would also be interested in exploring actual viewing behavior, such as viewing frequency and watch time, to better understand the relationship between user activity and preferences.

Overall, this project helped me understand how data analysis, audience research, visual design, and narrative development can work together to communicate meaningful findings. It also encouraged me to think more critically about how user behavior data is interpreted when designing personalized recommendation systems.

