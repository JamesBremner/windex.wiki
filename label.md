A widget that displays a text

```C++
    // reference the windex gui framework
    windex& W = windex::get();

    // construct top level window
    window& form = W.MakeWindow();
    form.move({ 50,50,400,400});
    form.text("Label and Editbox demo");

    // display label
    label& lbA = W.make<label>( form );
    lbA.move( {20, 20, 100, 30 } );
    lbA.text("A:");
```

`void move( const std::vector<int>& v )` locate and size.  v specifies left, top, width, height in pixels

`void text( const std::string& t )` specify text to be displayed