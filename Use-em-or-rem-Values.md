Semantic [uses `em` or `rem` values](http://learnsemantic.com/preface/whats-different.html) so the entire interface can scale easily.  1rem === base font size, 16px in our theme at the time of writing.  1em === 100% of the parent container font size.  Concise simple explanation [here](https://css-tricks.com/confused-rem-em/).

Imagine a parent container with a height of 1em (16px) and a child container with a height of 0.5em (8px).  Since em values are cascading and relative, if you change the parent container to 2em (32px) then the child container will automatically scale to 16px (0.5em of the parent).  This preserves the layout ratios.

If the child was instead hard coded at 8px, when the parent scale is changed to 2em, the child would still be 8px and the alignment would be off 8px.

The reason we don't use px values is that updating a parent container requires that you also update all the px values for all child containers to ensure the layout and font size ratios are preserved.