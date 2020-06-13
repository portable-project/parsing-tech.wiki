full simple example of using lib api

```
Grammar grammar = new Grammar();
grammar.AddRule("S", new List<string>() { "S", "S" });
grammar.AddRule("S", new List<string>() { "b" });
grammar.SetStartSym("S");
MarpaParser marpaParser = new MarpaParser(grammar);

RecognizeReport recognizeReport = marpaParser.CheckString("bbb");
Console.WriteLine(recognizeReport.isRecognized);

AnalyzeReport analyzeReport = marpaParser.BuildParseTree("bbb");
List<TreeNode> forest = analyzeReport.tree;
```