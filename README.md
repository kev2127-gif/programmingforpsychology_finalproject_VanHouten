**Delayed Discounting Task**

**Summary:** This experiment aims at understanding the decision making of individuals with alcohol use disorder when they are presented with stimuli that are associated with alcohol, both directly and indirectly. The participants will go through two delayed discounting tasks: a control trial with no stimuli immediately followed by a trial with stimuli in between each choice task. The results 

**Background:** This experiment will measure decision making specifically amongst individuals with alcohol use disorders. Decision making is essential to understand specifically within the context of alcoholism because research has shown that long term alcohol use can shrink the areas of the brain that handle decision making (Le Berre et al., 2020). Further impairment of decision making controls in the brain has the potential to further exacerbate poor decision making surrounding substance use. 

**Hypothesis:** I hypothesize that when participants see the images associated with alcohol consumption in between decisions, they will choose the immediate reward more frequently. 

**Task Design:** 

<img width="440" height="248" alt="image" src="https://github.com/user-attachments/assets/a5503969-1db7-481b-88e5-33ac5ce3e12d" />

**Installation:** To run this experiment, you will need PsychoPy Standalone 2024.2.0 or newer and Python 3.10 or 3.11. The packages will be listed in the requirements.txt. Please install PsychoPy as the instructions as the guide outlines. 

**How to Run the Experiment:**

Please follow these instructions: 
1. Make sure that you have the necessary programs on your computer (PsychoPy, Python, Google Colab)
2. Download the stimuli csv file containing the list of images. It can be found in "stimuli".
3. Download & unzip the zip file of the images. It can be found in "stimuli".
4. Download the OffersA & OffersB csv files found underneath "conditions".
      **Please note that the files (stimuli.csv, OffersA.csv, OffersB.csv, and unzipped images) must all be in the same location as the PsychoPy Project!!**
6. Enter the code into your PsychoPy coder view.
7. Run the code. The experiment will ask for a participant number and age.
8. To exit the code at any time, press Esc. 
9. Locate the generated sub-<ID>_results.csv

**Data Dictionary:**

<img width="240" height="268" alt="image" src="https://github.com/user-attachments/assets/46c11080-e52b-4365-b4cd-d0dd7bc94fac" />


**How to Run the Analysis:**

1. Upload the output csv file into the analysis code.
2. Run the code through all of the steps (includes replacing categorical variables, finding descriptive statistics, identifying missing data & outliers, saving the output as cleaned data).
3. Locate the cleaned data csv, and read it back into the code. It will be saved under the name "cleaned_data".
4. Run the new, cleaned data through the plotting codes that will create your outputs. 

**Results:**
<img width="1725" height="1381" alt="block_choices_proportion" src="https://github.com/user-attachments/assets/9bdd1cc0-fee5-422f-a2d6-082a55478718" />

This bar chart shows a dramatic shift in choice behavior between the two blocks. In the first block (without the image cue), the participant mostly selected the delayed option. In the second block (with the image cue), the participant shifted towards choosing the immediate reward almost entirely. 

<img width="1725" height="1381" alt="delay_discounting_choices" src="https://github.com/user-attachments/assets/716728f1-18a0-44e3-b4cd-e009f180c26d" />

This scatter plot shows that immediate choices (shown in red) ten to cluster at slightly higher immediate values which is expected. A larger immediate reward makes waiting for a marginally bigger or even smaller award less appealing to a participant. There is pretty significant overlap, meaning that the participant selected the immediate reward for very high offers in the first block while they picked the immediate offer for much smaller rewards in the second block. 


**References:** 

Berre, A. L., Rauchs, G., La Joie, R., Mézenge, F., Boudehent, C., Vabret, F., Segobin, S., Viader, F., Allain, P., Eustache, F., Pitel, A., & Beaunieux, H. (2014). Impaired decision-making and brain shrinkage in alcoholism. European Psychiatry, 29(3), 125–133. https://doi.org/10.1016/j.eurpsy.2012.10.002
