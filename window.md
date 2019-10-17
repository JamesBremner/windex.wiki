A top level window.

```C++
    // reference the windex gui framework
    windex& W = windex::get();

    // construct top level window
    window& form = W.MakeWindow();
    form.move({ 50,50,400,400});
    form.text("A windex application");
```

The first top level window created is assumed to be the application window - the application quits when this window is closed.