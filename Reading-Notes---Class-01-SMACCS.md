# Responsive Web Design
* The term came about after ppl started creating websites to work on any screen size (small to large)
* _adaptive_ is built to a group of preset factors. 
* _Responsive_ design would more accurately mean that it reacts quickly and positively to any change => basically factors like viewport width will fluidly change. 
* _mobile_ a completely different domain solely for mobile users built only for mobile users 

viewport
vw: Viewports width
vh: Viewports height
vmin: Minimum of the viewport’s height and width
vmax: Maximum of the viewport’s height and width

Media queries: extension to media types that are common
- You can use the logical operator allowing you to add an extra condition
- THe height and width features are based off the height and width of the viewport rendering area, the browser window. example:(@media all and (min-width: 320px) and (max-width: 780px)
- Orientation sets if its landscape or portrait 

## Mobile First
- Mobile First is a technique you use to target smaller viewports. This was created for bandwidth sake to not make the mobile styles overwrite desktop styles when you could just load the mobile style only.
- Avoiding CSS3 _shadows_, _gradients_, _transforms_ ,_animations_ since when they are used excessively it reduces device battery life
- Let the browser decide how to scale using viewport resolution
- Use max-width: 100% to ensure that as the viewport gets smaller any media will scale down according to its containers width

Fun fact:
In the UK theres more mobile phones circulating than ppl...

###FLOAT
- It is a CSS positioning property
- Floated elements remain a part of the flow of the web page / Absolute positioning removes elements from the flow
- Useful to use when building weblayouts ex: when the image changes size the text in the box will reflow to accommodate
- The empty div method: an empty div 
- The overflow method relies on setting the overflow property on a parent element
