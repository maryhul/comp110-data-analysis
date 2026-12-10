---
# Do not edit the text between these lines!
layout: default
---

# The Influence of Previous Programming Experience on Course Difficulty in COMP 110

## Introduction

Students enter COMP 110 with varying levels of programming experience. The purpose of this project is to investigate the relationship between previous programming experience and perceived course difficulty to determine whether additional beginner-level instructional resources could benefit students.

## Methodology

I combined survey responses from both COMP 110 instructors and filtered out responses with missing or invalid data. I then analyzed previous programming experience and perceived course difficulty using Python and Seaborn.

Three visualizations were created to examine the distribution of difficulty scores, average difficulty scores, and the percentage of students reporting high course difficulty.

## Visualization 1: Distribution of Course Difficulty

<img src="static/imgs/graph1.png" alt="Distribution of course difficulty" width="600" style="max-width:100%; height:auto;">

The box plot demonstrates that students with less programming experience generally reported higher difficulty scores. Students with over two years of programming experience reported a median difficulty score of approximately 2 out of 7.

## Visualization 2: Average Course Difficulty

<img src="static/imgs/graph2.png" alt="Average course difficulty" width="600" style="max-width:100%; height:auto;">

Average perceived difficulty decreased as previous programming experience increased. Students with little to no programming experience reported an average difficulty score of approximately 4.5 out of 7, compared to approximately 2.2 out of 7 among students with over two years of experience.

## Visualization 3: Percentage of Students Reporting High Difficulty

<img src="static/imgs/graph3.png" alt="Percentage reporting high difficulty" width="600" style="max-width:100%; height:auto;">

High difficulty was defined as a difficulty rating of 5 or higher on the seven-point scale.

| Previous Programming Experience | High Difficulty |
| --- | --- |
| Less than one month | 54.0% |
| 2–6 months | 35.9% |
| 7–12 months | 19.2% |
| 1–2 years | 14.3% |
| Over 2 years | 0.0% |

These results suggest that students with minimal programming experience may benefit most from additional instructional support.

## Conclusion and Recommendations

All three visualizations demonstrated a consistent negative relationship between previous programming experience and perceived course difficulty.

Based on these findings, I recommend that COMP 110 provide additional optional beginner-level programming exercises, guided practice problems, and introductory review materials.

## Limitations

Perceived difficulty is subjective and may be influenced by academic workload, study habits, and access to instructional support. Differences in sample sizes between experience groups may also influence the results.

Although the findings demonstrate an association between programming experience and perceived difficulty, they do not establish causation or directly measure the effectiveness of additional instructional resources.

## Implementation Considerations

Developing additional resources would require time and effort from the instructional team. However, providing optional beginner-level materials could improve course accessibility while maintaining current academic expectations.
