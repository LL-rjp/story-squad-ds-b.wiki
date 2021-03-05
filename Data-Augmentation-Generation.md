## **Text**
**State of Current Data**
One team member should take over improving the function in generate_synthetic_data.ipynb and make it their own. The below ideas for improving the code are in that notebook, as well.

**Bugs that still need to be fixed in the function:**
- Writing sometimes runs off the right or bottom of the page
- Line spacing matches height of font much less frequently than it should

**Ideas to experiment with/iterate on in future versions to better mimic real data:**
- Handwriting variation; no 2 letters look exactly the same. Two ideas for this:
    - Some fonts have more than one symbol per character. This can be activated by passing in "features='aalt'" as an argument. Libraqm is the 
package you need to use this, and it is compatible with Pillow (but not PIL). Supposedly it's built in to versions of Pillow starting with 5.0; you should figure out how to use that library.
    - Refactor the function so that it uses multiple fonts per string (variable name 'story'). You'll probably want a for loop for this.
- Lighting variation across pages, e.g. dark in one corner with a gradient of light across the rest of the page
- Eraser marks that make the background of one word/phrase/character much darker than the overall shade of the sheet of paper
- Variation in darkness of "pencil" (text color) across the page
- Variation in thickness of text (e.g. as if a pencil is getting blunter as the child writes)
- The "starting point" (i.e. where on the page a person begins writing) will not be uniform in real data
- Line spacing, for example, writing that skips every other line (you can see examples of this in authentic samples)
- Tilted pages (rotate image a few degrees left or right)
- Skewed pages. It will help to look at the authentic samples to see what is meant by this. In many samples, the camera is not perfectly parallel to the page, so the left edge of the paper is longer than the right edge or vice versa.
(Once you have fixed line spacing issue) Use "offset" variable to randomize how close to the "lined paper" the words are. Offset is currently set to zero.
    - The intuition here is that some people write sentences such that the bottom of the text perfectly brushes up with the line below, others write sentences more vertically centered between the above and below lines, etc.

**Separate from the authenticity of the synthetic images from a straightforward **
'appearance' perspective is the matter of how well the text samples themselves match the writing abilities of 3rd-5th graders. See notebook for discussion of this problem.

## **Illustrations**
Data augmentation generation was added to the illustrations model during Labs30 and should be re-evaluated along with the model once we have appropriate and enough data to feed into the model.