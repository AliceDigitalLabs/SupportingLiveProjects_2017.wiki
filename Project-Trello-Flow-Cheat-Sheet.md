# Trello Boards
Use the Trello boards, to get you to an MVP [estimate](https://github.com/TheUrbanWild/WildLogging/tree/master/docs/proposal) which fits your [budget](https://github.com/TheUrbanWild/WildLogging/tree/master/docs/budget)

We use the following Trello Boards:

1. Project Overview
1. Discussions
1. UserStories
1. Features
1. Investigations
1. Implementations
1. Design
1. Tasks

Depending on the complexity of the project, each board can be the parent to a number of child boards.
There are no hard and fast rules about how the boards are used. It's up to you as a team to work out what suits.

...however, here's a guide!:

## [Project Overview](https://trello.com/b/rRl2fKYh/the-urban-wild)
Use this board as the 'Front Door' to your project. Use it to tell people where to find important resources; the brief, people, repos and other boards in the project.  
Beware privacy!

## [Discussions](https://trello.com/b/MBuUGKPx/discussions)
Used as an informal board where people discuss ideas without cluttering up other boards. Ideas can be linked to later.

## [User Stories](https://trello.com/b/NE72yJ87/userstories)
Used to define avatars who mirror real-life users actually use your future product.  
Use one card to describe one process a character or characters will use.  
Use it to shake out good ideas, UI, interactions etc.  
IMAGINE the product being used, and the parts which interact with the characters.

## [Features](https://trello.com/b/kt11GZlL/features)
Use these boards with the brief and your user stories to describe the features of the MVP which your users interact with. 
 
Layer your description to include the business layer.

Be careful of the boundaries of your description. You are describing a UI (if required) and business objects and processes.
Stop as soon as you hit a technology boundary.

If your product is an app, for example, describe the UI which your characters will use as they perform their actions.

For example:
`CasualUseApplication` - a mobile web application to create observations of wild life.  

Contains:  
* `CasualUse:Homescreen` - the main screen


Contains:  
* `CasualUse:WildInputBox`
* `CasualUse:LogItButton`

`CasualUse:WildInputBox` - holds the name a of a species. When the user types, invokes the `WildLifeSuggestionProcess`, which contacts the `CasualUseAPI` and returns a set of `Living Thing`s.

This describes some UI, the way it interacts, some of the data model and some sort of online service.

It's not describing ANY form of implementation.

## [Implementations](https://trello.com/b/4Ho1KMNu/implementations)
The features board is largely abstract. It has no idea of the technologies which are going to be used to fulfil the user stories. This is where the Implementations board comes in.
Drill down through the features, from the top-level to the bottom. For each new feature having an ambiguous implementation, you need to define one.

For example: 
The [brief](https://github.com/TheUrbanWild/WildLogging/blob/master/docs/brief/brief.md) has described a web-page which a casual user can use.

There is no further definition, so it's up to us. We want to use GitHubPages for this. So we flag an [investigation](https://trello.com/c/v9WG3Nzi/3-2-can-we-use-github-pages-for-this) to find out if it's suitable.

## [Investigations](https://trello.com/b/QxX9dY1H/investigations)

The Investigations board is a list of investigations to be done to ensure that the team has enough understanding of the technologies it will use, to be able to make an estimate. When an investigation goes into the board, it goes into 'To Do'. 
Someone needs to be assigned to it. That's the job of the [TechLead](https://github.com/AliceDigitalLabs/SupportingLiveProjects_2017/wiki/Setting-up-your-team). When assigned, the team member puts the investigation into 'Pending'. When they have completed it, it goes into 'Done'.
Investigations need a conclusion, and ideally some code, supporting it.


## [Implementations]()








 



