# ADS Portfolio - Donna van Grunsven

>Tijdens mijn Software Engineering studie heb ik wat gelezen over machine learning, A.I. en natuurlijk Data Science in het algemeen, maar ben hier nog nooit direct mee in aanraking gekomen. Voor mij was dit daarom ook de voornaamste reden om deze minor te kiezen. Het afstuderen komt steeds dichterbij en ik vond het belangrijk dat ik tegen die tijd zo veel mogelijk domeinen binnen de software ontwikkeling te verkennen. 

In deze portfolio licht ik mijn werkzaamheden toe en wat ik tijdens de minor heb gedaan/geleerd binnen het vakgebied data science.

# Inhoudsopgave
- [Courses](#Courses)
  * [DataCamp](#DataCamp)
  * [Jupyter Notebooks](#Jupyter-Notebooks)
- [Domain knowledge](#Domain-knowledge)
  * [Literature](#Literature)
- [Predictive models](#Predictive-models)
  * [Random Forest Classifier](#Random-Forest-Classifier)
- [Data visualization](#Data-visualization)
- [Data preparation](#Data-preparation)
- [Data collection](#Data-collection)
- [Evaluation](#Evaluation)
- [Diagnostics of the learning process](#Diagnostics-of-the-learning-process)
- [Communication](#Communiation)
   * [Presentations](#Presentations)
   * [Summaries](#Summaries)
   * [Paper](#Paper)
   * [Mails](#Mails)
 - [Other](#Other)

# Courses

## DataCamp

> In totaal heb ik 17 courses gevolgd. 
> ![Datacamp](https://github.com/DGrunsven/ADS_Personal_Portfolio/blob/main/Datacamp.png)
> 
|Course | 
|--|
|Introduction to Python|  
|Intermediate Python|
|Python Data Science Toolbox (Part 1)|
|Python Data Science Toolbox (Part 2)|
|pandas Foundations|
|Introduction to Data Visualization in Python|
|Statistical Thinking in Python (Part 1)|
|Manipulating DataFrames with pandas|
|Data Types for Data Science in Python|
|Cleaning Data in Python|
|Preprocessing for Machine Learning in Python|
|Merging DataFrames with Pandas|
|Exploratory Data Analysis in Python|
|Hyperparameter Tuning in Python|
|Writing Efficient Python Code|
|Winning a Kaggle Competition in Python|
|Introduction to Deep Learning with PyTorch|

<!-- toc -->
## Jupyter Notebooks

> Zie map: 'Juptyer Notebooks PDF'
- Experiment notebook voor onderzochte features AF week 8
- Bagging notebook ensemble learning method + hyperparameter tuning week 14

<!-- toc -->

# Domain knowledge
## Literature
Voor de paper heb ik begin oktober een soort 'literature review' gedaan over de huidige literatuur die voor ons relevant kon zijn.
![](https://github.com/DGrunsven/ADS_Personal_Portfolio/blob/main/Literatuurlijst_review_01-10.png)
Verder heb ik later in week 13-15 nog nuttige literatuur gevonden voor in de paper.

<!-- toc -->

# Predictive models
## Experiment week 8
Voor de oefening AF heb ik mogelijke features onderzocht voor patiëntgroep 1 en 3 en deze in een experiment gegooid. In dit experiment kijk ik naar het hoogte verschil van sensor 6 en 9, aldus de polsen. 

## Bagging ensemble learning method 
Nadat we het OR-ensemble verbetered  hadden leek het ons nuttig om ook naar andere ensemble learning methods te kijken voor vergelijking. Ik heb toentertijd gekeken naar Bagging, ofwel Bootstrap Aggregating. Initieel kreeg ik de volgende resultaten na het toepassen van de BaggingRegressor(). 
![](https://github.com/DGrunsven/ADS_Personal_Portfolio/blob/main/Predictive_Models/Bagging1.png)

Later zijn de hyperparameters nog getuned. **TODO**
<!-- toc -->

# Data preparation
In week 12 heb ik samen met Emma en Jasmijn de volledige dataset geknipt en gecleaned. Ik heb category 3 gedaan voor alle oefeningen en groepen. Nadat we experimenten hadden uitgevoerd kwamen we tot de conclusie dat er veel ruis en protocol in de dataset zat. Door dit te knippen en transformeren zorgden we ervoor dat we niet het protocol aan het meten zijn. 

![](https://github.com/DGrunsven/ADS_Personal_Portfolio/blob/main/Data%20Visualization/Data_clean_prep.png)
<!-- toc -->

# Data visualization
Samen met Tim heb ik in week 7 gewerkt aan de visualisatie van het verschil van de Z waarde (hoogte) van de armen bij het uitvoeren van bewegingen. Deze zijn door middel van Matplotlib geplot. Aan de hand hiervan konden we de symmetrie van bewegingen met name de pols- en armpunten beoordelen. Dit was vooral om te visualiseren of het nuttig was om het hoogte verschil van bepaalde features te onderzoeken. Later heb ik een experiment gemaakt op basis van hoogte verschil over de polspunten om patiëntgroep 1 van 3 te onderscheiden tijdens de AF oefening.

![](https://github.com/DGrunsven/ADS_Personal_Portfolio/blob/main/Data%20Visualization/DV_z_sensor.png)

In week 10 heb ik met Emma gekeken naar de acceleratie van de elleboog vergelijkingen over de verschillende categoriën. Deze plotjes hebben we opgeschoont naar bruikbara data. Emma keek naar groep 1 en 2 en ik heb groep 3 en 4 bekeken. Na analyseren het bleek dat voor oefeningen AB en AF deze feature misschien interessant zou zijn om categorie 1 van de rest te onderscheiden, is dezelfde steekproef voortgezet voor oefening EL. De resultaten komen vrij erg overeen, behalve dat er twee twijfelgevallen liggen in categorie 1. Aan de hand van ons onderzoek zijn later nog features aan de set toegevoegd die acceleratie en snelheid meten tijdens het uitvoeren van oefeningen.  
![](https://github.com/DGrunsven/ADS_Personal_Portfolio/blob/main/Data%20Visualization/Plot_acc_vec.png)

<!-- toc -->

# Data collection
Op 2 decemember hebben wij als Ortho groep de fysiostudenten van Hogeschool Leiden geholpen met hun protocol. We hebben allemaal verschillende oefeningen uitgevoerd voor de camera voor data collectie. 

<!-- toc -->

# Evaluation

<!-- toc -->

# Diagnostics of the learning process

<!-- toc -->

# Communiation
## Presentations
| Presentatie| Datum |
|--|--|
| Week 1 | 07-09-2020 |
|Week 7|12-10-2020|
| Week 12 Public Presentation |27-11-2020 |
> Voor de Powerpoints zie map: Communication/Presentations

## Summaries
Tijdens meetings met Jeroen, Tony en Erwin heb ik notulen gemaakt. Deze staan in onze Teams map. 
![](https://github.com/DGrunsven/ADS_Personal_Portfolio/blob/main/Communications/Meetings_notulen.png)

## Paper
Wegens mijn vorige universitaire achtergrond zal ik een grote rol spelen in het schrijven van de paper. Voor het team heb ik de huidige opzet gemaakt:

* Abstract
* Introduction
* Literature Review
* Methodology and frameworks
* Results (toegepaste models etc)
* Conclusion
* Future research
* References

Tijdens de eerste paar maanden heb ik voornamelijk gefocused op de literature review. Deze is later bij het aanpassen van de structuur opgedeeld en verwerkt in andere hoofdstukken. Verder heb ik de volgende hoofdstukken in de paper geschreven:

- Introduction
- FOB
- Literature review (later verwerkt in andere hoofdstukken) 
- 5c III Bagging
- Proofreading en zinnen verbeterd

## Mails
Ik ben van OrthoEyes de contactpersoon en verantwoordelijk voor het plannen voor meetings van buitenaf. Dus wanneer wij bijvoorbeeld meetings wilde inplannen met de fysiotherapie studenten of Jurriaan de Groot. 

![](https://github.com/DGrunsven/ADS_Personal_Portfolio/blob/main/Communications/Mails/Groep2_RF1.gif)

>Gifs van alle gezamelijke bewegingen die de patientgroepen uitvoeren voor de studenten fysiotherapie
<!-- toc -->

# Other

<!-- toc -->