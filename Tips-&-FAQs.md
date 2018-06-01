# Getting Started

## Where can I find documentations/manuals for trifecta?

- The official haddock is a good start : https://www.stackage.org/package/trifecta
- Most parser combinators are not `trifecta`-specific. They apply to any parsers that satisfies certain parser typeclasses. Such combinators are found in https://www.stackage.org/package/parsers .

## Where can I find function xxx from `parsec` ?

- Most common `parsec`-style combinators such as `many`, `some`, `sepEndBy` are found in [`Text.Parser.Combinators`](http://hackage.haskell.org/package/parsers/docs/Text-Parser-Combinators.html)
- Parser combinators `spaces`, `alphaNum` or `digits` needs the ability to parse characters. The typeclass for this is `CharParsing`, which is found at [`Text.Parser.Char`](http://hackage.haskell.org/package/parsers/docs/Text-Parser-Char.html)
- Parsing `integer`, `double` or `scientific` floating point literal needs the ability to parse the tokens. The typeclass for this is `TokenParsing`, which is found at [`Text.Parser.Token`](http://hackage.haskell.org/package/parsers/docs/Text-Parser-Token.html)
- One of the high magic parser is [`buildExpressionParser`](http://hackage.haskell.org/package/parsers/docs/Text-Parser-Expression.html#v:buildExpressionParser); as the name suggests, it generates parser for expressions with infix, prefix and postfix operators with precedence.


## How do I parse and display source code positions?

These functions are useful especially if your language system would like to print out source code information after the parsing stage. For example, if your language has type errors.

- [rend](http://hackage.haskell.org/package/trifecta/docs/Text-Trifecta-Combinators.html#v:rend) gives the information for the current line. This is of type `Rendering` .
- [position](http://hackage.haskell.org/package/trifecta/docs/Text-Trifecta-Combinators.html#v:position) gives the current position as value of type `Delta` .
- You can point to a specific position in the line by using [`addCaret`](http://hackage.haskell.org/package/trifecta-1.5.2/docs/Text-Trifecta-Rendering.html#v:addCaret) `:: Delta -> Rendering -> Rendering` .
- `Rendering` is an instance of [Pretty](http://hackage.haskell.org/package/ansi-wl-pprint/docs/Text-PrettyPrint-ANSI-Leijen.html#t:Pretty), so you can use the library `ansi-wl-pprint` to pretty-print your source code positions in multi-lined, colorful way.

# Common Problems

## Why do I get an unhelpful `error: unspecified error` ?

This is because some of the combinators cannot create appropriate string error message from its arguments. For example:

```
var = some $ satisfy isAlphaNum
num = some $ satisfy isDigit
program =  var >>  num >>  return ()
main = parseTest program "foo!"
```
produces
```
(interactive):1:4: error: unspecified error
foo!<EOF> 
   ^
```

The unspecified error is because, `satisfy` cannot produce message from `Char -> Bool` .

If we change the above program
```
var = some $ (satisfy isAlphaNum <?> "alphanums")
num = some $ (satisfy isDigit <?> "digits")
program = var >> num >>  return ()
main = parseTest program "foo!"
```
we get useful messages.
```      
(interactive):1:4: error: expected: alphanums, digits
foo!<EOF> 
   ^      
```