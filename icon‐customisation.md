# Section Icon Customisation
**Important!** - You need to be using [Font Awesome](https://fontawesome.com) to make this work. This is again accomplished by opening up the `main.css` file so that we can edit the content of the summary to the icon we want to use.

## Section Example:
This example shows off the change of a main section icon.
#### Step One - Finding Icon
The first thing to do would be to open up Font Awesome and look for a an icon you'd want. For example I'll be changing Section 3 from the bookmark to the bell shown below. Notice the selection box (red rectangle).
![image](https://github.com/user-attachments/assets/88343b84-f35e-4d44-9ea3-c71e46760acc)
The red rectangle is the piece of content we need to change the icon on the webpage. In this case click it - it will be copied to clipboard.
#### Step Two - Finding Icon In Stylesheet (CSS)
Now with that string copied lets find what we need to replace. Open up the `main.css` file if not opened already. Since we're changing the Section 3 icon in this example just scroll down to Section Three and there is a CSS Selector that looks like `#deet-three summary::before` this is where to find the icon we want to replace.
![image](https://github.com/user-attachments/assets/249d87e1-0f9d-4c03-b953-023b170bc714)  
Where is says `content: '\f02e';` replace this with the content in our clipboard.  
It should now look like `content: '\f0f3';`
#### Step Three - Check Result
Now go back to the webpage after saving and see if the icon has been updated to the new one.
![image](https://github.com/user-attachments/assets/48ee6aa8-f157-4206-8976-d2b56a4f6cbb)  
And that's it you can do the same to the rest of the icons for each section. Even the sub-sections which I will show below just in case.

## Sub-Section Example:
