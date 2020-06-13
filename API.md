below the description of a current api state ( last updated June 2020 )

## To use this library for parsing you need:
* to describe your grammar
* create parsing class object
* to choose method you want to use
* provide input text

## Describe grammar
Firstly you need to create new Grammar object

`Grammar grammar = new Grammar();`

### Symbols
You can describe symble as simple string

`string symPlus = "+";`

### Rules
You can add rules to Grammar differently:

* Create rule or rules first and then add to grammar

`Rule rule = new Rule("S", new List<string>(){ "S", "+", "1"});`

`grammar.AddRule(rule);`

* Create rule within adding it to grammar

`grammar.AddRule(new Rule("S", new List<string>(){ "S", "+", "1"}))`


## Create parser instance and use it for parsing

`MarpaParser marpaParser = new MarpaParser(grammar);`

Options for analyze:
1. only recognize

`marpaParser.CheckString("bbb")`


2. build tree

`marpaParser.BuildParseTree("bbb");`


3. recognize based on last result 

`marpaParser.CheckUpdatedString("bbc");`

### Special symbols

* To indicate start symbol of the grammar

`grammar.SetStartSym("S");`

* To indicate null string symbol

`grammar.SetNullStringSymbol("e");`