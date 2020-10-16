Components are the part of the system which hold information about entities. The exact details of components are described more in [[Creating Components]]. In this example, we will create two components: a `SayComponent` and a `DisplayComponent`.

Entities with the `SayComponent` will print out a message to the console when activated. The component's definition, however, does not include behavior, only relevant information. So this component will hold only a `String` with the message to be printed. Here is the code:

```Java
public class SayComponent implements Component {
    public String message = "Hello there";
}
```

The string `message` is the one which will be printed. Here, it is given a default value of `"Hello there"`.

The other component is the `DisplayComponent`, which will make entities display a floating number on top of them when activated. The component itself will hold only the number to be displayed. Here is the code:

```Java
public class DisplayComponent implements Component {
    public int num = 0;
}
```

The variable `num` will be displayed when activated, which is set to a default value of 0.

Next: [[Step 2: Creating the System]]