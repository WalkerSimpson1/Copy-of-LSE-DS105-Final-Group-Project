# Walker's personal reflections             
## Section 1 - My major contributions               
**Main Branches**               
[Website Branch Part.1](https://github.com/lse-ds105/group-project-no-nan-left-behind/tree/starting-website)                
[Website Branch Part.2](https://github.com/lse-ds105/group-project-no-nan-left-behind/tree/Finishing-Website)               
[Expanding data + integrating director gender data](https://github.com/lse-ds105/group-project-no-nan-left-behind/tree/fix-nb02-conflicts)              

**Most significant commits/pull requests:**     
[Expanding data + Sqlite attempt](https://github.com/lse-ds105/group-project-no-nan-left-behind/commit/bb108480cd209aabaaac2b4fa10ef331bcd5384b)        
- Here I added genre and box office to the processed data csv (we did not have the sql at this time)
- I also attempted to add an sqlite database in this commit, but was having issues with understanding how connecting foreign keys work and the different types of data sqlite allows, so Ishan took over creating the sqlite database.      

[Removing redundant genders csv](https://github.com/lse-ds105/group-project-no-nan-left-behind/commit/2c06183ddc6f6794ef319217396992fcef6df03a)     
- By moving the gender sorting code made by oscar into the csv creation done by nathan, and modifying a few cells so they matched, I removed the need for a second csv file focused entirely on gender, and allowed gender to be added to Ishans sqlite database which fetched from the processed csv (movies_merged.csv).      

[Starting the website](https://github.com/lse-ds105/group-project-no-nan-left-behind/commit/8b4fab0cbbd70dc9539c7ba49588663864bd352a)       
- Creating the foundation for the website (fonts + HTML Boilerplate) was not technically complicated as I learned some HTML while creating my portfolio website, but I'm listing it as significant because it is what the website rests on, and when I started creating the website.        

[Starting the individual insight pages](https://github.com/lse-ds105/group-project-no-nan-left-behind/commit/e3fbcf2709d40dfd0ee2532283950e188e6d00ac)      
- Here's where I started to setup the insight pages         
- The commits where I fixed issues with a distracting scrolling function via adding `overflow: hidden` in the css background ruleset, added the static function to the entire website, and fixed minor stuff, - which combined are vastly more important - are scattered, so I'm choosing this baseline one as significant.       

[The transition effect](https://github.com/lse-ds105/group-project-no-nan-left-behind/commit/2778d9c85e2df2002d05d8c11c0567754862ac6d)        
- The addition of the first two transitions are in the commit before this, however the last video and the actual code for the transition effect are in this commit      
- I put it as significant because I think it ties the website together       

[Removing the data processed folder from gitignore](https://github.com/lse-ds105/group-project-no-nan-left-behind/commit/29303a1cc30edcf530a4a1ba3960aecfc8abe632)
- We were not able to see the data processed folder in main, and I found that somebody had put in in gitignore

[Adding a TLDR Section in gold for better communication](https://github.com/lse-ds105/group-project-no-nan-left-behind/commit/574699dd2768afd8b977dde7079753451c335e1b)

### What I implemented:
Creating the website was my main role.       

To create the homepage (index.html) I came up with a theme for the website - which is b&w + silent movies -, and pulled the background images from pinterest. Finding the right fonts for the theme was relatively easy using google fonts - I went with a Looney Tunes/Cursive font and a Western font. Implementing the buttons that direct you to each insight was more technical, where my past HTML/css experience with `:hover` and HTML elements + attributes helped me. One new thing I did was use rem instead of px for font sizes, which I used https://www.sitepoint.com/understanding-and-using-rem-units-in-css/ as a guide.       

To create the index pages I followed the theme, and chose a background for the dialogue section in silent films. I talked to Oscar who was in charge of the insights about whether he was using graphs or tables. After finding that we were only going to use graphs, I created spaces to insert the images and descriptions Oscar created so that when he did finalize his insights they could be seamelessly put into the project website. My experience with layout and box-model css properties helped me with the differently sized graphs and text amounts.      

Adding the genre, box-office, and gender columns to movies_merged using the pandas and json library was an implementation of mine as well. This directly facilitated Ishan's addition of the same columns to the sqlite database, and Oscars exploration of genre and gender as factors that influence the decisions of imdb audiences and tomatometer + metacritic critics.       

Furthermore, this was not my direct implementation, but after adding genre I created a github Issue which reccomended to Oscar examining how tomatometer and metacritic critics differ on their ratings of genre, using imdb audience ratings as a baseline. This reccomendation was then used to create our third finalized insight.        

Finally, I changed the titles of the graphs to convey the insights rather than describing axes.       

### Challenges and solutions:      
Some large challenges I came across where       

## Section 2 - Learning Integration     
Here are the specific ways where in this project I adressed issues raised with my mini project 1 and 2:      

Issue (Mini-Project 1): "Your findings summary could have been more specific. Instead of broad framing like 'my visualizations did not produce insights', you could have stated one concrete measured pattern"      
↓                   
Solution: In this project I collaborated with Oscar and Ishan to ensure that the insight descriptions and final report clearly stated the pattern measured, and changed the graph titles to actual insights. Furthermore, I asked Oscar to communicate his entire methodology with me while I was looking at his insights, which partly led to his reflection at the end of Nb03.       

Issue (Mini-Project 1): "Failed to notice -9999 values representing missing data"                  
↓               
Solution: While I was adding box-office to the dataframe csv, I made sure to include errors = coerce so that movies without box office data were still kept in ....                
`merged_df["box_office"] = pd.to_numeric(           
    merged_df["box_office"].str.replace(r"[$,]", "", regex=True), errors="coerce"`          
Furthermore, I used Claude to parse through movies_merged to examine how many movies did not have box office data, which was determined to only be 27 out of 806, so 96.7% data fill.               

Issue (Mini-Project 2): "In NB03, you stay close to the two final insights without documenting a wider analytical path that led to them"      
↓                   
Solution: In [This issue](https://github.com/lse-ds105/group-project-no-nan-left-behind/issues/32) I expanded the range of the insights with Oscar, and in this project I made sure that more data points (genre and box office) where included in the database so that the analytical path of what effects movie scores could not be hindered by any ommitted variables.



