# Changing Component Style
This is a walkthrough with the goal of changing the nested comment margin to 40px.  These steps would apply to updating any value for any element.

## Avoid Overrides
When we write an override we should immediately second guess ourselves.  Think of an override as a thorn in your side.  Why?  Because they are deviations from the framework.  They are not generic and we're saying "this element should deviate from the consistency of the rest of our framework."  This will likely be necessary at some point, but it should be the last resort and we should consider extending the framework instead.

## Prefer Variables
It is more future proof to control them at 1) the site variable level then 2) the component's variable level.

You can check the component's *default definition* *.less file to find out *which* variable you should update.  You can check the component's *variable file* to see *what* the default variable value is:

**Default Definition**

1. Find the component's definition. All default definitions live in `src/definitions`.
1. Open the component's less file: `src/themes/default/views/comment.variables`.
1. Look for the rule that you want to change and see what variable it is using:
    ```less
// src/semantic-ta/src/definitions/views/comment.less

62|  /*--------------------
63|      Nested Comments
64|  ---------------------*/
65|  
66|  .ui.comments .comment .comments {
67|    margin: @nestedCommentsMargin;
68|    padding: @nestedCommentsPadding;
69|  }
```
>The component can be inspected in browser to see which classes you are looking for in this file.  In this case `.ui.comments .comment .comments`

**Default Variable Value**

Now that we know we want to update the `@nestedCommentsMargin`, we can check the default value:

1. Find the component's default variable values, which live in `themes/default/`.
1. Open the component's variables file: `src/themes/default/views/comment.variables`
1. In this case, there is a nice comment that tells us what we're looking for:
    ```less
// src/themes/default/views/comment.variables

27|    /* Nested Comment */
28|    @nestedCommentsMargin: 0em 0em 0.5em 0.5em;
29|    @nestedCommentsPadding: 1em 0em 1em 1em;
```

## Update Our Theme Variables

**Corresponding Variable File**

```less
// src/site/views/comment.variables
//
// this content below was copied from the 
// default theme and updated to our desired values

/* Nested Comment */
@nestedCommentsMargin: 0em 0em 0.5em 2.5em;
```

Since we want the nested comments to have a left margin of 40px, we'll set the margin to `0em 0em 0.5em 2.5em`.  2.5em because our base is 16px, so 1em = 16px.  40/16 is 2.5, or 16px * 2.5em == 40px.  [Why em values](https://github.com/TechnologyAdvice/semantic-ta/wiki/Use-em-or-rem-Values)?!

## Use Variables Not Values

When possible, instead of directly setting css property values, like `margin-left: 2.5em;` for nested comments, we want to set less variable values like `@nestedCommentsMargin: 0em 0em 0.5em 2.5em;`.

**Why not values?**

The first change is difficult to maintain and may break the layout of related components. This is because, often times multiple components rely on the values of related components to be a certain value.  By setting the css property value directly, the other components have no way of styling themselves relative to this new value.  Unless we update every component possibly relying on the new margin of Y, we have broken the layout. Because there is no way for one css rule to say "set my value to the same as .foo.bar margin-left", for example.  

**Why use variables?**

However, with a variable value, many rules _can_ share the same value.  This means components that are styled relative to the nested comment left margin will be automatically updated, because they use the same variable instead of a hard coded value.  This will ensure our components are styled correctly in relation to each other.  More importantly, that we have a maintainable framework.
