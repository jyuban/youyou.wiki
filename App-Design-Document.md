# Objective
Help users learn Japanese language effectively and quickly with fun.

# Audience
Japanese language learners who will recite words.

# Experience
There are two ways of learning. First is learning new words, and second is challenge for testing whether users remember those words.

In the learning new words part, users will be required to associate the word's meaning and its pronunciation. 
After tapping the screen the word's explanation and pronunciation will be displayed. Then users can decide whether they remember the word or not. If they don't remember the word, they choose the NO button and comes the next word. All the not-remembering words will be collected and be displayed according to the rule of memory curve.

In the second challenging mode, users will start quiz which covers the recent learned 10 words. Their answering speed is recored and show them result after they answer the quiz. After they finish the quiz, the total result will be displayed and they can share it to their friends. The user can earn gold if their answers are totally right. If user can get into rank 3 calculated by velocity, he/she will get extra gold as reward.


# Technical

## External Services

Social media login

Share url into social media(Wechat&weixin)

Ranking

## Screens

### First Layer

#### Road Map Screen

On the left side. Player can swipe right to enter this screen.

There is a road map extending forward. The user will drive a nice Japanese-style car and move to the challenge place.

Those places are divided by well-known Japanese cities, sightseeings, etc. When the user achieves the goal, the place will be covered by a stamp. Otherwise it will display the user's result as "9/10".

There is also a back button so player can choose another journey.


#### Start Screen

This is the main navigation screen. When player start the app, it will be displayed first. It includes these features:

Player Status

Start learning button

Start quiz button

Special quiz button

#### Configuration Screen

It includes the following features:

1. Registration
   
    Tell non-register users to sign up to get internal currency. 

    After registered, display the user's social icon and name.

2. Statistics (Player's efforts and rewards)

    A cumulative chart to show how many words player got right answers everyday

    A cumulative chart to show how many words player got wrong answers everyday

3. Payment

    Products list and buy button

    Give author a reward button -> Rewards list and implement reward button

4.  Options

    Configuration of effect sound, music, etc

5. Contact Me

    A window to get users' feedback

6. Comment this app on App Store (Text)



### Secondary Layer

#### Learning Screen

At first, show word and sentences only and a text to instruct users to remind of its pronunciation and its meanings.

After tapping the screen, users will see the word's Chinese and Japanese explanation, the sentences' translation and listen to its pronunciation.

Then display a remembered button and an unconfident button.

If unconfident button is selected, the word will be displayed after other words are displayed. 

After all the words are learned, the start quiz button will be displayed on the screen.


#### Quiz Screen

Show the word as a title and then four options on the below. Players will select one answer.

After player selected one, it comes the next word quiz.

If time passed five seconds, the × mark will come out and turns into the next word quiz.
 
After the quiz is finished, the result screen pops up.


#### Result Screen

When player clear one quiz, the quiz result popup will show. In this popup, it includes the following features:

1. Player's accuracy

2. cartoony character to reflect the motion. Show smile face if the accuracy is 100%, else show a crying face.

3. Player's velocity of answering

4. For registered players, player velocity Rank among his/her friends

   For non-register players, show a text to tell that after registration, he/she can see his/her rank among friends. 

5. For registered players, show share your result button

   For non-register players, show a button to login with Weixin

6. Back to learn button

7. If failing the quiz, show retry quiz button. 

   If winning the quiz, show continue next quiz button. 

8. Back to main menu button


#### Book List Screen

Books list includes test-oriented books such as N5~N1, and extended topics books on traveling, sports, animations, dramas, etc.

After tap one book, it will switch into Road Map Screen.


#### Status Screen


#### Payment Screen


#### Contact Me Screen


#### Options Screen


## View/View Controllers/Classes

MainViewController
RoadMapViewController
ContentViewController
OptionViewController

## Data Models

WordTank

id, Spell, ChineseDefinition, JapaneseDefinition, EnglishDefinition

PlayerProfile

PlayerRank?




# MVP Milestones