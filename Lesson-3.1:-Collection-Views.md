## Lesson Resources

* Starter guided project
* Finished guided project
* Starter lab project

### Lab Instructions

In this lab you will implement an app called Emoji Dictionary using a collection view rather than a table view.

#### Step 1
##### Review Starter Project

This lab has a starter project with the basic navigation and editing features already set up, so you can focus on the collection view elements themselves. Open the starter project and walk through the code so you understand what's already there and how things fit together. Once you've done that and feel comfortable, move on to step 2.

#### Step 2
##### Cell Setup
Open Main.storyboard and select the collection view in the Emoji Dictionary Scene. In the Attributes inspector, at the top, change Items from 0 to 1 to add a new item to the collection view. Click on the newly added cell (directly in the scene or via the Document Outline). At the top of the Attributes inspector, under Collection Reusable View, set the Identifier to Item.

Drag a label from the Object library to the new cell and change its text to “😀” and the font to System 24.0. Next, drag another label from the Object library and place it to the right of the first label. Set its text to “Name Label” and the font to Title 3. Drag one more label from the Object library and place it below the second label. Change its text to “Description Label” and the font to Subhead.

Select the Name Label and Description Label and, using the Embed In tool, embed them in a stack view. With the new stack view still selected, Command-click the emoji label to select it as well. Using the Embed In tool, embed the selected views in another stack view.

With the outermost stack view selected, add top and bottom constraints equal to 11. Add a leading constraint equal to 18 and trailing constraint equal to 20. Using the Attributes inspector, make sure Alignment and Distribution are both set to Fill and that the spacing is 8.

Select the vertical stack view inside the horizontal stack view and set the Alignment to Fill, Distribution to Fill Equally, and Spacing to 0. 