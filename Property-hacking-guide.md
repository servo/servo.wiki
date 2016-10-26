# Working on property parsing bugs in Servo style

One front where you can help out is adding new properties to Servo's CSS parsing crate.

This requires familiarity with Rust, but is otherwise a good way to dip your toes into Servo's style
system.


## Build and setup

These properties can be worked on without any special tweaks to the build system. See [the README](https://github.com/servo/servo/#setting-up-your-environment) for help in setting up your system. To check that everything is working, be sure to run `./mach build -d` followed by `./mach test-unit -p style`.

## Overview

When it comes across a property declaration in CSS, e.g. `column-width: 5px`, Servo's style crate will first find out if it knows how to parse this property. It does. The code for this can be found [here](https://github.com/servo/servo/blob/275278be44b96b683bee40a8d8a6462198ec9e39/components/style/properties/longhand/column.mako.rs#L10-L90); the entire `<%helpers:longhand> ...</%helpers:longhand>` is the code for `column-width`. Don't worry about this code for now, it will be explained in depth more later.

It will then parse the property into a structure called the _specified_ form. For `column-width`, this structure is [here](https://github.com/servo/servo/blob/275278be44b96b683bee40a8d8a6462198ec9e39/components/style/properties/longhand/column.mako.rs#L27-30), and [here](http://doc.servo.org/style/properties/longhands/column_width/enum.SpecifiedValue.html) in the documentation. The specified form is roughly equivalent to the original CSS text specified by the user, just stored in a more structured format. It was parsed using [the `parse` function in the same property](https://github.com/servo/servo/blob/275278be44b96b683bee40a8d8a6462198ec9e39/components/style/properties/longhand/column.mako.rs#L83-89).

This "specified value" is stored, and used when the time comes to cascade CSS (i.e., figure out which property declaration to use when multiple ones apply). At this stage, it is also _computed_, which involves converting lengths to pixels and applying some other transformations. The "computed value" is a form for storing the CSS value that's more useful for layout.

The code for the computed value is [here](https://github.com/servo/servo/blob/275278be44b96b683bee40a8d8a6462198ec9e39/components/style/properties/longhand/column.mako.rs#L41-46), and the conversion is handled by `ToComputedValue` [here](https://github.com/servo/servo/blob/275278be44b96b683bee40a8d8a6462198ec9e39/components/style/properties/longhand/column.mako.rs#L66-72).

This computed value is passed on to layout, which does further calculations and generates the appropriate graphics primitives using it. We won't be dealing with layout here.

## Writing your first property

If you don't have a property to work on, ask in IRC or [look for properties that are implemented in Firefox but not Servo or Stylo](https://manishearth.github.io/css-properties-list/).

Let's for a moment assume that `column-width` wasn't implemented yet, and implement it from scratch.

We start off with the basic skeleton:

```rust
<%helpers:longhand name="column-width" animatable="False">
    use cssparser::ToCss;
    use std::fmt;
    use values::LocalToCss;
    use values::HasViewportPercentage;

    impl HasViewportPercentage for SpecifiedValue {
        fn has_viewport_percentage(&self) -> bool {
            unimplemented!()
        }
    }

    pub mod computed_value {
        struct T { ... }
    }

    struct SpecifiedValue {.....}
    impl ToCss for computed_value::T {
        fn to_css<W>(&self, dest: &mut W) -> fmt::Result where W: fmt::Write {
            unimplemented!()
        }
    }
    impl ToCss for SpecifiedValue {
        fn to_css<W>(&self, dest: &mut W) -> fmt::Result where W: fmt::Write {
            unimplemented!()
        }
    }

    #[inline]
    pub fn get_initial_value() -> computed_value::T {
        unimplemented!()
    }

    impl ToComputedValue for SpecifiedValue {
        type ComputedValue = computed_value::T;

        #[inline]
        fn to_computed_value(&self, context: &Context) -> computed_value::T {
            unimplemented!()
        }
        #[inline]
        fn from_computed_value(computed: &computed_value::T) -> Self {
            unimplemented!()
        }
    }

    pub fn parse(_context: &ParserContext, input: &mut Parser) -> Result<SpecifiedValue, ()> {
        unimplemented!()
    }
</%helpers:longhand>
```

Most properties will use a skeleton like this.

### Specified and computed values

Now, we look at [the MDN page](https://developer.mozilla.org/en-US/docs/Web/CSS/column-width). It tells us that the syntax is `<length> | auto`, which means that `column-width` can either be a length value, or the keyword `auto`. We can also double-check this definition in the [associated CSS specification](https://drafts.csswg.org/css-multicol-1/#cw).

This suggests a logical form for our `SpecifiedValue` type:

```rust
use values::specified::Length;
pub enum SpecifiedValue {
    Auto,
    Length(Length),
}
// or
pub enum SpecifiedValue {
    Auto,
    Specified(Length),
}
```

We'll pick the latter since that's what the existing code uses. When implementing your own property feel free to choose whichever you prefer.

The computed value of `Length` is [`Au`](http://doc.servo.org/app_units/struct.Au.html) (which stands for App Unit). Generally, this will be listed in the issue description. For the computed value, we could write it as:

```rust
pub enum T {
    Auto,
    Specified(Au),
}
// or
pub struct T(Option<Au>);
```

We choose the latter for the same reason as before.

The code now becomes:

```rust
<%helpers:longhand name="column-width" animatable="False">
    use cssparser::ToCss;
    use std::fmt;
    use values::LocalToCss;
    use values::HasViewportPercentage;
    use values::specified::Length;
 
    impl HasViewportPercentage for SpecifiedValue {
        fn has_viewport_percentage(&self) -> bool {
            unimplemented!()
        }
    }

    pub mod computed_value {
        use app_units::Au;
        pub struct T(Option<Au>);
    }

    enum SpecifiedValue {
        Auto,
        Specified(Length),
    }

    impl ToCss for computed_value::T {
        fn to_css<W>(&self, dest: &mut W) -> fmt::Result where W: fmt::Write {
            unimplemented!()
        }
    }
    impl ToCss for SpecifiedValue {
        fn to_css<W>(&self, dest: &mut W) -> fmt::Result where W: fmt::Write {
            unimplemented!()
        }
    }

    #[inline]
    pub fn get_initial_value() -> computed_value::T {
        unimplemented!()
    }

    impl ToComputedValue for SpecifiedValue {
        type ComputedValue = computed_value::T;

        #[inline]
        fn to_computed_value(&self, context: &Context) -> computed_value::T {
            unimplemented!()
        }
        #[inline]
        fn from_computed_value(computed: &computed_value::T) -> Self {
            unimplemented!()
        }
    }

    pub fn parse(_context: &ParserContext, input: &mut Parser) -> Result<SpecifiedValue, ()> {
        unimplemented!()
    }
</%helpers:longhand>
```

Once you've written these, the code should compile and pass `./mach build -p style` and `./mach test-unit -p style`. We don't have tests for your property yet, so just checking if it builds is enough.

We can fill in `get_initial_value()` by reading the MDN page: it needs to return `auto`, which is represented in the computed value as a `None`:

```rust
#[inline]
pub fn get_initial_value() -> computed_value::T {
    computed_value::T(None)
}
```

### `ToComputedValue` conversions

The `to_computed_value` and `from_computed_value` methods can be implemented similarly. We need to map `SpecifiedValue::Auto` to `computed_value::T(None)` and vice versa, and `SpecifiedValue::Specified(specified_length)` to `computed_value::T(Some(computed_length))`. We can convert between `specified_length` and `computed_length` because `[Length](http://doc.servo.org/style/values/specified/enum.Length.html)` itself implements [ToComputedValue](http://doc.servo.org/style/values/computed/trait.ToComputedValue.html).

```rust
impl ToComputedValue for SpecifiedValue {
    type ComputedValue = computed_value::T;

    #[inline]
    fn to_computed_value(&self, context: &Context) -> computed_value::T {
        match *self {
            SpecifiedValue::Auto => computed_value::T(None),
            SpecifiedValue::Specified(l) =>
                computed_value::T(Some(l.to_computed_value(context)))
        }
    }
    #[inline]
    fn from_computed_value(computed: &computed_value::T) -> Self {
        match *computed {
            computed_value::T(None) => SpecifiedValue::Auto,
            computed_value::T(Some(l)) =>
                SpecifiedValue::Specified(ToComputedValue::from_computed_value(&l))
        }
    }
}
```

In some cases, the computed and specified values are the same. In this case, implement `ComputedValueAsSpecified` on the specified value; there is no need to manually implement `ToComputedValue`. We can see this in the case of [`font-family`](https://github.com/servo/servo/blob/275278be44b96b683bee40a8d8a6462198ec9e39/components/style/properties/longhand/font.mako.rs#L15-L17).

### Parsing

Now, onto parsing. This is trickier.

Let's walk through the actual implementation, to get an idea of what to do here:

```rust
pub fn parse(_context: &ParserContext, input: &mut Parser) -> Result<SpecifiedValue, ()> {
    if input.try(|input| input.expect_ident_matching("auto")).is_ok() {
        Ok(SpecifiedValue::Auto)
    } else {
        specified::Length::parse_non_negative(input).map(SpecifiedValue::Specified)
    }
}
```

What this does is first check if the input parses as the identifier `auto`. If this succeeds, we have a `column-width` value of "auto", and we store it as such. If this fails then the width can only be a length, so we try to parse as a positive length (since the specification and documentation say that it must be positive). The `.map(SpecifiedValue::Specified)` is used to wrap the value in `Specified(..)` in case the parse result is `Ok()`.

A couple things to note about the behavior of `parse()`:

 - It should return an `Err()` whenever parsing fails. This means that you should use `try!(parse something)` when something *must* parse, and `input.try(|input| parse something)` when you want to check if something parses
 - You don't need to worry about whitespace; once it parses something it will automatically handle any whitespace that comes after it
 - It should consume all of the input given to it, otherwise parsing will fail. For example, if the grammar was `<length> hello`, even though you have everything you need after parsing the length, you should still consume the `hello`.



Let's try parsing something a bit more complicated. Let's try the syntax `foo | bar | <length> <length> | <number> [baz <angle>]?`. Such a property can be the keyword `foo`, the keyword `bar`, two lengths, or a number. When it is a number it can optionally be followed by the identifier `baz` and an angle. This is an extreme example, but it demonstrates various challenges that can occur during parsing.

We would store the specified value as follows:

```rust
// Number and Angle are from style::values::specified
enum SpecifiedValue {
    Foo,
    Bar,
    Lengths(Length, Length),
    Number(Number, Option<Angle>),
}
```

We should first try to handle the two keyword cases:   

```rust
pub fn parse(_context: &ParserContext, input: &mut Parser) -> Result<SpecifiedValue, ()> {
    if input.try(|input| input.expect_ident_matching("foo")).is_ok() {
        Ok(SpecifiedValue::Foo)
    } else if input.try(|input| input.expect_ident_matching("bar")).is_ok() {
        Ok(SpecifiedValue::Bar)
    } else {
        // handle other cases
    }
}
```

To handle then lengths case, we should try and parse it as a length, and if that works, try and parse the second length too. There's a nuance here -- if the first one fails we should go on and try to handle the number case, but if the second one fails we should throw an error:


```rust
pub fn parse(_context: &ParserContext, input: &mut Parser) -> Result<SpecifiedValue, ()> {
    if input.try(|input| input.expect_ident_matching("foo")).is_ok() {
        Ok(SpecifiedValue::Foo)
    } else if input.try(|input| input.expect_ident_matching("bar")).is_ok() {
        Ok(SpecifiedValue::Bar)
    } else if let Ok(length1) = input.try(|input| Length::parse_nonnegative(input)) {
        // The next parse should not fail. If it does, we should return an error.
        // This is what try!() does.
        let length2 = try!(Length::parse_nonnegative(input));
        Ok(SpecifiedValue::Lengths(length1, length2))
    } else {
        // handle number case
    }
}
```

There's something interesting to note about `input.try()` here. When `input.try()` fails, the parser's position is reset to where it was before it was called. However, if it succeeds, the parser will advance past the text consumed by the closure inside `try()`. So, if `input.try(|input| input.expect_ident_matching("foo"))` is called on "bar baz", it will fail, and the parser will still be at the position before "bar". However, if it is called on "foo baz", it will succeed, and the parser will be between the "foo" and the "baz", having successfully consumed the "foo".


Now, for the number case we no longer need to use `input.try()`. We have exhausted all the other cases, so if at this stage it is not a number, it's clearly invalid.


```rust
pub fn parse(_context: &ParserContext, input: &mut Parser) -> Result<SpecifiedValue, ()> {
    if input.try(|input| input.expect_ident_matching("foo")).is_ok() {
        Ok(SpecifiedValue::Foo)
    } else if input.try(|input| input.expect_ident_matching("bar")).is_ok() {
        Ok(SpecifiedValue::Bar)
    } else if let Ok(length1) = input.try(|input| Length::parse_nonnegative(input)) {
        // The next parse should not fail. If it does, we should return an error.
        // This is what try!() does.
        let length2 = try!(Length::parse_nonnegative(input));
        Ok(SpecifiedValue::Lengths(length1, length2))
    } else {
        // Handle number case. There MUST be a number here.
        let number = try!(Number::parse(input));
        // There may be a "baz" here, if there is, there MUST be an angle after it.
        let angle = if input.try(|input| input.expect_ident_matching("baz")).is_ok() {
            Some(try!(Angle::parse(input)));
        } else {
            // No "baz", and thus no angle. oh well.
            None
        };
        Ok(SpecifiedValue::Baz(number, angle))
    }
}
```

### HasViewportPercentage

This trait helps decide if there are viewport-dependent length units inside a value, so we can avoid unnecessary re-calculation of style when the viewport size changed (See [this bug](https://github.com/servo/servo/issues/10104) for detail). In case your type doesn't contain a length, just implement `NoViewportPercentage`, like [`column-count`](https://github.com/servo/servo/blob/275278be44b96b683bee40a8d8a6462198ec9e39/components/style/properties/longhand/column.mako.rs#L98). In this case, we have a length, so we recursively call `has_viewport_percentage` on it:

```rust
impl HasViewportPercentage for SpecifiedValue {
    fn has_viewport_percentage(&self) -> bool {
        match *self {
            SpecifiedValue::Specified(length) => length.has_viewport_percentage(),
            _ => false
        }
    }
}
```

### Serialization

Finally, we have a `ToCss` trait in case the user ever needs to see the original text form of a property. In the body of `ToCss`, we have a `dest` object, which implements `Write`. You can write literal strings to it with `dest.write_str("foo")`, and most CSS types implement `ToCss` and we can call `thing.to_css(dest)` to serialize something it contains. For example, the implementation for `column-width` is:

```rust
impl ToCss for SpecifiedValue {
    fn to_css<W>(&self, dest: &mut W) -> fmt::Result where W: fmt::Write {
        match *self {
            SpecifiedValue::Auto => dest.write_str("auto"),
            SpecifiedValue::Specified(ref l) => l.to_css(dest),
        }
     }
}
```

The methods on `dest` all return a `Result`, so you have to use `try!()` if you're calling more than one.

Taking the more complicated `foo | bar | <length> <length> | <number> [baz <angle>]?` property from above, we'd have:

```rust
impl ToCss for SpecifiedValue {
    fn to_css<W>(&self, dest: &mut W) -> fmt::Result where W: fmt::Write {
        match *self {
            SpecifiedValue::Foo => dest.write_str("foo"),
            SpecifiedValue::Bar => dest.write_str("bar"),
            SpecifiedValue::Lengths(ref l1, ref l2) => {
                try!(l1.to_css(dest));
                // no need for try! since it's the last one in the block
                l2.to_css(dest)
            },
            SpecifiedValue::Baz(ref num, ref maybe_angle) => {
                try!(num.to_css(dest));
                if let Some(ref angle) = maybe_angle {
                    // spaces are important, unlike parsing
                    // we have to deal with these explicitly
                    try!(dest.write_str(" baz "));
                    try!(angle.to_css(dest));
                }
                Ok(())
            },
        }
     }
}
```

### Testing

In many cases, you will only be implementing the structure and parsing of the property, and not hooking it up to Servo or Gecko layout. This means that the property can't be tested, either manually or via layout reference tests.

To remedy this, we will add unit tests for the property instead.

Tests are added to [the parse-tests module](https://github.com/servo/servo/blob/80447a79c43c03cc13f041899b369c639ff621ce/tests/unit/style/parsing/mod.rs).

Add them in a `#[test]`-annotated function, either in the same file, or in a submodule.

For example, for `column-width`, we'd add the following:

```rust
#[test]
fn test_column_width() {
    use properties::longhand::column_width;
    let auto = parse_longhand!(column_width, "auto");
    assert_eq!(auto, column_width::SpecifiedValue::Auto);
    let pixels = parse_longhand!(column_width, "400px");
    assert!(pixels != column_width::SpecifiedValue::Auto);
    // we could actually assert that the length was parsed correctly,
    // but tests for that exist already so we won't repeat it here
}
```


Once new tests are added, `./mach test-unit -p style` should pass.

The reviewer will probably ask you to add `products="none"` to the `helpers:longhand` tag before merging. This enables these properties in testing, but nowhere else.

## Miscellaneous resources

 - [Documentation](https://doc.servo.org/style/properties/longhands/index.html) and [code](https://github.com/servo/servo/tree/master/components/style/properties/longhand) for existing properties
 - [Documentation](https://doc.servo.org/style/values/specified/index.html) for various common values like [`Length`](https://doc.servo.org/style/values/specified/enum.Length.html), [`Number`](https://doc.servo.org/style/values/specified/struct.Number.html), etc. Documentation for the computed values can be found [here](https://doc.servo.org/style/values/computed/index.html).



