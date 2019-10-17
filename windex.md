The gui framework used to create and manage gui elements.  Application code obtains a reference to the framework by calling the static function wex::windex::get()

```C++
    // reference the windex gui framework
    windex& W = windex::get();
```

`windex& get()`  static function returning reference to gui framework

`window& MakeWindow()`  returns reference to new top level window.  First call retruns reference to application window.

`T& make<T>( window& parent )` returns reference to new widget of type T, to be displayed in window parent.