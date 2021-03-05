## Introduction

There are 5 core data science problems that data scientists working on Story Squad need to solve. The first 4 involve modeling:

### Handwritten Stories

1. Parsing an image of handwritten text and turning it into a string that can then be analyzed for problem 2. This is what Tesseract OCR is for.
> Subproblem: We don't have enough authentic training data, but we do have a script to generate synthetic training data. One person per team may want to focus on improving this function.

2. Analyzing the story writing ability/grade level of a string and assigning a writing ability score 

### Hand-drawn Illustrations

3. Processing an image and performing some kind of analysis to assign an illustration a subjective drawing ability score (e.g. rather than "How strong are this kid's writing skills?" asking "How strong are this kid's art skills?")

### Set Kids up to Play the Game

4. Match users (kids) with each other based on a combined reading/writing ability score so that within and between teams, kids are playing with kids of similar ability levels.

### An Implementation Problem

5. Finally, the data science team needs to set up a database (probably PostGres/S3 bucket) of submissions, for 2 purposes:
 - Storing future submissions allows the model to be retrained and improved as more data comes in.
 - When there are an odd number of players, a bot will fetch an old submission for the purpose of creating a 4th player. (Maybe. See under "BOT" in "Communication within Application")

### Problems that don't make this list, but that will probably be on the radar of future teams, include things like sentiment analysis on story strings to flag for adult content or abusive home situations.