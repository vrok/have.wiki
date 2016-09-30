_Sorry for the chaos in this document, I'm having other things going on right now and I don't have too much spare time these days. Things should get back to normal in a week (or two)._

OK, it would be useful to have a specification, but I don't know how the language will look like yet. I think that we could be writing the spec gradually while the language will be crystallising. Right now, test cases are the closest thing to a specification that we have.

However, I do know what role Have should have:

1. easy for Go devs to pick up (if in doubt, do as it's done in Go)
2. interoperable with Go (it should be convenient to call Go from Have, and the other way too)
3. fix Go quirks that people often complain about (generics, error handling, weird corner cases in the syntax, etc)

I don't have anything against adding features that are beyond the scope of these three points, but they are the priority.

## Missing stuff from Go

I published Have in a moment when a significant amount of code has been written, but lots of things don't work yet. There is a number of Go features that haven't been implemented in Have yet. Here's a dump from my TODO list:

- select statement
- expressions aren't checked for addressability when it's required (Have lets bad code through, which then is rejected by Go compiler)
- multiline comments (but we're in the process of switching from indents to braces, so it will change anyway, don't bother about this now)
- constants - we can "cheat", and use Go's `constant` package to process it (similarly to Have's lexer, which uses Go's `scanner` to parse literals)
- iota
- interface/struct embedding
- panic, defer & the rest
- variadic arguments (as in `func f(number ...int)`)
- `go` statement

## General structure of code

### Stages

The compilation chain consists of 4 stages:
- lexing (`lexer.go`)
- parsing (`parser.go`)
- type checking (`typer.go`)
- code generation (`generator.go`)

In general, a stage should not be aware of the stages that follow it. So type checker code shouldn't call or use the generator code, parser shouldn't use anything from both type checker and generator, and so on. Currently it's all thrown into a single package, but it should be split into four packages (Go does it), and we don't want to have dependency loops when it comes to it.

### Just before type checker

Now something about `package.go` that orchestrates the compilation. Code in a package is divided into statements, and statements can depend on each other. For example:
```
var b = a + 1
var a float64 = 1
```

There are two `var` statements, the first one depends on the second one (because `b` is initialised using `a`). It means that type checker needs to check the second statement before the first one, otherwise it won't know what the type of `a` is, and hence whether `a + 1` makes sense.

To do this, every statement has 2 lists attached after parsing, one with things it depends on, and one with things it provides. Using that information, top-level statements in a package are topologically sorted (see `topoSort()` in `package.go`), and then they can go to type checker.

### Type checker

Type checker is all about two interfaces: `TypedExpr` and `ExprToProcess` (huh, I should change this name). The former has just one method, type checker just calls it for every statement. And there are some lengthy comments in the latter:

```
type TypedExpr interface {
	Expr

	// Infers type of the expression based on facts that are certain - no guessing should
	// happen at this point.
	// Errors returned from Type() are reported as compilation errors.
	// Type() MUSTN'T return GenericType in any case, but the underlying type instead.
	Type(tc *TypesContext) (Type, error)
	// Called by the type checker when it wants this expression to be of a particular type.
	// If all goes well, this should affect the result of further calls to Type().
	// If applying the given type is impossible, appropriate error should be returned (it
	// doesn't always mean the end of negotiation - further calls to Type/ApplyType/GuessType can
	// be expected).
	ApplyType(tc *TypesContext, typ Type) error
	// Tries to guess the most appropriate type for this expression.
	// GuessType(tc *TypesContext) MUSTN'T return GenericType in any case, but the underlying type instead.
	GuessType(tc *TypesContext) (ok bool, typ Type)
}
```

There's also `TypesContext`, where type checker stores the information that it has computed. 

### Code generator

Code generator assumes that no error can happen during code generation. All errors should be caught during earlier stages.

It all relies on the `Generable` interface and the `CodeChunk` struct (it's very similar to [the ropes data structure](https://en.wikipedia.org/wiki/Rope_(data_structure)). The code heavily uses the `AddChprintf` method, which is a wrapper for `fmt.Sprintf` with extra control sequences (`%C` and `%iC`) for handling instances of `Generable`. 

## Features beyond Go

Generics are mostly implemented, things that are missing are mentioned in the first blog post (I'll expand on it when I'm a bit less busy).

### Variable overshadowing

There is no `:=` at the moment. My current idea is this: `var` would always declare a new variable, unless marked with a keyword or some special character (and overshadowing of local variables would be forbidden).

So this would declare 2 new variables:
```
var x, err = SomeFunc()
```

This would cause a compile error:
```
var err error
if true {
    var x, err = SomeFunc() // Overshadowing is forbidden
}
```

And this would re-use `err`:
```
var err error
if true {
    var x, some_keyword err = SomeFunc()
}
```

I have no idea what `some_keyword` could be. I was also thinking about using a character instead, maybe `~`, or `_`, but I find both rather ugly. But I think it would solve the overshadowing issue, though.

Other ideas are welcome.

### Error handling

Error handling is probably the second big thing we should tackle. I don't have any concrete plan yet, but I see 3 issues that we could try to solve:

1. error handling in Go often requires a lot of repetitive code
2. errors can be (too) easily ignored
3. it's easy to lose information about the source/context of error when it travels through the stack

I don't want to do any revolution here, like implementing full-fledged exceptions or optional types. There's nothing bad in them per se, but I don't see a way to do it without harming interoperability with Go (of course I might be wrong).

For issue #1, we could implement something I call watchers. A watcher is attached to a variable (or a number of them), and it's a block of code that is executed when the variable's value changes.

Example (using old indent-based notation):

```
func Bla():
    var err error

    watch err:
        if err != nil:
            return err

    a, err := Func1()
    b, err := Func2()
    return nil
```

It could be as terse as this:

```
func Bla():
    watch var err error: if err != nil: return err

    a, err := Func1()
    b, err := Func2()
    return nil
```

There is one important thing, however. It wouldn't be possible to let a variable with a watcher "escape", so it wouldn't be possible to get its address or use it in a closure (but it shouldn't be a problem for errors).

It's just an idea though, I'm open to other proposals.