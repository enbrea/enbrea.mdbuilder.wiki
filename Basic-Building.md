The following code generates a Markdown-formatted string:

``` csharp
var mdBuilder = new MarkdownBuilder();

mdBuilder
    .AppendHeading(1, "Top header")
    .AppendParagraph("Some text")
    .AppendHeading(2, "First sub header")
    .AppendParagraph("A list:")
    .AppendOrderedList(x =>
    {
        x.Append(x =>
        {
            x.AppendParagraph("List item 1");
            x.AppendParagraph("An additional paragraph");
        });
        x.Append(x =>
        {
            x.AppendParagraph("List item 2");
        });
        x.Append(x =>
        {
            x.AppendParagraph(x =>
            {
                x.AppendText("List item 3 with some ").AppendCodeSpan("Code");
            });
        });
    })
    .AppendHeading(2, "Second sub header")
    .AppendParagraph("A code block:")
    .AppendFencedCode(
        """
        <xml>
            node
        </xml>
        """);

Console.Write(mdBuilder.ToString());
```

The output looks like this:

```` markdown
# Top header
                
Some text

## First sub header

A list:

1. List item 1

    An additional paragraph

2. List item 2

3. List item 3 with some `Code`

## Second sub header

A code block:

```  
<xml>
    node
</xml>
```  
````