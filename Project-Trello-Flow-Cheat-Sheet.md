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

If your product is a Mobile App, for example, describe the UI which your characters will use as they perform their actions.

For example:
`SurveyBuilderMobileApp` - a mobiel application to create surveys.  

Contains:  
* `SurveysMain` - the main screen

`SurveysMain` - main screen to list and create surveys.   

Contains:  
* `SurveysMain:SurveysList`
* `SurveysMain:AddSurveyButton`

`SurveysMain:AddSurveyButton` - invokes the `SurveyCreator`:

`SurveyCreator`- Allows the user to create `Survey`.  

Contains:
* `SurveyCreator:SurveyNameField`
* `SurveyCreator:CreateButton`

`SurveyCreator: SurveyNameField` - allows the user to define `Survey:name`

This describes some UI, the way it interacts, and some of the data model.

You can also describe an online service:
```
The Survey API is a Remote RESTful Service
```
(this comes from the brief, or early discussion)

```
The SurveyCreator sends the Survey to the Survey API.
```








 



