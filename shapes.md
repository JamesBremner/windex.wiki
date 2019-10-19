Draw shapes

```C++
void drawDemo()
{
    // reference the windex gui framework
    windex& W = windex::get();

    // construct top level  window
    window& form = W.MakeWindow();
    form.move({ 50,50,400,400});
    form.text("A windex draw demo");

    form.events().draw([]( PAINTSTRUCT& ps )
    {
        shapes S( ps.hdc );
        S.color( 255, 0, 0 );
        S.line( { 10,10, 50,50 } );
        S.color( 255,255,255 );
        S.rectangle( { 20,20,20,20});
    });

    form.show();
```
