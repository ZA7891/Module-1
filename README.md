Before coding: The goal of this assignment was to practice core web development skills by building a responsive birthday card and a search portal from scratch. I decided from the start that I would only use Google Gemini AI for the complex CSS animation involving the floating balloons, as I wanted to handle all the structural HTML and layout styling on my own to prove I understood the basics. My main conceptual question for the AI was how to create a "rising" effect that didn't look glitchy or reset abruptly when the animation finished.

During development: Most Useful Prompts:

"Can you provide the CSS keyframes to make several div elements look like balloons floating from the bottom of the screen to the top?"

"How do I make the balloon animation repeat infinitely but at different speeds so it looks more natural?"

"What is the best way to use z-index to make sure the floating balloons stay behind my birthday card text?"

I also will provide my AI response summary. The AI provided a @keyframes block using the transform: translateY() property to move the balloons upward. It also suggested using different animation-duration and animation-delay values for each balloon class to create a randomized, organic feel.

There was also some modification and troubleshooting. I had to heavily modify the AI's output because the original balloons were moving way too fast and distracting from the actual text on the card. I slowed down the durations and changed the background colors from the AI's generic hex codes to a custom palette that matched my theme. I also had to fix the overflow settings on the body container because the balloons were creating a scrollbar on the side of the page that I didn't want.

After Completion: The AI initially forgot to include the position: absolute property for the balloons, which caused my entire card layout to break until I caught the error and fixed it. I did a lot of cross-browser testing to make sure the animation didn't lag. Using AI for this specific part helped me understand CSS transitions and keyframes much faster than reading learning about it from documentation online. Next time, I plan to continue this approach of only using AI for specific "extra" features while keeping the core coding my own responsibility.


