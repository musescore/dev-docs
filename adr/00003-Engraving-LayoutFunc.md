# 00003 Engraving: Layout Func

Date: 2023-09-08     
Tags: engraving, layout   
Maintainers: Igor Korsukov   

## Status: Accepted

## Context

Layout used to be a method on the engraving element.

What that method depended on was hidden in the call chain. From the method it could reach any other element, any property, and the layout of something else. The only way to see the dependency was to follow every call.

The same methods were open to every other caller. A read of a property, or a draw, could enter a layout method, so layout ran as part of reading or painting.

The data the method changed was hidden the same way. It wrote some fields itself. The functions it called wrote others. A direct write and a write that happened further down the chain looked the same from the caller.

Layout of one element needs context from other elements: a neighbour, a staff, a measure. To get that context, one element had to know the others. Elements included each other so a layout method could call across. The coupling was there for the layout.

Layout runs in two situations. One is a single element, for example a symbol in a palette. The other is the layout of a whole score. Both went through the same methods. Which situation was active, and which behaviour followed from it, was a combination of flags and of whatever the element happened to be attached to.

## Decision

Layout lives in its own function, outside the element.

The function takes the engraving element as a constant and the layout data as mutable output. It reads the element. It leaves the element unchanged. Every value it calculates is written into the layout data. What layout data holds, and how it stays separate from the element's own properties, is described in [00002 Engraving: LayoutData](00002-Engraving-LayoutData.md).

```cpp
void layoutBreath(const Breath* item, Breath::LayoutData* ldata, const LayoutConfiguration& conf);
```

`item` is the element, read-only. `ldata` is where the result goes. `conf` is the context the function may use: style, font, spatium. Further context, such as a neighbour the result depends on, is another argument. The argument list is the list of dependencies.

The two situations are two callers.

* One element, such as a palette cell, is laid out through `SingleLayout`.
* A score is laid out through `ScoreLayout`. It walks the score and calls the element functions, passing score context to the functions that depend on their neighbours.

An element that stands on its own has one function, and both callers use it. An element that depends on its neighbours takes that context in its signature, and score layout is the caller that supplies it.

## Consequences

* The signature answers what the old method left implicit. The function reads the element and its arguments. It writes the layout data it was given.
* Drawing use layout data that a layout call has already filled.
* An element stays free of other elements that it needed only as layout input. The caller gathers that input and passes it in.
* A preference stays on the element. The value layout resolves from it goes to layout data, as in [00002 Engraving: LayoutData](00002-Engraving-LayoutData.md).
* A palette and a score each have their own entry point. A function whose signature takes score context is called from score layout, where that context exists.
* Layout of an element lives outside the element, and each call site passes the layout data explicitly. 
* This approach also makes it possible to implement a multi-threaded layout.

## Alternatives

Leave layout as a method on the element.

This is the previous shape. The dependencies stay inside the call chain, any caller can enter layout, and the single-element case and the score case share one method.

Pass a mode flag, palette or score, into one shared function.

Every branch then checks the mode, and the combinations come back. A call for one element and a call for a score differ by a value tested deep in the function.


## Implementation

The element functions are `TLayout`, in score rendering. `layoutBreath` has the shape above: a constant element, the layout data as the output, and the configuration as the context. The body reads the element and writes `ldata`.

```cpp
void TLayout::layoutBreath(const Breath* item, Breath::LayoutData* ldata, const LayoutConfiguration& conf)
{
    const double voiceOffset = item->placeBelow() ? item->staff()->staffHeight(item->tick()) : 0.0;

    if (item->isCaesura()) {
        if (item->symId() == SymId::chantCaesura) {
            ldata->setPosY(1.5 * item->spatium() + voiceOffset);
        } else {
            ldata->setPosY(item->symHeight(item->symId()) / 2 + voiceOffset);
        }
    } else if (conf.styleSt(Sid::musicalSymbolFont) == "Emmentaler" && item->symId() == SymId::breathMarkComma) {
        const double shift = item->placeBelow() ? -0.5 * item->spatium() + item->symHeight(item->symId())
                                                 : 0.5 * item->spatium();
        ldata->setPosY(shift + voiceOffset);
    } else {
        const double shift = item->placeBelow() ? 0.5 * item->spatium() + item->symHeight(item->symId())
                                                 : -0.5 * item->spatium();
        ldata->setPosY(shift + voiceOffset);
    }

    ldata->setBbox(item->symBbox(item->symId()));
    ldata->setPosX(-ldata->bbox().right());
}
```

Score layout passes the element's own layout data in:

```cpp
TLayout::layoutBreath(breath, breath->mutldata(), ctx.conf());
```

`SingleLayout::layoutItem` lays out one element. `ScoreLayout::layoutRange` lays out a range of the score. `TLayout::layoutItem` dispatches from an element type to the function for that type.
