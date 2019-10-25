When user clicks on a widget ( presses the left mouse button ) the widget runs some default code.

Applications will often need other code to run when a widget is clicked.  This can be arranged by registering a click event handler.

```C++
    // reference the windex gui framework
    windex& W = windex::get();

    // display a button
    button& btn = W.make<button>( form );
    btn.move( {20, 250, 150, 30 } );
    btn.text( "Do something" );

    // register click event handler
    btn.events().click([&]
    {

         ... code to run when button clicked ...
    });
```
