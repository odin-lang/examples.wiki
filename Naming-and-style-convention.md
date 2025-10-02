Any code in the [examples repository](https://github.com/odin-lang/examples) should follow these conventions.

## Naming convention

In general, Ada_Case for types and snake_case for values

|| Case|
|-------------------|--------------------------------
|Import Name        |snake_case (but prefer single word)  |
|Types              |Ada_Case  |
|Enum Values        |Ada_Case  |
|Procedures         |snake_case  |
|Local Variables    |snake_case  |
|Constant Variables |SCREAMING_SNAKE_CASE  |

## Style convention

### Use tabs for indentation

### Opening brace at end-of-line

```odin
some_proc :: proc() {
}

Some_Type :: struct {
}
```

### Prefer `val := Some_Type {}` over `val: Some_Type = {}`

Example, do this:
```odin
cam := Camera {
	position = { 50, 50, 10 }
}
```

Not this:
```odin
cam: Camera = {
	position = { 50, 50, 10 }
}
```

> Exception: `val: f32 = 5` and `val := f32(5)` are equally reasonable.

### Prefer using type inference

Do this:
```odin
sound := load_sound(filename)
```

Not this:
```odin
sound: Sound = load_sound(filename)
```


### Use initializers when possible

Do this:
```odin
cam := Camera {
	position = { 50, 50, 10 },
	offset = {10, 20 },
	zoom = 2,
}
```

Not this:
```odin
cam: Camera
cam.position = { 50, 50, 10 }
cam.offset = {10, 20 }
cam.zoom = 2
```