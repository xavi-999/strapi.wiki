# Grade E (from A-F)

Strapi's artefacts proved to be extremely difficult to analyze and work with.

Here are some issues our team find while trying to aid the maintenance of this project:


## The project’s folder structure was very misleading.

<img width="286" alt="image" src="https://github.com/xavi-999/strapi/assets/128484119/ef28ef67-4a61-4cb8-99a6-674ca050ea96">

This caused finding the class responsible for some of the issues to be solved **very difficult**. The structure is very branched and each of the branches has even more repetitive branched folders. For example, inside this `core` directory there is a folder called `email`. What is this for? It is not clear enough for a developer which has never touched this code. As a matter of fact, if the `email` folder is opened there is a whole new ramification (maybe a new application) inside.

<img width="282" alt="image" src="https://github.com/xavi-999/strapi/assets/128484119/63b99185-ebbf-48ce-8752-9ecfd5a28019">

Undoubtedly, this delayed the maintenance of the system and proved to be very demotivating at times, since finding the root causes for the issues was **highly misleading**.


## There were no clear indications (README) on how to contribute for the desired fix of the issues.

Eager to explore and contribute, our team found themselves lost when figuring out** how or where **to actually tackle the issues at hand. There is absolutely no documentation about this and there are multiple branched applications inside the repository making it even harder to figure which one was the elected to deal with for the issue being discussed.


## The variables used in the code were not explicit.

## A lot of Comments present

This is definitely a messy **technical debt** stacked over time. This **bloats** classes indefinitely. Each of the classes the team was eager to explore had at least **2-3 big comments**, disrupting the flow of code readability. 

<img width="795" alt="image" src="https://github.com/xavi-999/strapi/assets/128484119/9d40287c-cc46-4c96-960a-6ed877383fc3">

As a matter of fact, most of these comments were redundant, purely a **code smell**.

