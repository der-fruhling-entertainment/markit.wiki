Welcome to the markit wiki!

## mark it! for developers

mark it! provides two functions that may be useful to developers looking to add support themselves:
- The `MarkdownHam#divertToEditor()` function diverts standard mark it! behavior when formatting to the editing implementation. Use this to wrap rendering code for text boxes and the like.
- If for whatever reason you want to disable mark it!, you can wrap the code in `MarkdownHam#disabled()`.

That's pretty much it. It's also of note that mark it! overwrites a single method to implement it's functionality. The particular mixin is [this one](https://github.com/der-fruhling-entertainment/markit/blob/master/common/src/main/java/net/derfruhling/minecraft/markit/mixin/StringDecomposerMixin.java) and simply redirects callers from the Vanilla method to the mark it! method. If necessary, it should generally be fine to mix into `MarkdownHam` from outside.