#Getting Started

## Where can I find documentations/manuals for trifecta?

- The official haddock is a good start : https://www.stackage.org/package/trifecta
- Most parser-combinators applies generally to any parser that satisfies certain parser-typeclasses. These are found in https://www.stackage.org/package/parsers

## Where can I find function xxx from `parsec` ?

- Most common `parsec`-style combinators such as `many`, `some`, `sepEndBy` are found in [`Text.Parser.Combinators`](http://hackage.haskell.org/package/parsers/docs/Text-Parser-Combinators.html)
- Parser combinators `spaces`, `alphaNum` or `digits` needs the ability to parse characters. The typeclass for this is `CharParsing`, which is found at [`Text.Parser.Char`](http://hackage.haskell.org/package/parsers/docs/Text-Parser-Char.html)
- Parsing `integer`, `double` or `scientific` floating point literal needs the ability to parse the tokens. The typeclass for this is `TokenParsing`, which is found at [`Text.Parser.Token`](http://hackage.haskell.org/package/parsers/docs/Text-Parser-Token.html)
- One of the high magic parser is [`buildExpressionParser`](http://hackage.haskell.org/package/parsers/docs/Text-Parser-Expression.html#v:buildExpressionParser); as the name suggests, it generates parser for expressions with infix, prefix and postfix operators with precedence.

#Common Problems

