A horizontal bar at the top of window with menu items.

```C++
    // construct top level window
    gui& form = wex::topWindow();
    form.move({ 50,50,400,400});
    form.text("Menu demo");

    menubar mb( form );

    menu f( form );
    f.append("open",[&]
             {
                 msgbox(form,"File open");
             });
    f.append("save");
    mb.append("File", f );
    menu e( form );
    e.append("change");
    mb.append("Edit", e );
```


