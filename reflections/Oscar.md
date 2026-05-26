# Oscar's personal reflections
## Section 1 - Major Contributions:
**Most significant commits/pull requests:**
- [#11](https://github.com/lse-ds105/group-project-no-nan-left-behind/commit/f98ec8929c94eff5f9ae2d58e1cd39976bfe00df) - Here I created my first 3 insights of notebook 03 which at first read of a processed csv but later was changed to read of the sql. These first 3 insights focus on the change of ratings overtime along with how ratings differ with directors. The 3rd insight takes a brief look at the user critic gap
- [#16](https://github.com/lse-ds105/group-project-no-nan-left-behind/commit/bf8d7b2071cf147c098f9801b3b01fcb5d38df53) - In this commit I created insight 4 and 5 along with their refelctions. This included a total of 3 new visualisations which needed my edits adding gender sorting in notebook 2 to perform.
- [#50](https://github.com/lse-ds105/group-project-no-nan-left-behind/commit/5a2f420dcfea56f215c54c99eaf1ee4ca60961bf) - In this commit, I fully updated all 6 insights to insure they worker correctly and importantly added indepth reflections for each one.

### What I implemented:

I performed the analysis part of the project more specifically created the entirety on NB03. In NB03 I read and cleaned data from the SQLite database and used the processed data and created 6 seperate insights. Firstly for insight 1 I decided to just grasp an understanding of what I could explore further in the project so I created a line plot showing how each different rating metric average score had changed overtime. In insight 2 and 3 I went on to look at how the director influenced the film ratings. For insight 3 I called on the use of the user-critic gap created by a teamate in NB02 and explored how it differed accross each director and then considered the directors specialised genre. For insight 4 I had to contribute to NB02 and add a director gender column by manually picking out 5 female directors and labelling them as so. I went on to compare wether female and male directors experience differenc average ratings or different user critic gaps. I created insight 5 which I created a regression line for to show how the user critic gap has changed overtime. This led me to explore the user critic gap even further in insight 6 but in a different form. Here I explored how the critic ratings of Rotten Tomatoes and Metacritic differed from the audience scores of IMDb for different genres. Throughout all of these insights to create the visuals I used seaborn and matplotlib.pyplot. For each chart I included a written reflection interpreting my findings and linking back to the research question.

### Technical decisions:

The first technical decision I made was to zoom in on comparing directors to see if the director had a large impact on the ratings or if ratings had any biases to any particular director. I decided this as I realised I could later hone in on director gender and explore wether ratings differ depending on director gender which I considered would be a interesting insight. When focusing on just the top 10 directors at first I decided to see if the user-critic gap differed significantly between them in. I done this as I believed the bias from audiences may favour some directors over others which proved to be the case but there was little relationship between this and the type of film the director made.

A very important decision I made is in insight 4 were I chose to compare the top 5 female directors with the top 5 male directors (in terms of films directed). I chose to do this despite the fact that on average individual female directors had directed significantly fewer films than their male counterparts. This is because I wanted to see how ratings differed for the top directors of both genders instead of comparing top female directors to not as established male directors which had similar quantity of films produced.

Another decision I made was to look in depth into the user-critic gap. My teamate created the metric believing it may show interesting results and after testing it out in earlier insights I decided to explore it further in insights 5 and 6. This proved to be a very good technical decision along with the decision me and my teamates made to explore how the critic gap differs with genres. 

### Challenges and solutions:

The biggest issue I faced was that I first pulled data for my visuals from the processed csv as well as the genders csv I created myself. The issue was that I had done this before the SQLite was created and so I had to change my code to pull data from the SQLite instead of the csv. I managed to do this by adding a SQLite table at the top of each of my insights and pulling data from there instead. My teammate Ishaan played a crucial rule in helping me to achieve this as he created the SQLite.

Another major issue I faced was how to attain the genders of the directors. After asking AI it recommended the use of genderguesser code which I found after research is not support in DS105. Therefore I had the challenge of locating female directors amongst the list majority filled with male directors. In order to do this I researched several websites including the IMDb website to find 5 female directors which are widely considered the best by cross referencing between different sites. After doing this I had to pull each name individually from the dataframe which I did in NB02 and then assigned them a gender ID (female). This then allowed me to compare gender in insight 4.

I had an issue at one point with errors in my notebook as it was taking data from the SQLite incorrectly. In this case my teamate Ishaan was crucial in helping me fix my notebook which we spent a long time debugging.

Another issue I had was my first few insights about directors in reality showed very little at first and I need to find a more conclusive story. To overcome this I decided to diverge my attention and focus on the user critic gap which provided a lot more insightful.

## Section 2 - My learning outcomes

Following my mini project 1 advice I was advised to add more detailed reflections on each insight explaining a story behind my thinking. I like to think that the flow of my NB03 shows this as at first I tested the waters looking at a vague insight simply seeing how each rating changed overtime. I then went on from this to explore directors and their impact. After finding little there I examined gender and then from my gender and directors insights I realised that I would find interesting results when further exploring the user critic gap.

I followed advice on variable naming for work in class and ensured my variable names were concise and gave a description of the variable. 

Also from after feedback MP1 I try to ensure that only code that has been taught was used such as my refusal to use the gender guesser code. I also could not produce legends in my early graphs so instead colour coded the bars or included the sample size by the bars. However, in some parts such as my 6th insight I could not find a way to present my data just using code from the lectures and classes.

In this project I learnt my way around terminal commands and git hub to an extent I had not done before. This came as a result of the teamwork aspect and I found it very challenging to limit the amount of conflicts we had when merging. I learnt that perhaps next time working on the files one at a time instead of all at the same time will cause less issues in the terminal when people are trying to git push

(I was one of those who recieved their MP2 feedback late)

