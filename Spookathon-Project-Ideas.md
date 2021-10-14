Welcome to the The-Grim-Repo wiki! We are combining our ideas for Code Institute's 2021 Spookathon in this Wiki :) Please feel free to add your favorite idea to this list so the team can vote!


| Theme              | Description              |  Key Features | Other |
| -------------------| -----------------------  | ------------  | ----- |
|**Horror Support:** | An online forum, where users can seek relief after encountering a spooky experience (like running away from a monster) |<ul><li> Chat-box with automated answers (loaded from a JSON file) </li> <li> Disguise engine: Allows the user to pick a disguise, by having them select one from a list of options (with one option leading to a funny, 'GDPR error' page) </li> </ul>  | Can use Json like response table based on user input, e.g: <ul><li>Please tell us which killer/monster you need assistance with? 1) Myers 2) Werewolf 3) Javascript</li><li>Based on user response, feedback progress until user is asked to use their webcam to take a snapshot and add it to the Disguise engine...if user has added several survival based inputs, they survive, disguise worked. If not, then the Horror Support company have just had a GDPR breach where they have sent the location and image of the user to the killer......</li></ul> |
| **Ouija Board**    |  Create an interactive ouija board experience for users in their browser   | <ul><li>Home/Board: Main page/canvas element </li> <li> Game: An interactive experience that depicts a planchette hovering over letters to spell out a name/story...</li> <li>How to Play: Pop-up alert/dialog informing users of the rules/game | Planchette - Use CSS to make the cursor a planchette, so the user is interacting, and we can use JS to manipulate where it hovers/goes next (the user not being able to point/move in a certain direction will create "spooky/seance" asthetic...) |
| **Interactive Halloween story** | User makes text based decision altering story / ending  | <ul><li> age based with child friendly (light mode) & mature (dark mode)</li> <li>Cursor acts as torch light revealing clues / prompts  (dark mode) / dual cursor reveal as seen through child's costume (light mode)</li></ul>  | <ul><li> Dark mode - Escape from Abandoned Asylum / Catacombs</li><li> Light mode - Trick or treat journey </li></ul> |
| **GUI Text-Based Adventure**    | Nostaligc 1980's style text-based adventure game  | <ul><li>Play: Starts the game, by having the user click on a button that says, “play” located on the cover/start page (or section of the same page) to start the game.</li> <li> Game: Allows the user to play the games, by clicking on one of two text-based prompts sent to them through the browser. </li> <li>"The End":  Let’s the user know when they have finished their story, by directing them to one of (several) endings. | - Multiple Endings: the outcome/end of the story will vary based on user input |
| **Scary Tales**    | Interactive story book for kids  | <ul><li>Cover Page: Starts the story, by having the user click on the cover page to open the book.</li> <li>Book pages: Let the user read the story, by clicking the bottom right corner of the page they are currently reading (note: we can use CSS to round the corners of the document and add shadows to create print page effect). </li> | <li>Target market: Kids ages 3rd - 7th grade that want to read spooky Halloween stories (or one story). Title/Header Font: https://fonts.google.com/specimen/Creepster |
| **Click or Treat**    | A virtual trick or treating experience for children, and a COVID-19 solution for parents. | <ul><li>Cover Page: Starts the story, by having the user click on the cover page to start the story.</li> <li>Pages: Provide an online trick or treating experience/story for users, by styling each page to look like a front door and having the users click on them to knock. </li> | <li>Target market: Kids ages 3rd - 7th grade that want to read spooky Halloween stories (or one story) |
**Click or Treat - second option**    | A fun, engaging learning experience for children. The idea is they read or listen to a story, are asked questions about the story and prompted to select from several options/doors to answer. If they get it right, a treat awaits. If they answer incorrectly, they "click" (aka try) again. | <ul><li>The Story: Provides a story about Halloween history, etc., by automatically playing the audio (we can do this with simple HTML <audio> element) when the user opens the game in their browser.</li> <li>Activates the game, by having the user click on a button that says, 'Play' to start the game.</li> <li>Questions: Lets the user select one of several "doors" (answers) based on what they remember from the story. </li> | <li>Target market: Kids ages 3rd - 7th grade that want to read interesting facts about Halloween and its history (or real spooky stories that inspired the ones we know to day; i.e; Vlad the Impaler is a real person from history - we know him today as Count Dracula). |
________________________________________________________________

## Implementation Ideas

### Use this space if you want to plan out the tech specs of a particular idea

- **Ouija Board**

| Feature              | Implementation Ideas        |
| ---------------------- | ----------------------- |
|  Home     | The HTML document where we can use a container with an image of a ouija board.
|  Ouija Board    | An image we will upload (Creative Commons license) |
|  About/Directions      | Let's the user know how to play, by displaying an alert box with instructions (very simple JS) |
|  Ouija experience  |  Tells a spooky story, by letting the user ask a question and using a JavaScript to randomize the way it is answered | 
|  Planchette | an icon/image we will find online (under Creative Commons) and manipulate to only move when the user's mouse hovers over it |
- Rule of 3: maybe 3 questions in a drop-down with 3 possible outcomes.
 - 3 empty divs
 - we control their experience
________________________________________________________________

### Further suggestions relating to interactive story

## Media

| Light Mode  | Dark Mode |
| ------------- | ------------- |
| Cartoon imagery  | Stock images (asylum / catacombs)  |
| Child friendly audio clips  | story appropriate audio; screams, creaking doors, footsteps, breathing |


## Characters
| Light Mode  | Dark Mode |
| ------------- | ------------- |


## Storyline

## Tech Stack

## Other Mentions
* cam capture feature to snap users image for use in story (may not work if going with a child version as not appropriate)
* possible tie in with Grim Reaper?....


