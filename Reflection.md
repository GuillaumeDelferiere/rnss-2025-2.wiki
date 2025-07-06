# Reflection

## Description of the app
Bookworm helps users to discover, view and manage books. In addition of this personal virtual library management, users can also experience community book sharing system features. 

## Team Brainstorming Process
At the beginning of the project, we started with a group brainstorming session where we had to write 5 ideas for each group's member on a paper and share them briefly. Then we had to pick 2 ideas per person out of the 5 ideas and explain them with more details. We voted for Bookworm which we thought was the best one ! 

## MoSCoW
- Must 
- Should 
- Could 
- Won't

MoSCoW helped us to prioritize our app features. It made our development easier because we weren't wasting on things that weren't useful. 

## Planning Poker
/ 

## React Native Core Concepts 
We used some key concept in our app : 
- **Components** : reusable parts of the UI
- **Props** : passing data
- **State** : dynamic data change between components

## Benefits and Drawback of React Native
One of the benefits was making the app work cross-platform (iOS and Android). 
Another benefit was the fast development because it was easy to quickly create code and test the features implemented.  
We didn't really run into troubles but more specific features could need deeper phone integrations so native could have been better. 

## Data Sharing in React Native
**Parent to Child** : Parents pass data to child components using props. Example : BookList who gives data to Bookcard.  
**Child to Parent** : Children send data to parents through callbacks. Example : Bookcard which calls onAddFavorite(book) in BookList.  
**Distant Components** : Data shared across the app using Context. Example : BookDetails which provides data to BookList when you click on a book.

## State Management
We used useState() to change dynamically data over time. We used it for app settings, user inputs in form and managing UI states.

## Side Effects
useEffect is used to handle fetching data from APIs or storage. We used it for fetching books from the Google Books API or reacting to navigation changes.

## Parallel Development
We worked on different features at the same time by using different GitHub branches. We synced our changes with pull request to make sure to always have the newest version and avoid conflict.

## My Technical Contributions 
I contributed mostly on the profil page of the app. I have worked on the library and the UI of it and the starting point of the Settings page.  
I have also helped for the PowerPoint of the presentation and made the wiki. 

## Handling challenges
When we had to face challenges, we always asked help to the team. Then we would search by group which size would depend of the complexity of the problem for solutions by looking at documentation or asked AI. 

## Perception Change
I had absolutely no previous experience with React native and a few experience with React by doing group's project. I really enjoyed being part of this project with an awesome group ! I think I am also going to develop the skills I have learned here for futures projects ! 