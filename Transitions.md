# Transitions
We've included a host of variables for creating flexible and maintainable transitions:

**@ease*** - Custom easings from easings.net.  Not intended to be used directly but to set other "semantic" transitions.

**@transitionEase*** - Intended for direct use in transition values.  Including enter/leave for [authentic motion](http://www.google.com/design/spec/animation/authentic-motion.html#authentic-motion-mass-weight).

**@transitionDuration*** - Intended for direct use in transition values.

## Usage

### @transition
Most Semantic components have a `@transition` variable of some kind.  Set that variable, using our predefined transition variables.

### Overrides
When you need more flexibility than a component's `@transition` variables offer, use an override.  Example, you may a need a different transition timing function for an element entering and leaving the scene:

```less
.parent {
  &:hover {
    .child {
      left: 50%;
      transition-timing-function: @transitionEaseEnter;
    }
  }

  .child {
    position: relative;
    left: 100%;
    transition: left @transitionDurationSlow @transitionEaseLeave;
  }
}
```

## Best Practices
**Don't** transition `all` properties  
**Do** explicitly list properties

**Don't** hardcode durations, `0.2s`  
**Do** use a, variable `@transitionDuration`

**Don't** hardcode timing-functions, `ease-in`  
**Avoid** using "easing" variables directly, `@easeOutBack`  
**Do** use a "transition" easing variable, `@transitionEaseOut`

**Bad**
```less
@transition: all 0.2s cubic-bezier(0.2, 0.8, 0.8, 0.2);
```
>Transition `all` is [problematic](http://stackoverflow.com/questions/8947441/css3-transitions-is-transition-all-slower-than-transition-x) as it's performance intensive and can cause rendering issues.  Hardcoded durations and timing functions are hard to maintain and lead to inconsistent interfaces.

**Better**
```less
@transition: color @transitionDuration @easeOutQuart;
```
>Using an `@ease*` variable means this element will feel different than the rest of the interface.  It would be better to define a semantic `@transitionEase*` variable for this required behavior.  This would keep other elements needing this behavior consistent.

**Best**
```less
@transition: color @transitionDuration @transitionEasing;
```
>Explicitly transitioning properties uses less resources.  Using variables for duration and timing functions means consistent interfaces.  Tweaking and maintenance is also a breeze.