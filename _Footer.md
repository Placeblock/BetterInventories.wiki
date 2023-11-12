# Components as building blocks for your own custom inventory
Before you can work with the API there is a fundamental concept you should understand first.

All Inventories are built out of components. In the API these are called sections.
If you are a web-developer you can compare these sections to html-elements!
They create rules how things should be aligned and structure the inventory.
And the key aspect of them is that they are reusable.
You can create your own sections or use ones included in the API.
There are two different types of sections. The Panes and the Items.

GUIItems are Sections which only take up 1 slot of space. 
On the other hand, panes can be infinitely big (well, not greater than the integer limit, buut pretty big!).
Another cool thing about GUIPanes is that they can contain other sections.
This lets you create some sort of tree structure of sections which represent your inventory.
The API contains many predefined sections, from simple clickable Buttons to more complex Paginators.

![Inventory Example](https://codelix.de/images/containerexample.jpg)

This example shows a simple chest inventory. The green sections are just Item Sections (Could be buttons).
The red and blue sections are Panes. The red section contains the two blue sections and the sword.
Each blue section contains some items respectively.

The sections are not just some elements that exist, but they can have their own logic, change state, detect user interaction, and more!