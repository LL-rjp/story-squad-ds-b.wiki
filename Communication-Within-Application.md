## **Google Vision API**

The illustration endpoint uses Google vision API to moderate the submitted drawings. The stakeholders want to move away from using Google Vision, so this endpoint should be removed when we are confident in our Tesseract OCR model's performance. 

## **BOT**

A bot needs to be added that takes an old user submission from a database and adds it into a Story Squad match-up so the game is still 2v2. The problem with this is that the old submission might not be based on the same story that all the users in that match-up based their submissions on. Another solution is to take a submission from a current user in a different match-up and use that as the bot's submission. 

## **TEXT**

Fetches the file from the s3 bucket and uses the sha512 hash function to assure the file contents are correct. If not, return an error. Pass the contents through the transcription model from _____.py to turn the image into string data. Then use the squad_score function from squad_score.py to score the text data. Returns a JSON dictionary. Need to remove Google Vision API and replace it with the text transcription model from ___.py. (waiting for OCR model to be uploaded to create an endpoint, adding this to documentation when that happens)

## **ILLUSTRATION_COMPLEXITY**

Fetches the image URL from the s3 bucket. Uses the Sha512 hash function to assure the file contents we received are correct. Returns an error if the contents are not the same. Uses the model from img_scoring.py to predict the complexity score of the drawing submission. Returns a JSON dictionary with the submission ID and the complexity score.
