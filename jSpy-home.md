# jSpy - a Javascript-like Speech Parser Framework with Pythonic features

Currently this article describes what I want to be the final syntax and features available on the language.

This text was originally written in a conversation with [Brandon Amos][brandon] which is my co-author on the [Expression Parser][exp-parser] that is the core module for this language.

[brandon]: http://bamos.github.io/
[exp-parser]: https://github.com/bamos/cpp-expression-parser

## Reasoning

I am working on natural language processing. I have built an interesting tool for breaking a given text into variables so you can extract meaning from it.

Simple speaking this tool is an extended regular expression tool with recursion and some other stuff that I believe will offer us a programmable tool that is adequate for dealing with the complexity of human language.

**The problem is:**

- Alone it is just a language with an ugly syntax and a lack of support to do anything.

So I needed to create a way to give it better support, that's why I started working on this project.

But since this project is growing bigger and better than I expected (I'm really enjoying working on this code) I'm planning on making it a full featured programming language, and inserting my tool (its name is `Talkin`) as a built-in feature of the language.

So, the reason I am explaining all that, is because I would be glad to get any suggestions or ideas you come up with =].

## What is it? How does it look like?

### Basic syntax

I'll show a sample of what I am planning on:

```javascript
// Functions like javascript:
function f_name(a, b, c) {
  // The same meaning for `this` as Javascript implies:
  this.foo = "bar";
}

// Object declaration as JSON:
obj = { func: f_name, my_list: [1,2,3] }
obj.func()

// Default stdout command is `print` instead of `console.log` or `alert`:
print( obj.foo ) // "bar"

// Loops are a mixture of Python and Javascript:
for(c in ['a', 'b', 'c'])
  print( c ) // a b c (not 1 2 3 as would be expected in JS)

// Also note that in the loop above the variable `c` would be declared in local
// scope, where in JS it would be declared in global scope.

// While loops as usual:
while( cond ) { ... }
```

### Built-in support for generators:

I would also like to have built-in support for generators from the start,
so statements like this would be possible:

```javascript
// Built-in support for generators from the start:
for(idx, value in enumerate(range(10,0,-1))) {
  print(value) // 0 1 2 3 4 5 6 7 8 9
  print(value) // 10 9 8 7 6 5 4 3 2 1
}

// Also note the python Tuple unpacking that was used on the loop above:
a, b = (1, 2)
```

About generators there is more to discuss, I think it would be a good idea to allow
user defined generators from the beginning as well:

```javascript
// User defined generators in a way I think is elegant and explicit:
generator my_gen() {
  while( cond ) {
    if ( stuff ) {
      // Yield an intermediary result:
      yield foo;
    } else {
      // Stop generating
      return;
    }
  }
  // If the loop gets here it is the same as "return;"
}
// Using `yield` for intermediary results, and `return` to end the loop like Python, but
// using an explicit name `generator` to declare it.

// usage:
for(value in my_gen()) { ... }
```

So this would be the basic syntax. Also:

1. The `;` would be optional as it is in both languages
2. Indentation will **not** be part of the syntax as in Python. As much as I like this in Python, I don't think it would work well here.

## Should we use classes or prototypical inheritance?

About classes and/or prototype inheritance I'm thinking that they can coexists in a very simple way:

```javascript
my_class = {
  attr1 : "My first class",
  __init__ : function(arg1, arg2) { a = arg1, this.b = arg2 }
  getA : function() { return private['a']; }
}
```

There is a lot going on up there:

1. `__init__` is the constructor, but it is also a normal attribute.
2. note that `a = arg1` is declared inside init, all the variables of the init function namespace will
be available for other functions of the same object under the name "private"
3. Function `getA` can access the variable `a` as: `private['a']` or `private.a`

Now the instantiation:

```javascript
instance = new my_class("private", "public");
```

Here the `__init__` function will be executed, but note that different from JS the key-work `new`
is **not** used on *functions*, but in **Objects**. It will work even if the object has no `__init__` function.

Lets check out this instance:

```javascript
print(instance) // {"b": "public"}

// print object inherited from the prototype object:
print( instance.attr1 ) // "My first class"

// call a method inherited from the prototype object:
print( instance.getA() ) // would print "private"
```

Note that in the above call the `getA` was defined on the prototype of the class, but it received a reference to the "private" object that contains the variable `a` when it was called.

Note that this `private` object is linked to the instance, and is created the moment `__init__` is executed.

The main differences between this and the normal Javascript prototype inheritance are:
1. The role of the `__init__` function is very clear
2. There is a private scope that the other functions of the prototype can have access (much like the access they have to `this`)
3. All functions would have access to a super function i.e. the function they are overwritting.

I like this model because I think it really covers everything you need in a class and also offer the flexibility of the prototype inheritance when needed.

-------

Now what if I want to extend a class? Since we are dealing with prototype inheritance we could make it like this:

```javascript
ugly_child_class = new my_class(1,2);
ugly_child_class.__init__ = function() {
  super(2,3) // (or maybe not call it if you don't want)
  // ... do stuff ...
}

// And then instantiate it
ugly_child = new ugly_child_class();
```

The problem with the example above is that its ugly and implicit. The kind of ugliness that makes prototype inheritance a little boring to work with on Javascript.

So to avoid it we can make it in a prettier and more explicit way:

```javascript
// The syntax below is not final, I accept suggestions
extend pretty_child_class from my_class {
  __init__ : function() {
    super(1,2)
    // ... do stuff ...
  }
}

pretty_child = new pretty_child_class();
```

This way its explicit what you are doing, and a lot more familiar to any Java background programmer. It also won't forbid someone from doing it the ugly way if they like it dirty =P.

About the syntax of the `extend` key-work I am still in doubt. These are the options I thought of:

- `class child extend my_class { ... }`

Problem: people would expect the `class` key-word to be used on the Base class as well.

- `child = extend ( super_class ) { ... }`

Problem: Its kind of ugly, its neither Pythonic nor Javascript like =/.

- `extend child from super_class { ... }`

Good aspect: Its totally Pythonic and I like pythonic things.

Bad aspect: It kinds of run away from the Javascript-like syntax.

- `child = extend my_class { ... }`

Not too bad but,  
Problem: extend would be a reserved word, but `child =` is an expression, that would mean I would have to make my expression parser to keep searching for key-words, which would probably cause a small (but unnecessary) loss in performance and complicate the expression parser code for a not-all-that-good reason.

---------

Thank you for reading, if you have any suggestion, or advice I'll be happy =]. Also if you want you can show it to someone that might have interest in contributing.